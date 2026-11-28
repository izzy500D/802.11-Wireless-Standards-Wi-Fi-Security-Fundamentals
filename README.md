# 802.11-Wireless-Standards-Wi-Fi-Security-Fundamentals

# 📡 802.11 Wireless Standards & Wi-Fi Security

## 1. Who Governs Wi-Fi?
* **IEEE (Institute of Electrical and Electronics Engineers):** Writes the official technical rulebook for wireless networking under the **802.11** standard.
* **Wi-Fi Alliance:** Tests devices from different brands for interoperability (ensuring they work together smoothly) and assigns user-friendly generation names (e.g., naming *802.11ax* **Wi-Fi 6**).

---

## 2. Wi-Fi Generations (The Highway Analogy)
Upgrading wireless standards is like upgrading from a single-lane village road to a multi-lane superhighway—higher numbers mean faster speeds, better capacity, and stronger security.

| IEEE Standard | Marketing Name | Key Takeaway |
| :--- | :--- | :--- |
| **802.11b / g** | Legacy Wi-Fi | Very slow; relies on broken security (WEP). |
| **802.11n** | **Wi-Fi 4** | Introduced dual-band support (2.4 GHz & 5 GHz). |
| **802.11ac** | **Wi-Fi 5** | Faster speeds on the 5 GHz band; standard for many older routers. |
| **802.11ax** | **Wi-Fi 6 / 6E** | Handles many connected devices at once; requires **WPA3** security. |
| **802.11be** | **Wi-Fi 7** | Ultra-high speeds and ultra-low latency for modern heavy traffic. |

---

## 3. The Two Pillars of Wi-Fi Security
Because Wi-Fi travels through the air via radio waves, anyone nearby can capture the signal. Wireless security relies on **two separate jobs**:

1. **Authentication (The Handshake):** Proving you know the Wi-Fi password before the router grants access to the network.
2. **Encryption (Secret Code):** Scrambling data while it travels through the air so eavesdroppers cannot read it.

---

## 4. Security Tools & Protocols (Old vs. New)

### Authentication Tools (Checking the Password)
* **PSK (Pre-Shared Key):** Used in WPA2. Everyone shares one password; attackers can capture the handshake and run offline password-guessing attacks.
* **SAE (Simultaneous Authentication of Equals):** Used in WPA3. Proves both devices know the password without exposing clues over the air, blocking offline dictionary attacks.

### Encryption Tools (Scrambling the Data)
* **TKIP (Temporal Key Integrity Protocol):** Used in original WPA. Generated a new key per packet, but relied on weak legacy tech (RC4) and is now broken.
* **AES (Advanced Encryption Standard):** Used in WPA2 and WPA3. Military-grade encryption that scrambles data securely.

---

## 5. Wi-Fi Security Evolution (Worst to Best)

| Protocol | Authentication | Encryption | Security Status |
| :--- | :--- | :--- | :--- |
| **WEP** | Static Key | RC4 | ❌ **Broken** (Cracked in seconds; never use) |
| **WPA** | PSK | TKIP | ❌ **Outdated** (Vulnerable to attacks) |
| **WPA2** | PSK | AES | ✅ **Safe** (Requires a long, complex password) |
| **WPA3** | SAE | AES | ⭐ **Best** (Protects against offline guessing & public Wi-Fi snooping) |
