<html>
<head>
  <title>Imaging</title>
</head>
<body>

<h1>My Pwnagotchi Setup: A Lesson in Persistence (and Flashing Tools)</h1>

<img width="1095" height="365" alt="EIca4a-WkAAC_4Q" src="https://github.com/user-attachments/assets/79bf8236-6fb2-49ad-8b53-abf66f1a8b6d" />


***

<p>Setting up a Pwnagotchi requires more than just the right hardware; it requires the right software combination. 

If the standard installation methods are failing you, follow this to ensure a successful build.

**Step 1:** Selecting the Right ImageBefore you begin, you need to choose your firmware. While the latest official release is v2.9.5 (as of January 2026), newer builds can occasionally be unstable depending on your specific Raspberry Pi revision.Official Sources: Download from the official Pwnagotchi website or trusted community forks on GitHub.Pro Tip: if you experience boot loops or crashes with v2.9.5, many users (myself included) find that v1.5.5 offers a significantly more stable "final build" experience.

***

**Step 2:** While the Raspberry Pi Imager is a popular choice, it frequently fails during the finalization stage of Pwnagotchi builds. For a higher success rate, use balenaEtcher.Load the Image: 

* Launch balenaEtcher and click "Flash from file." 
* Navigate to and select your downloaded .img file.
* Select Target: Choose your MicroSD card. (Double-check that you haven't selected a system drive or external hard drive)
* Initiate Flash: Click "Flash!" 

***

<img width="940" height="597" alt="image" src="https://github.com/user-attachments/assets/b2bc4a89-051e-4ff5-b98f-8ffd14ffbaec" />

***

<img width="940" height="596" alt="image" src="https://github.com/user-attachments/assets/1fc573fa-f034-4a13-9447-ac01ee37eba1" />

***

<img width="940" height="580" alt="image" src="https://github.com/user-attachments/assets/d09c7470-2f66-4c9f-91fe-c4305f1e1781" />

***

...and wait for the validation process to complete.

***


**Step 3:** Troubleshooting Common Failures - If the flash fails, do not panic. Use the following checklist to isolate whether the issue is the file, the hardware, or the port. 

* Swap to a different USB port or try a different card reader.
* Format the SD card in Windows to reset the partition table, then retry.
* Corrupt Image - Re-download the .img file or try a different version (e.g., v1.5.5).
* Recurring Errors - Run h2testw_1.4 to check the SD card for physical sectors that may be dead.

Note: If your card continues to fail verification, it is likely a hardware fault. Testing with a tool like h2testw is the only way to confirm if the SD card is "fake" or failing.

***

Once the card is successfully flashed, it is time to build the unit. Yippee

* Mount Screen: Carefully press your Waveshare screen onto the GPIO pins of the Raspberry Pi. Ensure the pins are aligned perfectly to avoid bending them.
* Insert Storage: Slide your MicroSD card into the slot.
* Connect Cables: * Power Cable: Connect to the power port. The Power port on a Pi Zero is on the left
* Data Cable: Connect the data port to your computer. The USB data port on the Pi Zero is on the right of the power.
* HDMI Cable: Connect a mini-HDMI cable to an external monitor.

<img width="361" height="379" alt="image" src="https://github.com/user-attachments/assets/81885ba4-4608-4d19-8bd4-1e43087dc30b" />

***

**Step 4:** The First Boot (The "Blind" Phase)

_Crucial Tip: Do not rely on the Waveshare e-ink screen for the first 5–10 minutes._

Many beginners assume the flash failed because the e-ink screen remains blank or static. The screen often won't refresh until the initial setup scripts are complete.

Use a Monitor: Always connect a mini-HDMI cable to a computer monitor for the first boot. This allows you to see if the installation hangs or if it’s progressing through the RSA key generation.

The Ping Test: Once you think it's ready, try to ping the default localized IP: 10.0.0.1. If you get a response, your Pwnagotchi is alive, even if the screen hasn't updated yet!

***

[**Next page : Enabling SSH --->**](https://github.com/Joestromo/pwnagotchi/wiki/Enabling-SSH)
</p>



</body>
</html>