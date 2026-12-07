Changes
=======

2026.12.07 - Backend fix / Documentation

* install.sh: appends /usr/sbin and /sbin to its PATH, so depmod, modinfo and modprobe are found on distros that leave those off a normal user's PATH (openSUSE). Appended, never prepended, so nothing already on PATH is overridden. update.sh runs install.sh, so it gets the fix too
* README: openSUSE section with the full zypper command (gcc, make, git, kmod, kernel-default-devel)
* README: kmod listed under prerequisites
* README: troubleshooting entry for "missing required commands: depmod modinfo modprobe"

Reasons for changes: on openSUSE Tumbleweed, install.sh stopped with "missing required commands: depmod modinfo modprobe" even with kmod installed, `zypper in depmod` found nothing, and -d couldn't help because the command check runs before it installs anything. The README gave no hint why.
