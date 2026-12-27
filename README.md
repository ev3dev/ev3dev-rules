ev3dev-rules
============

Debian package that provides udev rules for the ev3dev drivers. The drivers are
part of the ev3dev kernels.

The rules let members of the `ev3dev` group use motors, sensors, ports and LEDs
without being root. They use a small program, `ev3dev-permissions`, because
starting several programs for each device is slow on the EV3.

The package also replaces the rules from `usb-modeswitch-data` with a corrected
copy. Without this, udev checks more than 400 rules for USB devices for every
device at startup. See `debian/transform`.
