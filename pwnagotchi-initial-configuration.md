<html>
<head>
  
</head>
<body>

<h1>pwnagotchi initial configuration</h1>

***

<img width="659" height="192" alt="image" src="https://github.com/user-attachments/assets/d417d6fc-b31e-436c-8323-f6d5ac9e7a55" />

***

<img width="718" height="482" alt="image" src="https://github.com/user-attachments/assets/93a791d1-591a-4aaa-b18f-426ce2f6acaa" />

***

<p>Initial Configuration & Security

Once you have successfully SSH'd into your Pwnagotchi and are greeted by the command line, your first priority is security. Since these devices use universal default passwords, they are vulnerable until you change them.

***

**1. Change the Default Passwords:**
You need to update the password for both the Root (administrator) and Pi (user) accounts.

* Elevate to Root: Type <code>sudo -i</code> and press Enter.
* Change Root Password: Type <code>passwd</code>, press Enter, and follow the prompts to set a new, secure password.
* Change Pi User Password: Type <code>passwd pi</code>, press Enter, and set a new password for the standard user.

***

**2. Understanding the Config File:**
The heart of your device is the Configuration File, located at: /etc/pwnagotchi/config.toml
This file controls everything: screen settings, plugins, Wi-Fi whitelisting, Bluetooth tethering, and even your Pwnagotchi’s facial expressions.

**Creating the File:**
There are two ways to generate your initial config:

* The Wizard: Type <code>sudo pwnagotchi --wizard</code> for a guided setup.
* Manual Creation: Type <code>sudo touch /etc/pwnagotchi/config.toml</code> to create a blank slate.

**Note:** _Regardless of how you start, you will likely end up manually editing this file as you add more features and plugins._


***

**3. Essential "Back Pocket" Settings:**
To ensure your Pwnagotchi works correctly and doesn't accidentally attack your own devices, you need to define your "Home" parameters.

**Pro Tip:** _Copy this block and save it in a notepad on your computer. Whenever you re-image your SD card, you can quickly paste this back in to restore your core settings._

***

<code>main.name = "pwnagotchi"
main.lang = "en"
main.whitelist = [
 "Hide Yo Kids, Hide Yo Wifi",
 " XX:XX:XX:XX:XX:XX ",
]
main.plugins.bt-tether.enabled = true
main.plugins.bt-tether.phone-name = "Joe's S25"
main.plugins.bt-tether.phone = "android"
main.plugins.bt-tether.mac = "XX:XX:XX:XX:XX:XX"
main.plugins.bt-tether.ip = "192.168.44.44"</code>

<code>ui.display.enabled = true
ui.display.type = "waveshare_3"
ui.display.color = "black"</code>


***

**Required Fields to Configure:**
* Home Wi-Fi: Add your SSID to the whitelist so your Pwnagotchi doesn't deauthenticate your own network.
* Bluetooth Tethering: Add your phone’s Bluetooth Name and MAC address.
* Device Version: Specify your phone type (iOS or Android) to ensure the data connection handshake works.

***

**4. How to Edit the File:**

To paste your settings into the file, use the built-in text editor: I prefer VIM over NANO but VIM might not be installed by default so I will instruct in NANO.

Type <code>sudo nano /etc/pwnagotchi/config.toml</code>.

* Paste your configuration code.
* Press Ctrl + O, then Enter to save.
* Press Ctrl + X to exit.

Restart the service to apply changes: <code>sudo systemctl restart pwnagotchi</code>.

***


[**Next page : Bluetooth-Tethering --->**](https://github.com/Joestromo/pwnagotchi/wiki/Bluetooth-Tethering)
.</p>

</body>
</html>