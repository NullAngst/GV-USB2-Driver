Changes
=======

2026.12.07 - Documentation

* README: openSUSE section with the full zypper command (gcc, make, git, kmod, kernel-default-devel)
* README: explains that openSUSE keeps depmod, modinfo and modprobe in /usr/sbin, off a normal user's PATH, and how to run the scripts with it added
* README: kmod listed under prerequisites
* README: troubleshooting entry for "missing required commands: depmod modinfo modprobe"

Reasons for changes: on openSUSE Tumbleweed, install.sh stopped with "missing required commands: depmod modinfo modprobe" even with kmod installed, and `zypper in depmod` found nothing. The README gave no hint why.
