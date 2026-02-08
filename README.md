🛡️ Raspberry Pi 5 VPN Hotspot (The "ChudDestroyer" Method)
A modern, streamlined guide for creating a VPN-protected Wi-Fi Access Point on Raspberry Pi OS (Bookworm) using a high-gain USB antenna (BrosTrend) and Mullvad VPN.

🚀 The Problem with Legacy Guides
Most tutorials for Pi hotspots use hostapd, dnsmasq, and manual /etc/network/interfaces edits. In Pi OS Bookworm, these conflict with NetworkManager, leading to "IP configuration could not be reserved" errors and system instability.

✅ The Solution
Use the native NetworkManager (nmcli) to handle the hotspot logic and Mullvad’s built-in CLI to manage the routing and security.

🛠️ Step-by-Step Setup
1. Clear Legacy Conflicts
Stop any old manual routing services that might be "grabbing" the antenna:

Bash
sudo systemctl stop hostapd dnsmasq dhcpcd
sudo systemctl disable hostapd dnsmasq dhcpcd
sudo systemctl mask hostapd dnsmasq
2. Create the Hotspot via NetworkManager
Use the high-gain antenna (typically wlan1) to broadcast the signal:

Bash
# 1. Create the base hotspot profile
sudo nmcli device wifi hotspot ssid "ChudDestroyer" password "YourPasswordHere" ifname wlan1

# 2. Force the "Shared" IPv4 method (this avoids the IP reservation timeout)
sudo nmcli connection modify Hotspot ipv4.method shared ipv4.addresses 10.42.0.1/24

# 3. Bring the connection live
sudo nmcli connection up Hotspot
3. Secure with Mullvad VPN
Link the hotspot traffic to the Mullvad tunnel:

Bash
# Allow local devices to talk to the Pi
mullvad lan set allow

# Enable Ad-blocking/Tracker-blocking DNS
mullvad dns set custom 100.64.0.7

# Enable system-wide IP forwarding
sudo sysctl -w net.ipv4.ip_forward=1
📋 Key Features
VPN Kill-Switch: If Mullvad drops, the hotspot loses internet, preventing leaks.

Modern Stack: No manual config files; everything is handled via nmcli and mullvad-cli.

Ad-Blocking: All connected devices benefit from Mullvad’s DNS-level ad and malware filtering.

Verification
Connect a device to the SSID and visit mullvad.net/check. It should return:

Status: Protected

DNS: Mullvad
