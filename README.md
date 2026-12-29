# tflight4

Linux HID driver for the Thrustmaster T.Flight HOTAS 4 joystick. It replaces the device's HID report descriptor so the stick twist, throttle position, and throttle paddles are exposed as input axes. The X/Y axes are reported at 16-bit precision.

## Nobara / Fedora-family systems (DKMS)

Install build tools and the development package matching the kernel you want to use:

```sh
sudo dnf install dkms gcc make "kernel-devel-$(uname -r)"
```

The `kernel-devel` version must match the target kernel exactly. To build for a different installed kernel, install its matching `kernel-devel` package and use that kernel's full release string with DKMS.

Install the source and register it with DKMS:

```sh
sudo git clone https://github.com/laszlojau/tflight4.git /usr/src/tflight4-1.1
sudo dkms add -m tflight4 -v 1.1
sudo dkms install -m tflight4 -v 1.1 -k "$(uname -r)"
sudo dkms status
```

Then load the driver and reconnect the joystick:

```sh
sudo modprobe hid-tflight4
```

The module exports a HID device alias, so it can also be loaded automatically when the joystick is connected. If the joystick was already connected before installing/loading the module, unplug and reconnect it.

DKMS is configured to build/install this module for subsequent kernels. After installing a new kernel, make sure its matching `kernel-devel` package is installed; DKMS can then build it with:

```sh
sudo dkms autoinstall -k "<full-kernel-release>"
```

To remove the DKMS-managed driver:

```sh
sudo dkms remove -m tflight4 -v 1.1 --all
```

If Secure Boot is enabled, the kernel may reject an unsigned DKMS module. Configure DKMS module signing and enroll/trust its signing key before loading the module.

## Build manually (testing)

Install `gcc`, `make`, and the matching `kernel-devel` package, then build for the running kernel:

```sh
make
```

To target another installed kernel, pass its full release string or build directory:

```sh
make KVER="<full-kernel-release>"
# or
make KDIR="/path/to/kernel/build"
```

Load a test build with `sudo insmod hid-tflight4.ko`. This does not install it persistently; use DKMS for normal installation and kernel upgrades.

## Device permissions and axis configuration

To grant `users` group access to the joystick's `hidraw` device and expose the throttle seesaw as a separate Rz axis, install the tracked system configuration files:

```sh
sudo cp 80-tflight4.conf /etc/modprobe.d/80-tflight4.conf
sudo cp 60-hotas.rules /etc/udev/rules.d/60-hotas.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

The files are tracked as `80-tflight4.conf` and `60-hotas.rules` in this repository.

The modprobe option is read when the module loads. Install the tracked configuration file:

```sh
sudo cp 80-tflight4.conf /etc/modprobe.d/80-tflight4.conf
```

Then reload the module and reconnect the joystick:

```sh
sudo modprobe -r hid-tflight4
sudo modprobe hid-tflight4
```

## TODO

Test whether optional foot rudders are supported correctly.
