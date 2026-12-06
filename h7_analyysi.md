# h7 Analyysi / Analysis      - Nico Defaa

<br>

Work environment: Kali Linux 2026.2 Virtual Machine

As with all other weekly exercises, I started by running `sudo apt-get update && sudo apt upgrade -y` on my Virtual Machine to make sure everything is up to date.

<br>

## x) "Luntti"

Task: Create a summary / cheatsheet of the whole course's topic. Include information how you can analyze, manipulate and decrypt network traffic in practice. Technical tests on the machine not required here. (Karvinen & Iso-Anttila 2026)

### Some important general things to remember

**Wavelength** is calculated by *Velocity (speed of light) / frequency = wavelength in meters*. Online calculator: [Commsbrief](https://commsbrief.com/wavelength-calculator-calculating-wavelength-of-radio-waves/).

**Speed of light** is 299 792 458 m/s.

**AM** = Amplitude Modulation, wavelength changes, longer distance

**FM** = Frequency Modulation, frequency changes, higher sound quality

**TCP/IP Layer-stack:**

<img width="350" height="740" alt="kuva" src="https://github.com/user-attachments/assets/3b7e6177-1fb5-4eed-be0d-bbca7733f982" />

*Image from [h2_nuuh](https://github.com/nicodefaa/VerkkoonTunkeutuminen/blob/main/h2_nuuh.md)*.

### rtl_433

Install: `sudo install install rtl_433`

Version and devices check: `rtl_433` or `/usr/bin/rtl_433`

Analyze a file: `rtl_433 filename` (eg. `rtl_433 test.cs8`)

More in: [h3_aaltoja_harjaamassa (b, c, d)](https://github.com/nicodefaa/VerkkoonTunkeutuminen/blob/main/h3_aaltoja_harjaamassa.md)

### URH (Universal Radio Hacker)

Install: `sudo apt-get install pipx` > `pipx install urh`

Fix if visual graph not showing: `pipx runpip urh install "PyQt6<6.12"`

To run: `urh`

Crop to selection:

<img width="419" height="377" alt="kuva" src="https://github.com/user-attachments/assets/e2b5fb44-c57f-4c76-83bb-3b26518a79c7" />

Raw bits selected with the corresponding wave:

<img width="500" height="328" alt="kuva" src="https://github.com/user-attachments/assets/df18b050-6cb8-412f-ae20-4cf5e34b2755" />

### APDU commands

Mandatory 4-byte header and optional body.

Host sends command APDU, card (reading device) answers with response APDU.

Header: CLA Class (1 byte) > INS Instructions (1 byte) > Parameter1 (1 byte) > Parameter2 (1 byte)

Body: Lc Length (e.g. 07 for 7 following bytes) > Data (the following X bytes) > Le (expected length of the response)

<img width="1293" height="161" alt="kuva" src="https://github.com/user-attachments/assets/45266c16-75e8-4e14-86d8-779bf46f48d9" />

More: [h4_NFC_RFID (b)](https://github.com/nicodefaa/VerkkoonTunkeutuminen/blob/main/h4_NFC_RFID.md)

### Aircrack-ng

Monitor a network interface card: `airmon-ng start wlan0`

Start a scan: `airodump-ng wlan0mon`

Add to scan:

- Save results in files: `-w ~/wifi/scan`
- OUI Lookup: `--manufacturer`
- WPS data: `--wps`
- Scan both 2.4GHz and 5GHz: `--band abg`

More: [h6_wifi (a)](https://github.com/nicodefaa/VerkkoonTunkeutuminen/blob/main/h6_wifi.md)

<br>

## a) "Analysoi signaali"

Task: Find or create an example signal and analyze it using your chosen tool. Cannot be the same combination of signal+tool used in previous exercises. (Karvinen & Iso-Anttila 2026)

I chose the file **g001_433.96M_250k.complex16u** to analyze from Karl Lohner's github post that also included a walkthrough for the analysis (Lohner n.d.).

`urh` to start URH and open the file from the menu. With autodetected parameters it looked like this:

<img width="1342" height="499" alt="kuva" src="https://github.com/user-attachments/assets/583d4457-41da-4ce9-816c-eb57c78b5a4e" />

It appeared to use ASK (Amplitude Shift Keying), and was recorded on Frequency 433.92M and 250k samples per second.

Changing the Signal View to *Spectrogram* we can see the recording holds two separate signal bursts, with the second one being slighty higher frequency:

<img width="1402" height="406" alt="kuva" src="https://github.com/user-attachments/assets/a469b663-d8c6-4a62-b57f-d3c6d943a5c5" />

This is also clear in *Demodulated* view:

<img width="1086" height="252" alt="kuva" src="https://github.com/user-attachments/assets/85911873-083e-4b2e-8d1e-13faa6838976" />

For some reason URH only showed raw bits for the second part of the signal:

<img width="1148" height="423" alt="kuva" src="https://github.com/user-attachments/assets/66bf2f8f-d4cd-46a7-ace6-7cc9af138e9a" />

According to Lohner (n.d.), since the file was captured in 250k samples per second, we needed to multiply the URH-displayed seconds by 4 to get the real values.

<img width="79" height="33" alt="kuva" src="https://github.com/user-attachments/assets/7cabe7eb-23f3-4321-897f-346a2a327fc0" />

URH displayed 65.54 ms for the full duration of the capture when everything was selected, which would mean that the length in real-time was **262,16 ms** (65,54 x 4).

In *Spectrogram* view I selected a frequency range and applied a bandpass filter:

<img width="1120" height="393" alt="kuva" src="https://github.com/user-attachments/assets/84054df9-26f8-428e-b791-c6c3145165b1" />

Resulting in another signal view of *g001_433.96M_250k filtered with f_low=0.03719 f_high=-0.05096 bw=0.08* on FSK Modulation:

<img width="1328" height="291" alt="kuva" src="https://github.com/user-attachments/assets/0a939587-3bcb-4351-8a41-0423ea37f76c" />

By selecting a section and right clicking *crop to selection* I could "zoom" further in for more precise inspection:

<img width="623" height="315" alt="kuva" src="https://github.com/user-attachments/assets/c89137e8-06bb-426e-8ad8-c75ffed1bdb6" />

The analysis tab also displayed the demodulated digital data of the signal in Bits, Hex or ASCII:

<img width="1427" height="637" alt="kuva" src="https://github.com/user-attachments/assets/0ce23821-b662-4de1-8a5c-3462d8e483a3" />

I also used rtl-433 to try to read and analyze the pulse from the file `rtl_433 -r g001_433.96M_250k.cf32 -A`:

<img width="758" height="367" alt="kuva" src="https://github.com/user-attachments/assets/1e9aa3de-3543-48f8-8dfd-ce9ada3d182e" />

(Reference: Lohner n.d.)

<br>

Although it would have been fun to dive in further for the analysis, I was running out of time for the assignment return, so I had to stop for now.

It was still an interesting revision of using URH and I'm sure this added practice will be useful in the future learning.

<br>

<br>

List of references:

Karvinen, T. & Iso-Anttila, L. 2026. Verkkoon tunkeutuminen ja tiedustelu - Network Attacks and Reconnaissance. Readable: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Read: 6.12.2026.

Lohner, K. n.d. Manually Decoding ASK PWM Signals from rtl_433 Signal I/Q Sample Files using Universal Radio Hacker. Readable: https://github.karllohner.com/SDR/Decoding/Example_2019-01-18/. Read: 6.12.2026.
