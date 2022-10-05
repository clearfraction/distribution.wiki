Dbus and systemd services need symlinks to work correctly, 'cause systemd and dbus can't load any configuration from `/opt`.

### Application list

* [playerctl](https://github.com/clearfraction/waybar)
* [waybar](https://github.com/clearfraction/playerctl)

### How to create symlinks

```
ln -s /opt/3rd-party/bundles/clearfraction/usr/share/dbus-1/services/org.mpris.MediaPlayer2.playerctld.service
 /usr/share/dbus-1/services/org.mpris.MediaPlayer2.playerctld.service

ln -s /etc/systemd/user/waybar.service /usr/lib/systemd/user/waybar.service
```