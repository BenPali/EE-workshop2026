# Stealing credentials from a captive WiFi portal

**Presented by Benoît Palignac** - benoit2.palignac@epitech.eu

---

### Environment

- ESP32
- Laptop A
- Victim connecting through the portal

### Steps

Flash your ESP32 with [Hackingtool](https://github.com/Kl0ibi/esp32_hackingtool). For this flash, it is recommended to follow the README file: using the esp idf toolchain (version 4.3.2) or [esptool](https://github.com/espressif/esptool).

Some ESP32 have a display module, for the rest, we can use minicom like such: `minicom -D [device] -b [serial]`  
You may need to click the `reset` button on your board after starting `minicom`.

Follow the instructions until you can enter a command.  
_Typing `help` is always a good starting point!_  
<img src="./images/hackingtool.png" alt="hackingtool prompt" width="400" />

In this guide, we will only focus on the `cportal` feature, leaving the rest for you to explore.

Run `cportal` and you should see some pre-existing portal options such as Google and Apple. Select one and see the results.  

The ESP32 board will now turn into a captive WiFi portal and log credentials of naive victims connecting to your portal.  

Now that you have the board, a tool to flash your board and the hackingtool code, why don't you try creating another portal?  
Be creative!

Here is an example of an Epitech portal  
<img src="./images/portal.png" alt="Captive portal" width="300" />

### Why does it work

Victims often encounter connection portals when connecting to public WiFi. The ESP32 creates a rogue access point. When a victim connects, they are directed towards a fake login page that can even display a fake domain. Since this page is offline, the domain can even be a legitimate one!  
When the user tries to send their credentials to login, the ESP32 logs everything submitted on the login form.

### How to protect yourself?

Here are some ways to protect yourself from such attacks:

- **Verify the network** is the official network you are trying to connect to. In case of doubt, ask a staff member.

- **Avoid entering credentials** in WiFi portals. If you have no choice but to enter some, use throwaway emails.

- **Do not connect** to public WiFi in case of doubts, prefer cellular data instead.

---

## Legal Notice

Remember that doing such attacks in public or without authorization is **illegal and unethical**.
