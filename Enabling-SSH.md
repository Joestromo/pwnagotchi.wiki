<html>
<head>
  
</head>
<body>

<h1>Enabling SSH - Configuring Network Sharing (Windows)</h1>

***

<p>Configuring Network Sharing (Windows) - To communicate with your Pwnagotchi and give it internet access for updates, you must configure your computer to treat the Pwnagotchi as a networked device via the RNDIS protocol.

***

<img width="930" height="570" alt="image" src="https://github.com/user-attachments/assets/12c62a48-0426-4820-9055-231e31486c89" />

***

<img width="940" height="234" alt="image" src="https://github.com/user-attachments/assets/95cd0f23-ae53-4688-9162-febbcd98f130" />


***


1. **Identify the RNDIS Adapter:** Connect your Pwnagotchi to your PC via the Data port (not the power port).
Open Network and Internet Settings > Change adapter options. Look for a new connection to appear. 

***

<img width="940" height="212" alt="image" src="https://github.com/user-attachments/assets/017ca218-8a1c-4d51-9851-570ffc3b4b79" />

***

It is usually labeled as an Ethernet connection with a description like "Remote NDIS Compatible Device.


"**Troubleshooting Tip**: _If you don't see the RNDIS adapter, open Device Manager (devmgmt.msc) and check under Network Adapters or Ports. If there is a yellow exclamation mark, right-click it and select Update Driver_.

***

<img width="684" height="614" alt="image" src="https://github.com/user-attachments/assets/f6929b06-0460-4440-b1e0-75fc51e3e6b5" />

***

**2. Share Your Internet Connection:** You need to "share" your actual internet connection to the Pwnagotchi.
Find your Main Ethernet or Wi-Fi adapter (the one you use to get online). Right-click it and select Properties.

Go to the Sharing tab. Check the box: "Allow other network users to connect through this computer's Internet connection."In the "Home networking connection" dropdown, select the RNDIS adapter you identified in the previous step.Click OK.

***

<img width="1116" height="471" alt="image" src="https://github.com/user-attachments/assets/86e33e71-82bb-44b5-b927-b750c52cabe2" />

***

**3. Verify the Connection:** Once sharing is enabled, Windows should assign the gateway address.
Open Command Prompt (cmd) and type: <code>ping 10.0.0.1</code>

***

<img width="633" height="720" alt="image" src="https://github.com/user-attachments/assets/05e67b44-f28b-4d01-9237-e9cb3d0b695b" />

***

If you get a reply, the network bridge is active.

***

**Step 4: Your First SSH Login: ** Now that the network is established, you can log into the Pwnagotchi's terminal to begin configuration.Open Command Prompt or PowerShell. Enter the following command.

<code>ssh pi@10.0.0.2</code>

Use a GUI program like Putty if you prefer.

When prompted for a password, use the default credentials:

**Username** - pi
**Password** - raspberry

<img width="702" height="683" alt="image" src="https://github.com/user-attachments/assets/5b767c5a-5428-43e6-8542-9cae5b1c4142" />

***
[**Next page : pwnagotchi initial configuration --->**](https://github.com/Joestromo/pwnagotchi/wiki/pwnagotchi-initial-configuration)
</p>

</body>
</html>