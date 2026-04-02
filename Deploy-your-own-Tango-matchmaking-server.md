To deploy a matchmaking server, you need:

- A server with at least 256MB RAM and static external IPv4, and at least 1Mbps bandwidth, which you may able to buy from any VPS provider. 
  - These architectures are supported: amd64, armv6, armv7-hf, arm64.

amd64 and arm64 are what commonly supplied by VPS providers. If you're not sure, keep in mind that server instance running on either Intel or AMD processors is amd64.

- We recommend you to use Debian 11 or newer. Other distro may work, but only Debian would run on such low RAM.

## Install prerequisites
If you're using non-Debian based distro (e.g. RHEL/CentOS/Rocky Linux/Alma Linux), please replace the installation command accordingly. 

If you're already logged in as root, please omit the `sudo` prefix.
```bash
sudo apt install curl wget xz-utils
```

## Download and install server binary
You can download the binary based on your server hardware architecture from here: https://github.com/HikariCalyx/tango-matchmaking-server/releases/latest

We assume you're using amd64 (which should be the most common case). Please execute following commands:
```bash
wget https://github.com/HikariCalyx/tango-matchmaking-server/releases/download/v4.0.51/tango-signaling-server_amd64-linux.xz
xz -d tango-signaling-server_amd64-linux.xz
chmod +x tango-signaling-server_amd64-linux
sudo mv tango-signaling-server_amd64-linux /usr/local/bin/tango-matchmaking-server
```

Alternately, you can upload the binary with SFTP to your server instance.

## Write service configuration file
Please create a file named `/etc/systemd/system/tango-matchmaking-server.service` with any of your preferred text editor, for example:
```bash
sudo nano /etc/systemd/system/tango-matchmaking-server.service
```

Here's the content, and edit the commented section according to your preference:
```
[Unit]
Description=Tango Signaling Server
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/tango-matchmaking-server
StandardOutput=file:/var/log/tango-matchmaking-server.log
StandardError=file:/var/log/tango-matchmaking-server_err.log

## Tango Matchmaking Server configuration
# Listening Port, uncomment following line for custom Listening port
#Environment=LISTEN_ADDR=[::]:1984
# Use X Real IP, uncomment following line if you plan to use NGINX Reverse Proxy
#Environment=USE_X_REAL_IP=false

## Pick a TURN service with your preference. Uncomment the set you want. 
## If you uncomment multiple of configuration sets, only the very first uncommented set will be applied.
# Twilio - To learn more, visit https://www.twilio.com/docs/usage/api
#Environment=TWILIO_ACCOUNT_SID=your_account_sid
#Environment=TWILIO_API_SID=your_api_sid
#Environment=TWILIO_API_SECRET=your_api_secret
# OpenTok - To learn more, visit https://tokbox.com/developer/rest/
#Environment=OPENTOK_API_KEY=your_api_key
#Environment=OPENTOK_API_SECRET=your_api_secret
# Cloudflare TURN - To learn more, visit https://developers.cloudflare.com/realtime/turn/
#Environment=CLOUDFLARE_TURN_SERVICE_ID=your_service_id
#Environment=CLOUDFLARE_TURN_SERVICE_API_TOKEN=your_api_token
# Metered - To learn more, visit https://www.metered.ca/stun-turn
#Environment=METERED_APPLICATION_NAME=your_application_name
#Environment=METERED_API_KEY=your_api_key
# Custom TURN service. See further section of this document for details
#Environment=TURN_ADDR=123.45.67.89:3478
#Environment=TURN_USER=your_turn_service_user_name
#Environment=TURN_CREDENTIAL=your_turn_service_password

[Install]
WantedBy=multi-user.target
```
Press Ctrl + X, then Y, Enter to save the edited file.

## Configure self-hosted TURN service
If you're using Twilio, OpenTok, Cloudflare or Metered, you can skip this section.

If you plan to use same server to provide TURN service, you'll need to install coturn:
```
sudo apt install coturn
```

Then, edit the `/etc/turnserver.conf` with following content, and replace contents wrapped below:
```
listening-port=3478
listening-ip=0.0.0.0
listening-ip=::
external-ip=[your_external_ip_address]
user=[turn_service_user_name]:[turn_service_password]
realm=[your_external_ip_address_or_domain]
lt-cred-mech
syslog
no-rfc5780
no-stun-backward-compatibility
response-origin-only-with-rfc5780
```

For example, if your external IP is `123.45.67.89`, assigned domain is `matchmaking.tango.example.com`, with username tango_user and the password tango_password, so you should write:
```
listening-port=3478
listening-ip=0.0.0.0
listening-ip=::
external-ip=123.45.67.89
user=tango_user:tango_password
realm=matchmaking.tango.example.com
lt-cred-mech
syslog
no-rfc5780
no-stun-backward-compatibility
response-origin-only-with-rfc5780
```
Press Ctrl + X, then Y, Enter to save the edited file, then enable it.
```bash
sudo systemctl daemon-reload
sudo systemctl enable coturn
sudo systemctl start coturn
```

## Configure NGINX reverse proxy and secured WebSocket
If you plan to host it on port 80 or 443, you should set USE_X_REAL_IP to true and configure NGINX.

Install NGINX if you haven't:
```bash
sudo apt install nginx
```

Create configuration file `/etc/nginx/sites-enabled/tango-matchmaking-server`:
```
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    listen [::]:80;
    server_name trill.example.com;

    location / {
        proxy_pass http://127.0.0.1:1984;
        proxy_http_version 1.1;
        proxy_pass_request_headers on;
        include proxy_params;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```
### SSL protection
If you prefer secured WebSocket (wss://) protocol instead of unsecured WebSocket (ws://), you'll need to request SSL certificate. 

[You can read this to learn how to request Let's Encrypt SSL certificate](https://certbot.eff.org/instructions?ws=nginx&os=snap)

## Run service

Now you can run it.

```bash
sudo systemctl daemon-reload
sudo systemctl enable tango-matchmaking-server
sudo systemctl start tango-matchmaking-server
systemctl status tango-matchmaking-server
```

## Firewall configuration
In your server dashboard, you need to expose these ports.
```
tcp/80
tcp/443
tcp/1984
tcp/3478
udp/3478
tcp/5349
udp/5349
tcp/49152-65535
udp/49152-65535
```

## Try it

In matchmaking endpoint section of Netplay tab, input: `ws://123.45.67.89:1984` or `wss://matchmaking.tango.example.com`, and enjoy. If your server is located at same country as where you and your opponent live, you'll get extremely ideal experience.