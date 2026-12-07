# ARM64 Linux System Software Lab

A QEMU and Buildroot lab that connects a Linux platform driver, a character device, and a multithreaded userspace monitor. The target is QEMU 8.2.2 (`virt`) with Linux 6.12.27 and BusyBox on AArch64. The original host was Ubuntu 24.04 x86-64.

## How it works

- **Device binding** — The custom Device Tree node matches `demo,mydevice`. In `probe()`, the driver acquires GPIO line 0 from QEMU's PL061 controller and registers `/dev/mydevice` as a misc device.
- **Data path** — A userspace write enters a mutex-protected 256-byte FIFO. The driver's wait queue wakes polling processes after data or space becomes available. A read consumes bytes from the FIFO.
- **Monitoring** — One producer samples `/proc/stat` and `/proc/meminfo`. Another polls and reads `/dev/mydevice`. A consumer prints both record types from a shared 16-entry queue protected by a mutex and condition variables. The demo requests shutdown after 30 system samples, and the consumer drains queued records before exiting.

| Path | Contents |
| --- | --- |
| `kernel/mydevice/` | Platform driver, misc-device operations, and Kbuild Makefile |
| `devicetree/` | Original and modified QEMU Device Tree sources and binaries |
| `userspace/` | Monitor and standalone `POLLOUT` demo sources |

## Build and run

Start with a built Buildroot environment for QEMU ARM64, including the target kernel, cross-compiler, and guest root filesystem. From the repository root on the Linux host, adjust these paths if your Buildroot tree differs:

```sh
BR="$HOME/buildroot"
CROSS="$BR/output/host/bin/aarch64-buildroot-linux-gnu-"

make -C "$BR/output/build/linux-6.12.27" \
    M="$PWD/kernel/mydevice" ARCH=arm64 CROSS_COMPILE="$CROSS" modules
"${CROSS}gcc" -Wall -Wextra -O2 -pthread userspace/monitor_daemon.c -o /tmp/monitor_daemon
"${CROSS}gcc" -Wall -Wextra -O2 userspace/poll_test.c -o /tmp/mydevice_poll_test
```

Copy `kernel/mydevice/mydevice.ko`, `/tmp/monitor_daemon`, and `/tmp/mydevice_poll_test` to `/root/` in the guest image. If you loop-mount the Buildroot root filesystem image to copy the files, stop QEMU first and unmount the image before booting. Use the Buildroot-generated QEMU launch command with `-dtb /absolute/path/to/devicetree/qemu-mydevice.dtb`. Build the module against the same kernel build used to boot the guest.

In the guest:

```sh
insmod /root/mydevice.ko
ls -l /dev/mydevice

printf 'HELLO' > /dev/mydevice
dd if=/dev/mydevice bs=5 count=1 2>/dev/null
printf '\n'

/root/monitor_daemon &
monitor_pid=$!
printf 'hello' > /dev/mydevice
wait "$monitor_pid"
```

The first read should print `HELLO`. The monitor should print CPU and memory samples and a device record containing `hello`. Run `/root/mydevice_poll_test` separately to observe write readiness. It prints readiness when space is available, or reports a timeout after 30 seconds if the FIFO stays full.

## Device I/O behavior

- `read()` returns `EAGAIN` when the FIFO is empty. An ordinary `write()` returns `EAGAIN` when it is full. This applies regardless of `O_NONBLOCK`. Reads and writes can transfer fewer bytes than requested.
- `poll()` reports `POLLIN` when data is queued and `POLLOUT` when the FIFO has space. Readiness can change before the next I/O call.
- Exact six-byte writes of `GPIO 0` and `GPIO 1` set the GPIO output and bypass the FIFO. This command path can accept a write even when FIFO-based `POLLOUT` is clear. Ordinary writes form a byte stream, so read boundaries can differ from write boundaries.

## Validation and limits

Manual QEMU checks recorded for this lab cover basic byte transfer, empty and full FIFO behavior, wrap-around, partial writes, and `POLLIN` and `POLLOUT` timeouts and wakeups. The end-to-end monitor run recorded 30 system samples, one five-byte device record, an empty userspace queue, and zero remaining producers.

The current design targets one device instance and uses module-global FIFO state. Device unbind while a file descriptor is open is unsupported and has a known lifetime issue. Queue saturation under concurrent load, long-running stress tests, and error recovery remain outside the validated scope.
