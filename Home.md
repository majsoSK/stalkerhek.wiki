1. Extract Stalker portal connection details from STB box.
To extract all the authentication details, use wireshark to capture HTTP requests and analyse them by hand. I used capture filter port 80 and tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x47455420 and display filter http.request.method == GET. You will likely want to use MITM attack using [arpspoof](https://www.irongeek.com/i.php?page=security/arpspoof). You will also need to restart TV box when capturing requests to see your TV box logging into stalker portal with stored authentication details. If you are smart/lucky enough, you can use port mirroring on your router and wireshark on the mirrored-to port. Anyway, you must capture the traffic in any way you can.

Tip: In wireshark you need to find HTTP request containing action=get_profile which contains most of the details. For username/password pair, you should search for URL containing action=do_auth, which might not exist if you do not require credentials for authentication with Stalker middleware (in such case, remove username and password fields from your config, or leave them both empty). All of this can be filtered out using single display filter http.request.full_uri contains "action=do_auth" or http.request.full_uri contains "action=get_profile".

You will need the following details extracted from the wireshark logs (see stalkerhek.example.yml file):

model - from request headers
sn (serial number) - from URL
device_id - from URL
device_id2 - from URL
signature - from URL
mac - from request headers
login - from URL
password - from URL
timezone - from request headers
location (URL address) - from URL
token - from request headers, next to "Bearer ". Does not matter that much since stalker server should issue new token if provided is in use.
Regarding URL address/location: If your tv box connets to http://domain.example.com/stalker_portal/server/load.php?... then it's going to be http://domain.example.com/stalker_portal/server/load.php. If it connects to http://domain.example.com/portal.php?..., then it's going to be http://domain.example.com/portal.php. Wireshark will tell you where it connects. :)

All this info will be visible in the URLs or request headers (everything should exist in wireshark capture).

2. Configuration
Create configuration file as per below commands:

cp stalkerhek.example.yml stalkerhek.yml
vim stalkerhek.yml
Note: For proxy:rewrite configuration option documentation, see [Services](https://github.com/erkexzcx/stalkerhek/wiki/Services#proxy-service).

3. Build application
First, you have to download & install Golang from [here](https://golang.org/doc/install). DO NOT install Golang from the official repositories because they contain outdated version which is not working with this project.

To ensure Golang is installed successfully, test it with go version command. Example:

$ go version
go version go1.16.2 linux/amd64
Then build the application and test it:

go build -ldflags="-s -w" -o "stalkerhek" ./cmd/stalkerhek/main.go
./stalkerhek -help
./stalkerhek -config stalkerhek.yml
If you decide to edit the code, you can quickly test if it works without compiling it:

go run ./cmd/stalkerhek/main.go -help
go run ./cmd/stalkerhek/main.go -config stalkerhek.yml
4. Using application
HLS service
I suggest first testing with CURL:

curl http://<ipaddr>:9999/iptv
If you see there are channels loaded, use above URL in VLC.

Proxy service
Check if you can get response using CURL from the real Stalker middleware URL:

curl http://example.com/stalker_portal/server/load.php
Do the same, but replace host:port with this service host:port as per below example:

curl http://ipaddr>:8888/stalker_portal/server/load.php
You should get the same response.

If response was the same, it means proxy service is working and you can now use this proxy service URL as stalker portal URL.

Note that this service is not appending, but replacing values on-the-fly. It means you have to leave credentials, serial numbers, device IDs etc. non empty, otherwise client would not send them and configuration would not work. In other words, add any fake details to your Stalker IPTV client's configuration.

Instructions for Kodi: In Kodi Stalker addon settings, use Portal URL in the same format as you tested with CURL above (http://ipaddr>:8888/stalker_portal/server/load.php). Add any fake username/password, any numbers/letters in device IDs, serial numbers etc. Restart Kodi and :tada:.

Instructions for other apps: Same as Kodi, except Stalker URL is slightly different - http://ipaddr>:8888/stalker_portal/c. Add any fake username/password, any numbers/letters in device IDs, serial numbers etc. Restart and :tada:.

5. Installation guidelines
Copy/paste file stalkerhek.service to /etc/systemd/system/stalkerhek.service.
Edit /etc/systemd/system/stalkerhek.service file and replace myuser with your non-root user. Also change paths if necessary.
Perform systemctl daemon-reload.
Use systemctl <enable/disable/start/stop> stalkerhek.service to manage this service.
P.S. Sorry for those who are looking for binary releases or dockerfile - I will consider it when this project becomes more stable.