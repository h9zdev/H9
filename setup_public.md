# H9 Global Setup Guide 🌐

To make your H9 Miner and Wallet accessible from anywhere in the world and allow others to connect to your node, follow these steps:

## 1. Port Forwarding
Your router usually blocks incoming connections for security. You must tell it to allow H9 traffic.

1.  Access your router settings (usually `192.168.1.1` or `192.168.0.1`).
2.  Find the **Port Forwarding** or **Virtual Server** section.
3.  Add a new rule:
    -   **Protocol**: TCP
    -   **External Port**: 8334 (P2P Port)
    -   **Internal Port**: 8334
    -   **Internal IP**: Your computer's local IP (e.g., `192.168.1.10`)
4.  (Optional) If you want to access the Web Dashboard remotely, forward port **5050** as well.

## 2. Static IP (Recommended)
Ensure your computer's local IP address doesn't change, or the port forwarding rule will break. You can set a "Static DHCP Lease" in your router settings.

## 3. Firewall Rules
Ensure your computer's firewall (Windows Firewall, ufw on Linux) allows traffic on port `8334`.

**Linux (ufw):**
```bash
sudo ufw allow 8334/tcp
sudo ufw allow 5050/tcp
```

## 4. Connecting to Others
To join the global network, you need at least one "Seed" or "Bootstrap" node.
- In the **Node Management** page, use the **Add Peer** button.
- Enter the public IP and port of a known H9 node (e.g., `203.0.113.5:8334`).

Once connected, your node will automatically discover more peers through those connections!

## 5. Your Public Address
Your Public IP for others to connect to is: **[DETECTED_IP_DURING_RUNTIME]**
(You can find this on the Mining dashboard under Network Status)
