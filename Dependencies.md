**Dependencies**

- glib_ver, version: '>= 2.67.1'
- gio-2.0, version: glib_ver
- gio-unix-2.0, version: glib_ver
- glib-2.0, version: glib_ver
- gmodule-no-export-2.0, version: glib_ver
- gnome-autoar-0, version: '>= 0.4.0'
- gnome-desktop-3.0, version: '>= 3.0.0'
- gtk+-3.0, version: '>= 3.22.27'
- libhandy-1, version: '>= 1.1.90'
- libm, version: 'latest'
- libportal, version: '>= 0.5'
- libportal-gtk3, version: '>= 0.5'
- tracker-sparql, version: 'latest'
- libxml-2.0, version: '>= 2.7.8'

**Additional dependencies:**

- If using `selinux`, then {(libselinux, version: '>= 2.0')}
- If using `extensions`, then {('gexiv2', version: '>= 0.14.0'), ('gstreamer-tag-1.0'), ('gstreamer-pbutils-1.0')}

**Runtime dependencies:**

- [Bubblewrap](https://github.com/projectatomic/bubblewrap) installed. tag:security.
- [Tracker (including tracker-miners)](https://gitlab.gnome.org/GNOME/tracker) properly set up and with all features enabled. tag:indexing.