# h6 WiFi

<br>

Before moving on to the tasks, I started by going to the course website (Karvinen & Iso-Anttila 2026) and downloading the **WiFiChallenge Lab v2.5.1.ova** file from the drive link, then imported the appliance into my Oracle VirtualBox Manager.

When starting the Virtual Machine, I got an error saying the network adapter does not exist. I clicked on change it and switched the adapter from NAT to Bridged Adapter, which fixed the issue.

<img width="383" height="253" alt="kuva" src="https://github.com/user-attachments/assets/059ddfb8-8d0a-4e16-9569-0a52932ae835" />

## a) Task: Familiarize yourself with the wifi challenge lab 2.1 exercise environment, and if necessary make use of the existing instructions (Karvinen & Iso-Anttila 2026)

I navigated to the WifiChallenge Lab website https://lab.wifichallenge.com/ and logged in using my account, then navigated to the Challenges-section.

For ease of use, I had the lab open on my host Windows PC, as it seemed like the lab only had the questions itself, while getting the answers to them relied on using the virtual machine.

I noticed the keyboard seemed to be set on US, which I changed (temporarily) to Finnish with the command `setxkbmap fi`.

### Challenge 00. What is the contents of the file /root/flag.txt on the VM?

I started with the introduction challenge *00. What is the contents of the file /root/flag.txt on the VM?*

Inside the VM, I used the command `cat /root/flag.txt` to print the contents of the file. I wasn't expecting it to work just like that, but I had to test it, and to my surprise it did.

<img width="429" height="68" alt="kuva" src="https://github.com/user-attachments/assets/50c82d37-be3e-4fac-a263-b0fe96346579" />

I inserted the flag **flag{2162ae75cdefc5f731dfed4efa8b92743d1fb556}** into the lab challenge and got a success.

<img width="411" height="167" alt="kuva" src="https://github.com/user-attachments/assets/091da5a9-fc37-4726-a7c3-b4536af86c50" />

### Challenge 01. What is the channel that the wifi-global Access Point is currently using?

The next challenge *01. What is the channel that the wifi-global Access Point is currently using?* was already a bit more challenging and I had to peek at the hints offered.

<img width="186" height="126" alt="kuva" src="https://github.com/user-attachments/assets/3b3163f3-3e48-4f29-b39a-27ce8325893c" />

I looked through the manuals with `man iw | less` and `man airodump-ng | less` for a bit but found nothing that would've led me to the solution, so I had to check the walkthrough to get started.

The walkthrough (r4ulcl 2023) suggested that we needed to first put the card in monitor mode with `airmon-ng`, then scan the channels using `airodump-ng` to find the wifi-global network.¨

Following the walkthrough, I first created a new directory `mkdir ~/wifi` as suggested, then used the command `sudo airmon-ng start wlan0` to put wlan0 in monitor mode:

<img width="828" height="517" alt="kuva" src="https://github.com/user-attachments/assets/64dfaede-ba5b-4ff3-8055-bec172f478c2" />

`sudo airodump-ng wlan0mon -w ~/wifi/scan --manufacturer --wps --band abg` to scan the channels:

<img width="1151" height="669" alt="kuva" src="https://github.com/user-attachments/assets/16a8bfee-df25-423b-9a28-71811e395336" />

**44** was the correct answer.

The walkthrough did very little to explain what we actually did here, and I didn't find any other good guides about the lab on the internet, so I asked Copilot to give me a little more precise explanation of what is happening here:

Normally Wi-Fi card operates in managed mode, where you only see traffic related to networks you connect to, ignoring most Wi-Fi frames in the air.

`sudo airmon-ng start wlan0` puts the card in monitor mode, where the adapter listens to every 802.11 frame it can hear, without need for connection.

*Analogy given by Copilot:*

*Managed (Normal) mode = Listen to your own phone call.*

*Monitor mode = Listen to every conversation in the room.*

The command broken down:

`airodump-ng wlan0mon` = start the scan & packet capture tool to inspect the monitor-mode interface (wlan0mon)

`-w ~/wifi/scan` = option to write results into the given directory using the prefix (scan)

`--manufacturer` = tells airondump to perform OUI lookup

`--wps` = adds WPS (Wi-Fi Protected Setup) data

`--band abg` = to scan both 2.4 GHz and 5 GHz channels (a = 5 GHz, b = 2.4 GHz, g = 2.4 Ghz)

As a result we get different types of files where the scan is saved, in addition to displaying the info on screen when running the command:

<img width="392" height="133" alt="kuva" src="https://github.com/user-attachments/assets/05af6d4d-34fc-4151-b811-2a407129c3c9" />

### Challenge 02. What is the MAC of the wifi-IT client?

For this one I used a walkthrough Youtube-video (González 2025) as a guide. The video was in Spanish, so I used Youtube's automatic translation subtitles to understand it.

I used the same command as before `sudo airodump-ng wlan0mon -w ~/wifi/scan --manufacturer --wps --band abg`, where we can see the channel wifi-IT was using was **11**:

<img width="1177" height="33" alt="kuva" src="https://github.com/user-attachments/assets/7633454c-7b0f-4445-9770-89b47db18828" />

Next to filter the results to only channel 11 `sudo airodump-ng wlan0mon --channel 11`:

<img width="1128" height="387" alt="kuva" src="https://github.com/user-attachments/assets/63c09476-4699-44c4-9f15-b6dc5087d2eb" />

In the results we can see wifi-IT with the BSSID **F0:9F:C2:1A:CA:25**, and on the bottom a station associated with it **10:F9:6F:AC:53:52**.

<img width="420" height="176" alt="kuva" src="https://github.com/user-attachments/assets/46068e11-8c42-433a-826b-2322eecfee24" />

10:F9:6F:AC:53:52 was the correct answer.

### Challenge 06. What is the flag on the AP router of the wifi-guest network? 

Next challenge I jumped to was 06 in the OPN-section. I followed the official walkthrough for this one (r4ulcl 2023).

`sudo airmon-ng start wlan0` to start monitor mode and `sudo airodump-ng wlan0mon -w ~/wifi/scanc6 --manufacturer --wps -c6` to display access points on channel 6.

`nano open.conf` to create a new file and add the configuration into it:

```
network={
	ssid="wifi-guest"
	key_mgmt=NONE
}
```

<img width="370" height="132" alt="kuva" src="https://github.com/user-attachments/assets/be24737b-19e2-4a9a-b5d7-ca6f03e8b8fa" />

`sudo wpa_supplicant -Dnl80211 -iwlan2 -c open.conf`:

<img width="841" height="176" alt="kuva" src="https://github.com/user-attachments/assets/f6020a90-2ead-4dfa-8d05-b1118bbae1af" />

`sudo dhclient -v wlan2` in another terminal:

<img width="607" height="320" alt="kuva" src="https://github.com/user-attachments/assets/c10b8e3b-21eb-4e34-9afe-843cdaa1e569" />

On a web browser navigating to the address 192.168.10.1:

<img width="393" height="471" alt="kuva" src="https://github.com/user-attachments/assets/d3eb17dd-0e24-41c8-aa1c-31f5c196fef6" />

`sudo systemctl stop network-manager` gave an error, but the rest of the commands went through. `sudo ip link set wlan2 down` > `sudo macchanger -m b0:72:bf:44:b0:49 wlan2` > `sudo ip link set wlan2 up`:

<img width="728" height="192" alt="kuva" src="https://github.com/user-attachments/assets/620bcdac-e6c6-4156-bfd5-95f9bd521d51" />

`sudo wpa_supplicant -Dnl80211 -iwlan2 -c open.conf` > `sudo dhclient -v wlan2` > `wireshark ~/wifi/scanc6-01.cap`:

In Wireshark we can see the username **free1** and password **Jyl1iq8UajZ1fEK**, as shown in the walkthrough.

<img width="1197" height="55" alt="kuva" src="https://github.com/user-attachments/assets/a8300bf1-ea9d-4d39-8585-483039a21b37" />

<img width="598" height="142" alt="kuva" src="https://github.com/user-attachments/assets/24586dc8-0cde-44bf-8bb2-3815bfcc65f7" />

The lab didn't accept this as the correct answer, though:

<img width="429" height="140" alt="kuva" src="https://github.com/user-attachments/assets/66276fbf-c7c7-410d-9690-2c39535ddf93" />

<br>

## b) Task: Write a report about what you learned and which things surprised you as you did the exercises (Karvinen & Iso-Anttila 2026)

In all honesty I don't think I learned much else other than that airmon-ng and airodump-ng can be used to monitor network access points, to show and save data about traffic to be later inspected with programs like Wireshark. I feel like these exercises skipped a lot of basics and expected you to already have some experience on these programs. The fact that the traffic capture displayed form-inputs like username and password HTTP protocol (not HTTPS) did not surprise me, as I had already learned that in previous courses.

<br>

## c) Task: How has your attitude changed regarding WLAN security after you did the exercises? (Karvinen & Iso-Anttila 2026)

I've always been wary of public WiFis, so my attitude didn't change much, rather just solidified. I never connect to public WiFis except when necessarily, like using the network at school using my school-specific laptop. I know public WiFis can be listened to by others and sensitive information can leak if the traffic is not encrypted.

<br>

List of references:

González, P. 2025. Walktrough/Guia de Wifi Challenge Lab 2.1v | Challenges 0 - 8. Youtube-video. Watchable: https://www.youtube.com/watch?v=bF-s1hpILPU. Watched: 29.11.2026.

Haaga-Helia. n.d. WIFI. Readable: https://hhmoodle.haaga-helia.fi/pluginfile.php/5055846/mod_resource/content/1/01-WIFI.pdf. Read: 27.11.2026.

Karvinen, T. & Iso-Anttila, L. 2026. Verkkoon tunkeutuminen ja tiedustelu - ICI013AS3A-3004 Tero ja Lari - ti 11:00 pa5001 - 2026p2 +vt4. Readable: https://hhmoodle.haaga-helia.fi/course/view.php?id=49869&section=1. Read: 26.11.2026.

r4ulcl 2023. Walkthrough WifiChallenge Lab v2.0. Readable: https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/. Read: 27.11.2026.

WifiChallenge Lab. n.d. Challenges. Readable: https://lab.wifichallenge.com/challenges. Read: 26.11.2026.
