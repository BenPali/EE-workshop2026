# Cracking a weak WiFi password on WPA/WPA2

**Presented by Benoît Palignac** - benoit2.palignac@epitech.eu

---

### Environment

- Flipper Zero with WiFi dev board
- Laptop A
- Victim Router using 2.4GHz and WPA/WPA2
- Victim devices, connected to the router

### Steps

If you are using a Flipper, install the Marauder app. Otherwise, move to the flashing part directly.

Flash your WiFi dev board (or any ESP32 board) with [ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder). The easiest way to flash was through [FZEE Flasher](https://fzeeflasher.com/), otherwise you can do it from CLI with [esptool](https://github.com/espressif/esptool).

Scan and list networks around you, identify and select your target.  
![Access point scanned list](./images/scanlist.png)

Launch a deauth attack on the router while sniffing PMKID frames.  
![Sniff PMKID active to force deauth](./images/sniff.png)

After waiting for the victim's devices to reconnect, we should have collected the 4-way handshake EAPOL packets.  
Save the collected result as a `.pcap` file, then load it into wireshark to make sure the packets are indeed collected.  
![pcap handshake capture](./images/handshake.png)

Turn the captured `.pcap` into a format we can feed hashcat with `hcxpcapngtool -o output.hc22000 capture.pcap`.

Run hashcat on the output with a wordlist in order to (hopefully) find the password: `hashcat -m 22000 output.hc22000 wordlist.txt`. [rockyou](https://github.com/kkrypt0nn/wordlists/blob/main/wordlists/famous/rockyou.zip) is great as it contains around 14M common passwords.  
If there's a match, you should see a result like:
```
✦ ❯ hashcat -m 22000 output.hc22000 /usr/share/wordlists/seclists/Passwords/Leaked-Databases/rockyou.txt
hashcat (v7.1.2) starting

Dictionary cache hit:
* Filename..: /usr/share/wordlists/seclists/Passwords/Leaked-Databases/rockyou.txt
* Passwords.: 14344384

b24be9c5c1a7e8393ca984bd014ac652:74da88056f16:1a419049f57e:wifi-to-crack:password1

Session..........: hashcat
Status...........: Cracked
```

> **Note:** If the wordlist bruteforce is unsuccessful, you may try running it again with some rule modifiers. If it's still unsuccessful, bruteforcing won't be your best bet to get in, social engineering or other attacks could be more successful

### Why does it work

When a device connects to a WPA/WPA2 network, it performs a 4-way handshake with the router in order to prove the device knows the password. This attack exploits this part of the protocol by forcing a disconnect (with the deauth attack), we can then capture the reconnection handshakes. With the use of some extra tools (hcxpcapngtool, hashcat), it's possible to recover the password.

### How to protect yourself?

Here are some ways to protect yourself from such attacks:

- **Use a strong, unique password**: Avoid common passwords. A random 12+ character password would take from 1000 years (only lowercase letters) to 6.8 billion years (full ASCII)

- **Use 5GHz**: Many attack tools (including most ESP32 boards) only support 2.4GHz. 5GHz tools exist but are at least 4 times as expensive.

- **Use WPA3**: WPA3 uses Simultaneous Authentication of Equals (SAE), where handshake is unique, making the attack detailed here obsolete.

- **Monitor for deauth attacks**: Advanced solution, but tools like `airodump-ng` can detect unusual deauthentication frames on a network.


---

## Legal Notice

Remember that doing such attacks in public or without authorization is **illegal and unethical**.