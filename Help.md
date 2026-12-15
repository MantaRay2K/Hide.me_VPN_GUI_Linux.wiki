# Help! Something is wrong

| Problem | Try this |
|---|---|
| It asks for my password every time | That is normal. It protects your computer. |
| "Could not run pkexec" | Install **polkit**, the part that asks for your password. |
| Start does not connect | Check that the hide.me client is installed and logged in. |
| **Stop** is greyed out | Nothing is connected, so there is nothing to stop. |
| "Couldn’t check for updates" | Check your internet connection, then click the version number again. |
| The AppImage does not open | Run the `chmod +x` line on the [Install](Install) page. On X11 you may also need `xcb-util-cursor` (Fedora, Nobara) or `libxcb-cursor0` (Ubuntu). |
| Plain icon in the taskbar | Add the app to your menu with `--install`. |

## Still not connecting?
These two commands show what the VPN says. Replace `rs` with your country code.
```bash
systemctl status hide.me@rs
journalctl -u hide.me@rs -e
```

## Where are my settings?
In the file `data_hm_vpn/settings.ini`, next to the app. Delete it to start fresh.

Still stuck? [Open an issue](https://github.com/MantaRay2K/Hide.me_VPN_GUI_Linux/issues).
