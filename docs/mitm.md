# Man In The Middle attack, proof that HTTP is insecure

**Presented by Benoît Palignac** - benoit2.palignac@epitech.eu

---

## Sniffing credentials over a single machine

### Environment

- Laptop A with Wireshark
- http://testphp.vulnweb.com/login.php for insecure HTTP login

### Demonstrating HTTP Insecurity

In this example, we will show how HTTP is **NOT** secure as it does not encrypt the data **on the wire**. This means anyone on the same network can read the traffic in plaintext.

> **Note:** It is possible to rely on HTTP if you perform end-to-end encryption at the application level, ciphering the data before it leaves your device.

Identify your network interface by running `ip a`. Your interface should be `state UP` and have an IP address.

Start Wireshark on Laptop A with `wireshark` and select the correct interface. If you cannot access the correct interface, add yourself to a wireshark group with `sudo usermod -aG wireshark $USER`.

Go to the insecure HTTP login website (http://testphp.vulnweb.com/login.php) and type for user: `myusername` and password: `N0tSafe`.

We can directly observe on Wireshark the HTTP traffic and more specifically a `POST` request with endpoint `/userinfo.php`.

Looking in the bytes of this packet, we can observe two fields containing our credentials:

- `uname=myusername`
- `pass=N0tSafe`

![Credentials are visible in plaintext](./images/wireshark_creds.png)

Having found this means we successfully sniffed credentials out of an unsafe network packet!

---

## Man-in-the-Middle Attacking Scenario

> **⚠️ DISCLAIMER:** THIS DEMO IS FOR EDUCATIONAL PURPOSES ONLY. USING IT IN PUBLIC COULD AND WOULD LEAD YOU TO LEGAL ISSUES.

### Environment

- Laptop A with Wireshark (Attacker)
- Laptop B (Victim)
- Router
- [http://testphp.vulnweb.com/login.php](http://testphp.vulnweb.com/login.php) for insecure HTTP login

### Attack Overview

Having successfully sniffed the credentials out of a request on the previous example, we now want to go a step further: sniffing these credentials from another Laptop connected to the same network.

In order to do so, we would need to perform a Man-in-the-Middle attack, meaning that each request from the Router to Laptop B and from Laptop B to the Router would go through our attacker: Laptop A.

### Step 1: Enable IP Forwarding

In order to prepare to forward incoming packets from the router to the victim seamlessly, we need to enable IP forwarding. On Linux you can run:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

### Step 2: Identify Target IPs

Then, in order to identify our victim IP along with the Router IP, we can run:

```bash
sudo arp-scan --interface=[INTERFACE] --localnet
```

This command discovers all devices on the local network by sending ARP requests to all possible IPs in the subnet. The output is the list of devices that respond to the request along with each device IP, MAC and type (if applicable).

![ARP scan to identify your target](./images/arpscan.png)

### Step 3: Perform ARP Spoofing

Now in possession of both the victim and the Router local IPs, let's start the actual attack.

In order to intercept and forward all packets between the Router and the victim, we must perform an ARP spoofing attack.

**Intercept packets from router to victim:**

```bash
sudo arpspoof -i [INTERFACE] -t [ROUTER_IP] [VICTIM_IP]
```

**Intercept packets from victim to router:**

```bash
sudo arpspoof -i [INTERFACE] -t [VICTIM_IP] [ROUTER_IP]
```

These commands must be run simultaneously.

### Step 4: Capture Credentials

Now, whenever the victim tries to login on the insecure HTTP website, we will intercept the packets and, just like the example before, sniff the credentials of the victim.

![Victim credentials are visible in plaintext](./images/mitm.png)

### Why does it work

ARP (Address Resolution Protocol) maps IP addresses to MAC addresses. Devices trust ARP replies without verification. This is the vulnerability we exploit. By sending fake ARP replies, we basically tell the router "I am the victim" and tell the victim "I am the router", placing ourselves in the middle.  
The IP forwarding allows the seamless packet distribution between the router and the victim.

### How to protect yourself?

Here are some ways to protect yourself from such attacks:
- **Use HTTPS**: The end-to-end encryption makes packet sniffing possible, but unreadable.

- **HTTPS Pinning**: Applications can "pin" a specific certificate, preventing MITM attacks even if an attacker has a valid certificate. This is common in mobile apps and something to bypass when reverse engineering.

- **Never fill any sensitive information** when using an HTTP website (credentials, bank details, ...). Note that most modern browsers like Chrome warn you or block form submissions on HTTP pages.


- **Use a VPN**: it encrypts traffic from your device. However it shifts the problem as your traffic now relies on your VPN provider instead of your local network.

---

## Legal Notice

Remember that doing such attacks in public or without authorization is **illegal and unethical**.