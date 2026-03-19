<p align="center">  
	<img src="https://cdn.prod.website-files.com/622b70d8906c7ab0c03f77f8/6961230c3a675c3f648e2310_unifioswindows.webp" alt="UniFi Logo" />
</p>

# UniFi OS Server – Prerequisites and Installation

A step-by-step guide to installing UniFi OS Server on Windows 11 using a WSL2 backend, including prerequisites and basic setup for device discovery.

---

## Context

I had a Layer 2 UniFi switch sitting around and realized it was the perfect opportunity to spin up a small lab. Instead of letting it collect dust, I decided to use it to simulate a real-world environment while studying for the CCNA. Hands-on practice always beats theory alone—and this setup turned out to be a great learning experience.

![USW-Flex-Mini](images/USW-Flex-Mini.jpg)

---

## Hardware Used

* [USW Flex Mini](https://store.ui.com/us/en/products/usw-flex-mini)

---

## Operating System

* Windows 11 (24H2) (x64)

---

## Prerequisites

Run the following PowerShell command to verify your system architecture. UniFi OS Server requires either x64 or ARM64:

```bash
# Check system type (must be x64 or ARM64)
systeminfo | find "System Type"
```

![Windows-Architecture-Check](images/Windows-Architecture-Check.png)

---

## Optional Step

To save time, you can manually enable WSL2 before running the installer. If you skip this step, the UniFi installer will automatically enable it for you.

### Enable WSL2 via PowerShell:

```powershell
# Run PowerShell as Administrator
wsl --install

# After reboot, verify WSL2 is the default version
wsl --set-default-version 2
wsl --status
```

![WSL2-CMD](images/WSLV2-CMD.png)

### Or enable it via Windows Features:

![Windows-Features-Enabled](images/Windows-Features-Enabled.png)

---

## Installation Steps

### Step 1: Download UniFi OS Server

Download UniFi OS Server (v5.0.6 or latest) for Windows (x64):

* **Download Link:** [https://ui.com/download](https://ui.com/download)

![UniFi-Downloads](images/Unifi-Downloads.png)

---

### Step 2: Launch the Installer

* Run the installer and follow the on-screen instructions.
* During installation, you’ll notice a blue PowerShell window appear—this is expected.
* The installer automatically enables Windows Subsystem for Linux (WSL), which is required for UniFi OS Server to function.

![UniFi OS Server Setup](images/UniFi-OS-Server-Setup.png)

---

### Step 3: Reboot

When prompted, reboot your machine to finalize the installation.

After rebooting, the system will complete setup automatically. This process typically takes about 2 minutes.

![WSL-vEthernet](images/WSL-vEthernet.png)

> You may notice a network adapter named `vEthernet (WSL (Hyper-V firewall))` in your network settings. This confirms that WSL2 is running correctly.

---

### Step 4: Installation Complete

Once everything is ready, a web page will open automatically for final configuration.

From here, you can:

* Restore from a backup
* Set up a new controller
* Adopt new devices

UniFi OS can also run in offline mode without a Ubiquiti SSO account. However, this disables features like Site Manager, Site Magic, Teleport, and other cloud-based services.

---

## Conclusion

Setting up UniFi OS Server on Windows is a simple and effective way to build a home lab or test environment. It lowers the barrier to entry while still providing a realistic platform to practice networking concepts.

For me, this wasn’t just about getting a switch online—it was about creating a space to experiment, break things, and truly understand how networks come together.