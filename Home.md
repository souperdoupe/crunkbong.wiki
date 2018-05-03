# C R U N K B O N G

# About crunkbong

Many Linux projects feature beautiful desktop backgrounds, polished user interfaces, and extensive, easy-to-use software.  Screenshots boast their feature-rich userspace, which rivals commercial operating systems' refined aesthetics.  They are attractive, well-known, and highly praised.

Crunkbong is not one of them.

Crunkbong is a switchblade for Linux.  I feel like a switchblade is a great example of the KISS philosophy: it does one thing really well.  You won't always need to use one.  However, when the right time comes, you'll be glad you had it.  Also, it's fairly small, and meant to be kept on hand for whenever a need arises.

I wanted to construct a user experience based on the same framework, one that is small (~300mb), can fit in your pocket (on a USB drive), and used for a specific purpose: to get information from point-A to point-B, whether locally or across a network.

While you can absolutely install and customize it to your preference, or even use it as a resource to debootstrap your own Debian-based build, it really isn't suitable for everyday needs -- for most people.  By default, crunkbong boots to a console.  If one wishes to use a graphical session, the user can specify (in ~/.xinitrc) whether to run openbox-session (default) or dwm, and run "startx".  

Crunkbong is a means to accomplishing several specific ends with no commitment: you perform your task, and go back to the real world. 

# The do's and not-do's of crunkbong

*Features*:

**Network analysis  (wireshark/tshark, tcpdump, iftop)**.  We all know that one person who asks for your help with their atrocious internet.  If their network is malware-ridden enough, you probably don't want a persistent live session; but you might want some detailed network monitors.

**Penetration testing (aircrack-ng, reaver)**.  Personal networks only.  Can be useful for testing how secure your network is, and for executing proof-of-concepts for recent network vulnerabilities.

**File recovery (testdisk, ntfs-3g).**  If you've never recovered data from a failing hard drive, it's like getting the last will and testimony from a dying man with Alzheimer's.  Hopefully these tools will make it easier for your device's final moments.

**Other useful things (openvpn, ssh, tmux, custom shell scripts)**.  It is built on devuan because I agree with their openness to other inits.  Crunkbong uses sysv, and may use sinit/daemontools in future releases. 

For questions and a list of non-features, please see the "FAQ and quirks" page: https://github.com/souperdoupe/crunkbong/wiki/FAQ-and-quirks

# See also...

Suckless.org's philosophy/manifest: https://suckless.org/philosophy/

Devuan's official position on inits: https://www.devuan.org/os/init-freedom/

The Rise of "Worse is Better" (essay): https://www.jwz.org/doc/worse-is-better.html

Friends of crunkbong (other devuan derivatives): https://devuan.org/os/partners/devuan-distros