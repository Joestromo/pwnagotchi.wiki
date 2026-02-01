<html>
<head>
  
</head>
<body>

<h1>pwnagotchi plugins</h1>

***

<p>
Many of the plugins are "next-gen" (_ng) versions designed for modern Pwnagotchi forks like Jayofelony.

**Raspberry Pi Zero W (Legacy):** This is a 32-bit single-core board. Some "NG" plugins are optimized for 64-bit Python libraries or higher memory usage.
If you are on the original Zero W, "NG" plugins might be sluggish or fail if they rely on 64-bit dependencies.

**Raspberry Pi Zero 2 W (Modern):** This is a 64-bit quad-core board. NG plugins are designed for this. They take advantage of the extra cores and the 64-bit architecture of modern images (like Jayofelony’s).

***

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/019f354e-7340-4fd0-a31b-a0c629ebbbce" />


***

The original "Evilsocket" firmware is essentially dead. Most "NG" plugins are built specifically for:

* Jayofelony's Image: The current gold standard in 2026.
* Aluminum-Ice: Another popular modern fork.

_Warning: If you are still running an old 1.5.5 or "official" image, "NG" plugins will almost certainly crash because they expect newer versions of Python (3.9+) and Bettercap._

Many NG plugins (like memtemp_ng or agev2) refresh the screen more frequently to show "live" data. Waveshare V2/V3/V4: Handle NG plugins beautifully because they support "partial refreshing" (updating just a small number or icon without flickering the whole screen).

Inky pHAT or Waveshare V1: These often require a full-screen refresh (black/white flash) for every update. Enabling multiple NG plugins on these older screens will cause your Pwnagotchi to constanty blink, which can eventually damage the E-ink display.

**Power Consumption** - NG plugins are often "noisier"—they do more background processing (like auto-backups or constant GPS polling).

If you are running on a small battery (like the UPS-Lite or PiSugar 2), enabling 10+ NG plugins will noticeably cut your battery life (sometimes by 30-60 minutes) because the CPU stays in a high-power state to process the plugin logic.

Here is a list of pwnagotchi third party plugins and what they do.

***

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Joe/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Joe/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-size:10.0pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:1.0pt solid #CCCCCC;
	background:#FFD966;
	mso-pattern:black none;
	white-space:normal;}
.xl64
	{font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:1.0pt solid #CCCCCC;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Plugin   Name | Description
-- | --
IPDisplay | Reads   active network interface IP and renders it via UI draw hook
PwnZero | Alters   recon/deauth behavior to reduce probe, beacon, and TX activity
Tele_Pi | Implements   Telegram Bot API client; sends events and parses command updates
Touch_UI | Overrides   UI input layer to process touch events instead of buttons
Weather | Pulls   weather data from HTTP API and parses JSON for display
achievements | Monitors   internal counters and persists milestone state to disk
adsbsniffer | Uses   SDR/RTL interface to decode ADS-B packets from aircraft
age | Calculates   runtime from system clock and stores lifecycle metadata
agev2 | Same   as age, with persistent state and refactored timing logic
aircrackonly | Forces   cracking pipeline to call aircrack-ng only
aircrackonly_ng | Updated   aircrack-only workflow with task isolation
apfaker | Crafts   and transmits fake 802.11 beacon frames via monitor mode
apprise-notify | Pushes   plugin events through Apprise notification backends
auto-hotspot | Detects   loss of uplink and enables hostapd AP mode
auto-update_ng | Periodically   pulls git repos and reloads plugins
auto_backup_ng | Archives   configs/handshakes using cron-style scheduler
auto_tune | Adjusts   dwell time, channels, and aggression based on RF feedback
away_base | Compares   current BSSID/GPS against stored home profile
banthex | Submits   captured hashes to Banthex cracking API
banthex-de | Same   as banthex using DE endpoint
basiclight | Drives   GPIO pins to reflect system state via LEDs
beaconify | Injects   custom beacon frames with spoofed ESSIDs
beacons | Passively   logs detected beacon frames from monitor interface
better_apfaker | Extended   apfaker with configurable beacon parameters
better_onlinehashcrack | Wraps   OnlineHashCrack API with retries and status polling
better_quickdic | Optimized   wordlist cracking with batching
binary | Renders   binary-style animation to framebuffer
birthday | Triggers   UI/events when system date matches configured value
bitcoin | Queries   crypto price APIs and updates UI elements
blemon_plugin | Scans   BLE advertisements using BlueZ stack
bluetooth_scanner | Performs   active Bluetooth discovery via HCI
bluetoothsniffer | Passively   captures Bluetooth packets where supported
bshim | Maps   Pimoroni Button SHIM GPIO interrupts
bt-logger | Logs   discovered Bluetooth MACs and signal metadata
bt-tether_ng | Establishes   Bluetooth PAN and routes traffic
buttonshim | Button   event handler bound to UI/actions
christmas | Loads   seasonal assets and overrides UI theme
clock | Reads   system RTC and renders formatted time
clock_wav_v3 | Uses   audio output to play WAV time announcements
cmd_server | Exposes   local command execution over TCP/HTTP
console | Redirects   logs and status text to console output
counter | Increments   and persists event counters
crack_house | Automates   local cracking via hash conversion + tools
crack_house-dev | Development   branch with experimental logic
cuffs | Detects   conditions blocking deauth/assoc actions
darkmode | Overrides   UI palette to dark color scheme
dashboard | Aggregates   system metrics into unified display
dashboard2 | Modular   dashboard with plugin widgets
deauth | Actively   injects deauth frames via monitor interface
deauthenticator | Applies   policies to when/how deauth is used
discohash | Identifies   and indexes new hash material
discord | Sends   event notifications via Discord webhooks
display-aircrack | Parses   and displays aircrack-ng stdout
display-password | Renders   cracked PSKs on display
display-password-qr | Encodes   PSK into QR and renders bitmap
display-text | Displays   static or dynamic text strings
display_settings | Reads   config values and displays them
display_version | Shows   firmware and plugin version info
dns_spoof_detector | Analyzes   DNS replies for mismatched IPs
dropbox_ul | Uploads   files via Dropbox REST API
educational-purposes-exclusively | Injects   disclaimer messages into UI/logs
educational-purposes-only | Same   as above with stricter enforcement
enable_assoc | Enables   association logic in state machine
enable_deauth | Toggles   deauth feature flags
enterprise | Adds   WPA-Enterprise handshake handling
example_ng | Reference   implementation of plugin hooks
exp | Awards   XP based on actions and time
expv2 | Revised   XP scaling and persistence
ext_wifi | Loads   drivers for external USB Wi-Fi adapters
f0xtr0t | Experimental   behavior and AI state overrides
fake | Simulates   activity without RF transmission
fancyserver | Serves   web UI via embedded HTTP server
fireworks | Draws   animated effects to framebuffer
fix_brcmf_plugin | Applies   Broadcom driver workarounds
fix_region | Sets   regulatory domain to unlock channels
fix_services_ng | Restarts   or repairs failed services
flipperLink | Communicates   with Flipper Zero over serial/BLE
fluxmod | Orchestrates   Fluxion-style attack steps
fortune_cookie | Selects   and displays random strings
gpio_buttons_ng | Interrupt-driven   GPIO button handler
gpio_shutdown | Triggers   safe shutdown via GPIO pin
gps-plus | Parses   extended NMEA GPS fields
gps_error | Detects   GPS timeouts and invalid fixes
gps_fix | Resets   GPS device or daemon
gps_grid | Renders   coordinate grid from GPS data
gps_live | Streams   live GPS updates to UI/web
gps_more | Displays   extended GPS statistics
gps_ng | Refactored   GPS abstraction layer
gps_sat | Displays   satellite count and SNR
gpsd | Interfaces   with gpsd daemon socket
gpsdeasy | Simplified   GPS wrapper
gsmfake | Detects   suspicious GSM cell behavior
handshaker | Manages   capture and storage of handshakes
handshakes-dl | Downloads   handshakes from peers/services
handshakes-dl-hashie | Downloads   then converts handshakes
hashbot | Automates   submission of hashes to services
hashespwnagotchi | Visualizes   hash statistics
hashie | Converts   and processes capture files
hashie-hcxpcapngtool | Wraps   hcxpcapngtool execution
hashie_ng | Updated   hash processing pipeline
hashieclean | Removes   invalid/duplicate hashes
home_base | Stores   trusted network identifiers
hp_educational-purposes | HP-specific   disclaimer injector
httpserver | Lightweight   embedded HTTP server
hulk | Uses   aggressive cracking heuristics
instattack | Triggers   attacks immediately on capture
internet-conection | Checks   reachability via ping/HTTP
internet-connection | Network   connectivity monitor
lcdhat | LCD   HAT framebuffer driver
lcdhatcontrols | Maps   LCD HAT buttons to actions
led | Sets   LED states based on status flags
led-ng | Modular   LED driver system
logtail_ng | Streams   log output in real time
mac_adress_logger | Logs   observed MAC addresses
mac_randomizer | Randomizes   interface MAC before use
mad_hatter | Experimental   state machine modifications
mastodon | Posts   events via Mastodon API
memtemp-plus | Polls   system memory and temperature
memtemp_adv | Advanced   metric collection via /proc
memtemp_ng | Refactored   system metrics collector
meshpwnstic | Experiments   with mesh peer comms
miyagi | Training/learning   behavior profile
more_uptime | Persists   extended uptime stats
morse_code | Encodes   messages as Morse via LED/sound
morse_code-ng | Optimized   Morse encoder
mqtt_plugin | Publishes/subscribes   to MQTT topics
mycracked_pw | Stores   cracked credentials locally
mygps | Custom   GPS data formatter
net-pos_ng | Estimates   position from network data
network_intrusion_detector | Detects   anomalous traffic patterns
network_mapper | Maps   BSSID/ESSID relationships
network_packet_sniffer | Captures   raw packets via libpcap
neurolyzer | Analyzes   behavior patterns
neurolyzerbeta | Beta   analysis engine
nextcloud | Uploads   data via WebDAV
ntfy_msg | Sends   push notifications via ntfy.sh
onlinehashcrack_ng | OnlineHashCrack   API client
partymode | Disables   ops and shows animations
pause_recon | Temporarily   halts recon loop
paw-gps | Interfaces   with PAW GPS hardware
paw-gps_ng | Updated   PAW GPS driver
phwn_hwm | Hardware   monitoring and alerts
pisugar2 | Reads   battery data from PiSugar2
pisugar3 | Reads   battery data from PiSugar3
pivoyager | Logs   wardriving data to files
potfilesorter | Parses   and sorts crack potfiles
powerutils | Power   state helpers and queries
prime_gsm_hat | Controls   GSM HAT hardware
printp | Debug/status   print abstraction
privacy-nightmare | Demonstrates   privacy leakage visually
probenpwn | Exploits   probe request behavior
pwnaget | Visualizes   age/evolution
pwnassistant | Automation   helper routines
pwnaware | Context-aware   state indicator
pwndroid | Android   device communication bridge
pwnmenu | Menu-driven   UI controller
pwnmenucmd | Extends   menu with command actions
pwnmothership | Centralized   fleet control server
pwnspeaker | Audio   output abstraction layer
pwnwatch | Watchdog   and alert system
quick_rides_to_jail | Novelty   warning plugin
quick_rides_to_jail_ng | Updated   novelty plugin
quickdic | Rapid   dictionary-based cracking
rgb | Controls   RGB LEDs
rogue_ap_detector | Detects   evil twin AP patterns
rss_voice | Fetches   RSS feeds and outputs via TTS
rtc_grid | RTC-based   timing display
screen_refresh | Forces   framebuffer redraw
service_uptime | Tracks   service runtimes
session-stats_ng | Collects   per-session metrics
show_password | Displays   cracked credentials
show_pwd | Alternate   credential display
skyhigh | Visualizes   signal strength
slack | Sends   events to Slack webhooks
snoopr | Passive   network monitoring
snooprbeta | Beta   passive monitor
sorted-password-list | Outputs   sorted password lists
sound | Audio   playback helper
spam_peers | Tests   peer handling under spam
speak_to_me | Text-to-speech   engine
spotify_now_playing | Queries   Spotify API for current track
switcher_ng | Enables/disables   plugins at runtime
tailscale | Establishes   Tailscale VPN tunnel
telegram | Telegram   bot messaging interface
terminal2 | Alternate   terminal UI renderer
test_security | Misc   security testing helpers
themes | Loads   and switches UI themes
theylive | Overlays   hidden-message visuals
timer | Countdown   and interval timer
tracker | Tracks   movement/events over time
traffic_sniffer | Analyzes   captured network traffic
tweak_view | UI   layout and scaling tweaks
twitter | Posts   updates via Twitter/X API
uncracked | Displays   remaining uncracked hashes
ups_hat_c | Controls   UPS HAT hardware
ups_lite_1_2 | UPS   Lite v1.2 driver
ups_lite_1_3 | UPS   Lite v1.3 driver
ups_lite_ng | Unified   UPS Lite support
upslite_plugin_1_3 | UPS   Lite plugin wrapper
viz | Generic   data visualization helpers
voice_gamer | Gamified   voice feedback
wanmon | Monitors   WAN connectivity
wardrive | Logs   wardriving GPS/Wi-Fi data
wardriver | Alternate   wardriving implementation
wardriver_ng | Refactored   wardriving engine
watchdog | Monitors   system health and restarts
waveshare_v3_touch | Waveshare   touchscreen driver
wd_honey_Pot | Detects   honeypot/evil twin APs
weather | Weather   API client
weather2pwn | Modifies   behavior based on weather
web2ssh | Proxies   SSH sessions via web
webcfg_ng | Web-based   configuration editor
webgpsmap_ng | Renders   GPS tracks on web map
webssh | Browser-based   SSH terminal
wifi_adventures | Gamified   recon behavior
wifi_analyser | Analyzes   Wi-Fi metrics
wifi_jammer | RF   jamming test logic
wifi_password_cracker | Automates   WPA cracking pipeline
wigle_ng | Uploads   data to WiGLE
wiglelocator | Queries   WiGLE for locations
wireguard | Establishes   WireGuard VPN tunnel
wof | Randomized   visual effect
woop_woop | Audible/visual   alert plugin
wpa-sec-list | Handles   WPA-SEC wordlists
wpa-sec_ng | WPA-SEC   API client
xp | Core   experience tracking
xp_grid | Visualizes   XP distribution



</body>

</html>


***

To install and enable plugins, in bash type the following commands

_Note - do not install and enable all if you do not require it._

<code>sudo pwnagotchi plugins update</code> - This will pull all available plugins from the respositories in /etc/pwnagotchi/config.toml

<code>sudo pwnagotchi plugins list</code> - This will display all plugins that can be installed/enabled

<code>sudo pwnagotchi plugins install PLUGIN_NAME</code> - This will pull down the .py file into /usr/local/share/pwnagotchi/custom-plugins/ directory

<code>sudo pwnagotchi plugins enable PLUGIN_NAME</code> - This will enable the feature and put it's configuration in /etc/pwnagotchi/config.toml

Many plugins require user intevention to configure its settings and not all are plug and play

</body>

</html>


</p>

</body>
</html>