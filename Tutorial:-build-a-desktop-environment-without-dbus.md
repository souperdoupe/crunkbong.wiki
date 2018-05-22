## Part 1: Base setup

`debootstrap --arch amd64 ascii /mnt http://pkgmaster.devuan.org/merged`

copy any special files to the new system. (e.g. /usr/local/bin/*)

chroot into the new system to install software and edit files,

create root password and create a user.

`echo "APT::Install-Recommends \"no\";" > /etc/apt/apt.conf.d/norecommends`

### edit  /etc/apt/preferences.d/avoid-systemd to exclude dbus and libsystemd0.

Package: systemd-sysv
Pin: release o=Debian
Pin-Priority: -1

Package: *systemd*
Pin: release n=ascii
Pin-Priority: -1

Package: dbus
Pin: release n=ascii
Pin-Priority: -1

### Install some packages

apt-get install rsync bash-completion busybox kbd locales firmware-linux-free deborphan unzip lvm2 cryptsetup sshfs \
hwinfo alsa-utils moc pppoeconf pppconfig pppoe ntfs-3g dosfstools curl \
live-boot live-config live-boot-initramfs-tools live-config-sysvinit squashfs-tools xorriso pmount pv \
syslinux syslinux-common syslinux-utils isolinux  xz-utils gdisk parted hexedit iftop smartmontools lm-sensors \
hdparm testdisk fdupes irssi iptraf ethtool  scrot wipe mlocate wireless-tools wpasupplicant \ # get libdbus-1-3 here
gddrescue screen feh hddtemp p7zip-full partimage pm-utils sysv-rc-conf tree wodim htop bzip2 whois \
lsb-release file setnet net-tools cifs-utils mdadm arp-scan \
dialog live-boot-doc live-config-doc refractainstaller-base refractasnapshot-base \
btrfs-tools btrfs-progs pciutils psmisc rename tcpd usbutils uuid-runtime dnsutils \
eject telnet usbutils util-linux-locales vrms mutt sudo

