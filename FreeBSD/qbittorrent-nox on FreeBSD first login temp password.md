
The password is not in `/var/log/messages` because the service starts it as a daemon. For qBittorrent newer than `4.6.1`, the temporary Web interface password is printed to the console when `qbittorrent-nox` runs in foreground. ([GitHub](https://github.com/qbittorrent/qBittorrent/wiki/Web-UI-password-locked-on-qBittorrent-NO-X-%28qbittorrent-nox%29?utm_source=chatgpt.com "Web UI password locked on qBittorrent NO X (qbittorrent nox)"))

### 1. Stop service

```sh
sudo service qbittorrent stop
```

### 2. Run it in foreground to show password

```sh
sudo -u qbittorrent /usr/local/bin/qbittorrent-nox \
  --profile=/var/db/qbittorrent/conf \
  --save-path=/cat/nfs/movies/Downloads \
  --webui-port=8080 \
  --confirm-legal-notice
```

Leave that terminal open.

It should print a line like:

```text
The WebUI administrator password was not set. A temporary password is provided for this session: XXXXXXXX
```

### 3. Open browser

```text
http://192.168.25.10:8080
```

Login:

```text
Username: admin
Password: the temporary password from terminal
```

### 4. In qBittorrent Web interface

Set your own password:

```text
Tools → Options → Web UI → Authentication
```

Save.

### 5. Go back to terminal

Press:

```text
Ctrl+C
```

### 6. Start normal service

```sh
sudo service qbittorrent start
sockstat -4 -6 -l | grep -iE 'qbittorrent|:8080'
```

