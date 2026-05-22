# jarton-discord-bridge

Reads the JartonMC announcements Discord channel (`1392986806546333787`) and writes the last 50 messages to a JSON file (default `/var/www/jarton.me/api/announcements.json`). The Jarton Client launcher reads that file on a 5-minute poll, so the home tab's announcement bar updates within ~6 minutes of a new Discord post.

## Deploy on the JartonMC VPS

These steps assume the bridge runs as a `jarton` user and nginx serves `/var/www/jarton.me/`. Adjust paths if your layout differs.

### 1. Create a Discord bot

1. https://discord.com/developers/applications → New Application → name it "Jarton Announcements Bridge"
2. Sidebar → **Bot** → Add Bot → enable **Message Content Intent** + **Server Members Intent**
3. Copy the bot **Token** — you'll set it as `JARTON_DISCORD_TOKEN`
4. Sidebar → **OAuth2 → URL Generator** → scope `bot` → permissions: **View Channels**, **Read Message History**
5. Open the generated URL, invite the bot to the JartonMC server
6. In the server, give the bot read access to the `#announcements` channel (it's channel id `1392986806546333787`)

### 2. Install on the VPS

```bash
ssh jartonmc  # SSH alias per the JartonMC VPS skill
sudo useradd -r -s /usr/sbin/nologin jarton 2>/dev/null || true

sudo mkdir -p /opt/jarton-discord-bridge
sudo chown jarton:jarton /opt/jarton-discord-bridge

sudo -u jarton git clone https://github.com/JartonMC/jarton-discord-bridge.git /opt/jarton-discord-bridge
# (or scp the bridge.py from this folder to /opt/jarton-discord-bridge/)

cd /opt/jarton-discord-bridge
sudo -u jarton python3 -m venv .venv
sudo -u jarton .venv/bin/pip install -U pip "discord.py>=2.4"
```

### 3. Configure

```bash
sudo tee /etc/jarton-discord-bridge.env >/dev/null <<EOF
JARTON_DISCORD_TOKEN=<paste-token-here>
JARTON_OUTPUT_PATH=/var/www/jarton.me/api/announcements.json
EOF
sudo chmod 640 /etc/jarton-discord-bridge.env
sudo chown root:jarton /etc/jarton-discord-bridge.env

sudo mkdir -p /var/www/jarton.me/api
sudo chown jarton:jarton /var/www/jarton.me/api
```

### 4. Run as a systemd service

```bash
sudo cp jarton-discord-bridge.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now jarton-discord-bridge
sudo journalctl -u jarton-discord-bridge -f
```

You should see `connected as <bot-username>; watching channel 1392986806546333787` followed by `wrote N announcements`.

### 5. Verify

```bash
curl -s https://jarton.me/api/announcements.json | jq '.entries[0]'
```

### 6. Point the launcher at the live endpoint

After the JSON is live at `https://jarton.me/api/announcements.json`, update the launcher's `NewsService` default endpoint and ship a new build. Until then the launcher reads the seeded `announcements.json` from the CDN.

## Local dev

```bash
python3 -m venv .venv
.venv/bin/pip install "discord.py>=2.4"
JARTON_DISCORD_TOKEN=... JARTON_OUTPUT_PATH=./announcements.json .venv/bin/python bridge.py
```
