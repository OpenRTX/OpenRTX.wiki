To build and install the firmware, first clone this repository:

```
git clone https://github.com/n1zzo/OpenRTX
```

The OpenRTX linux build depends on meson and libSDL, 

on Ubuntu you can install it with:
```
sudo apt install meson gcc pkg-config libsdl2-dev
```

on Fedora you need:
```
sudo dnf install meson SDL2-devel
```

The following steps depend on the selected platform:

### DMR Radios

To build the firmware you need to have a toolchain for the ARM ISA installed
on you system, you can install one using your package manager.

For example on Ubuntu you can install `arm-none-eabi-gcc`
```
sudo apt install gcc-arm-none-eabi 
```

on Fedora you need:
```
sudo dnf install arm-none-eabi-gcc-cs
```

You can then proceed in building the firmware, replacing `MODEL` with your radio model:

- TYT MD-380, Retevis RT3 → `md380`
- TYT MD-390, Retevis RT8 → `md390`
- TYT MD-UV380, Retevis RT3s → `mduv380`
- Radioddity GD-77 → `gd77`
- Baofeng DM1801 → `dm1801`

```
meson setup --cross-file cross_arm.txt build_arm
meson compile -C build_arm openrtx_MODEL
```

If you are using a version of Meson older than v0.55.0, the above command will fail, compile with:

```
meson setup --cross-file cross_arm.txt build_arm
ninja -C build_arm openrtx_MODEL -jN
```

Where N is the number of cores that you want to allocate to the build process.

You can also get error messages signalling that `stdio.h` or similar were not found: this means that the installation of the ARM GCC toolchain did not bring the newlib standard C library with itself. In this case, you have to install newlib separately, for example with:
```
sudo apt install libnewlib-arm-none-eabi
```

## Flashing your radio

You can flash your radio from your Linux computer using the [radio_tool](https://github.com/v0l/radio_tool) software.

First compile and install `radio_tool` using the following commands
```
git clone https://github.com/v0l/radio_tool
cd radio_tool
mkdir build && cd build
cmake ..
make -j4
sudo make install
```
For more information on `radio_tool` visit it's repository at https://github.com/v0l/radio_tool

To use `radio_tool` from your regular non-root Linux user you need to change permissions for
the USB device (your radio in DFU mode).

To do so copy the [99-openrtx.rules](https://github.com/OpenRTX/OpenRTX/blob/master/99-openrtx.rules) file in `\etc\udev\rules.d\` and disconnect the radio if you have already connected it.

If OpenRTX compiled without errors you can connect your radio via USB,
put it in recovery mode (by powering it on with the PTT and the button
above it pressed), and flash the firmware:

```
meson compile -C build_arm openrtx_MODEL_flash
```

Now you can power cycle your radio and enjoy the new breath of freedom!

### Flashing on GD77 and DM1801

Currently the Radioddity GD77 and DM1801 are not supported by `radio_tool`,
thus you need to have the OpenGD77 wrapping and flashing tools in your `PATH`.
You need to add the following paths from the OpenGD77 repo in your `PATH`:

- `/OpenGD77/tools/Python/FirmwareLoader`
- `/OpenGD77/firmware/tools`

Then you can simply use the following command to compile and flash to your radio:

```
meson compile -C build_arm openrtx_MODEL_flash
```

## Compiling on Linux

The firmware can be compiled with:

```
meson setup build_linux
meson compile -C build_linux openrtx_linux
```

If you are using a version of Meson older than v0.55.0, the above command will fail, compile with:

```
meson setup build_linux
ninja -C build_linux openrtx_linux -jN
```

Where N is the number of cores that you want to allocate to the build process.

## Running on Linux

To run OpenRTX on Linux you have to change a system configuration.
This is needed in order to run the uC/OS-III RTOS on Linux.

Add the following line to `/etc/security/limits.conf` replacing `user` with your user
```
user             -       rtprio          unlimited
```
And then reboot your computer.

Now you can execute the binary `build_linux/openrtx_linux` you compiled with the instructions above.

## Compile with address sanitizer
During development it may be helpful to turn on the address sanitizer.
The *asan* can help you spot buffer overflow by printing extra info after crashes.

Keep in mind that asan produces a slower build of OpenRTX and thus should only be used while testing.

To compile with asan delete the current `build_linux` directory and do
```
meson setup build_linux -Dasan=true
```
Then compile normally