Dbus and systemd services need symlinks to work correctly, 'cause systemd and dbus can't load any configuration from `/opt`.

### Application list

* [playerctl](https://github.com/clearfraction/waybar)
* [waybar](https://github.com/clearfraction/playerctl)
* [xdg-desktop-portal-wlr](https://github.com/clearfraction/xdg-desktop-portal-wlr)
* [mako](https://github.com/clearfraction/mako)
* [keyd](https://github.com/clearfraction/keyd)


### How to create symlinks

```
ln -s /opt/3rd-party/bundles/clearfraction/usr/share/dbus-1/services/org.mpris.MediaPlayer2.playerctld.service
 /usr/share/dbus-1/services/org.mpris.MediaPlayer2.playerctld.service

ln -s /opt/3rd-party/bundles/clearfraction/etc/systemd/user/waybar.service /usr/lib/systemd/user/waybar.service

ln -s /opt/3rd-party/bundles/clearfraction/usr/share/dbus-1/services/org.freedesktop.impl.portal.desktop.wlr.service /usr/share/dbus-1/services/org.freedesktop.impl.portal.desktop.wlr.service
ln -s /opt/3rd-party/bundles/clearfraction/usr/lib/systemd/user/xdg-desktop-portal-wlr.service /usr/lib/systemd/user/xdg-desktop-portal-wlr.service


ln -s /opt/3rd-party/bundles/clearfraction/usr/share/dbus-1/services/fr.emersion.mako.service
 /usr/share/dbus-1/services/fr.emersion.mako.service

ln -s /opt/3rd-party/bundles/clearfraction/usr/lib/systemd/user/keyd.service /usr/lib/systemd/user/keyd.service
```