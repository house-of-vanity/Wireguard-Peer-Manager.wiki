It's possible to manage Telegram bot with systemd. 

Example of unit file /etc/systemd/system/wireguard-peer-manager-bot.service:
```ini
[Unit]
Description=Wireguard Peer Manager Telegram Bot
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
Restart=always
ExecStart=/usr/bin/python3 /etc/wireguard/bot.py
Environment="TG_TOKEN=1842891488:AAELUNt..." # Update here
Environment="TG_ADMIN=tg_username" # Update here
WorkingDirectory=/etc/wireguard/

[Install]
WantedBy=default.target
```

