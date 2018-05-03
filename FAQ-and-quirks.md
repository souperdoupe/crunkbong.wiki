## Why does crunkbong boot without any windows?
The intent is to keep as minimal a session as the user desires.  For a graphical session, run `startx`.  Your two options for window managers are openbox and dwm.  Either can be specified in ~/.xinitrc

## How do I launch programs?
Use a terminal; press ctrl+D in openbox to run dmenu_run; or press alt+P in dwm for dmenu_run.

## Where is the menu?
In openbox, right-click on the taskbar or desktop.  In dwm, there is none, and you should use dmenu_run as described above.

## Why does the panel have no dynamic menu?
Short story: as it turns out, menus have unreasonable dependencies.  This includes: dbus, alien file managers, session-only requirements (eg, KDE dependencies), and so forth.  For this project's goals, it isn't worth it.  If you know of any sensible alternatives, feel free to leave a request!

Crunkbong is made to be used in a live session.  If you desire a menu, feel free to install one within a live session, or modify the iso.

## Will you include tor?
Short answer: probably not.  Tor may be anonymous, but whoever controls the nodes controls your session.  NSA leaks revealed some crucial information that is worth reading for anyone who believes tor to be a holy grail of anonymity.  A proxy or VPN is a better solution.

https://www.schneier.com/blog/archives/2013/10/how_the_nsa_att.html

