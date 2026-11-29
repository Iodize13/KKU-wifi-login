# KKU-wifi-login

POSIX shell scripts that join `kku-wifi` and log in to the KKU captive portal.

- `KKU-wifi-connect` joins the SSID through NetworkManager.
- `KKU-wifi-login` logs in to the NAC controller in front of the current access point.
- `kku-wifi-login.cron` runs `KKU-wifi-login` every 5 minutes.

## TODO

- [ ] Rewrite in Go as one static binary that runs on any x86 PC without installing anything, including `curl`.
- [ ] Publish the binary at a public URL that `wget` can download.
