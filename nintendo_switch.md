The "jtegranx" ebuild (also in this repo) includes udev rules to identify and allow user-level access to the switch over USB. That access is given to members of the "nintendo_switch" group, which this ebuild creates.

After this is installed you can add a user to this group via

`# usermod -aG nintendo_switch YourUserHere`