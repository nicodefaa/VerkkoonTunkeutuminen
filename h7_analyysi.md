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

Fix if graph not showing: `pipx runpip urh install "PyQt6<6.12"`

To run: `urh`


<br>

## a) "Analysoi signaali"

Task: Find or create an example signal and analyze it using your chosen tool. Cannot be the same combination of signal + tool used in previous exercise. (Karvinen & Iso-Anttila 2026)

<br>

## b) Voluntary bonus

<br>

List of references:

Karvinen, T. & Iso-Anttila, L. 2026. Verkkoon tunkeutuminen ja tiedustelu - Network Attacks and Reconnaissance. Readable: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Read: 6.12.2026.
