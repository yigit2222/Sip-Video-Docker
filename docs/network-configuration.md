# Network Configuration — sip-video-lab

Single-host home LAN lab. Everything below is reproducible; incidents encountered
while building it are documented in `troubleshooting.md` (case numbers referenced).

## 1. Topology

    Internet
      └─ ISP router 192.168.1.1 (DHCP server + DNS)
           └─ Wi-Fi (SSID UGUR), LAN 192.168.1.0/24
                ├─ Windows host DESKTOP-UPL5245 .... 192.168.1.110 (DHCP)
                │    ├─ Linphone Desktop 6.2.5 ...... ext 1001
                │    ├─ MicroSIP ..................... ext 1003
                │    └─ Wireshark (analysis)
                ├─ Galaxy A53 (Android) ............. DHCP (observed .102 / .105)
                │    └─ Linphone Android 6.2.13 ..... ext 1002
                └─ Hyper-V external vSwitch "External-LAN"
                     (bound to "Wi-Fi 2", AllowManagementOS=$true)
                     └─ VM sip-lab (Debian 13) ....... 192.168.1.250 (STATIC)
                          └─ Docker: FreeSWITCH 1.11.5, network_mode: host

<!-- 📷 screenshots/net-topology.png — topology diagram (draw.io or hand-drawn scan) -->

## 2. Addressing decisions

- VM is STATIC at 192.168.1.250 (`/etc/network/interfaces`): DHCP lease drift across
  reboots broke client configs and the FreeSWITCH directory domain (case 4).
- `/etc/resolv.conf` written manually (192.168.1.1, 1.1.1.1): with a static interface no
  DHCP client maintains it (case 5).
- Clients stay on DHCP: they are always the *initiating* side; only the server address
  must be stable.
- FreeSWITCH directory domain follows the server IP (`local_ip_v4`); all clients are
  configured with domain = 192.168.1.250.

    auto eth0
    iface eth0 inet static
        address 192.168.1.250/24
        gateway 192.168.1.1
        dns-nameservers 192.168.1.1 1.1.1.1

<!-- 📷 screenshots/net-vm-ip.png — VM: `ip -4 a show eth0` and `ip route` output -->

## 3. Hyper-V external switch

    New-VMSwitch -Name "External-LAN" -NetAdapterName "Wi-Fi 2" -AllowManagementOS $true
    Connect-VMNetworkAdapter -VMName "sip-lab" -SwitchName "External-LAN"

Rules learned the hard way (cases 1, 6):
- The vSwitch is load-bearing: deleting it disconnects the VM NIC.
- The `vEthernet (External-LAN)` adapter visible on Windows is the host end of the
  bridge; cosmetic, do not remove.
- VirtualBox bridged-over-Wi-Fi does not pass DHCP under a Hyper-V-enabled host (case 1).

<!-- 📷 screenshots/net-vswitch.png — Virtual Switch Manager showing External-LAN bound to Wi-Fi 2 -->

## 4. Docker networking

- `network_mode: host` on the FreeSWITCH container: SIP (5060/udp) and the RTP range
  (16384-32768/udp) must bind real LAN interfaces; bridge+NAT breaks RTP address
  advertisement in SDP.
- Container `/etc/resolv.conf` is generated at container start from the host's; recreate
  the container after changing host DNS (case 5).

## 5. Checkpoint & hygiene policy

- Checkpoints taken only with the guest shut down (off-state): small, reliable, no
  saved-state corruption (case 3).
- Keep at most 3 checkpoints; C: free space >= 15 GB (4 GB-RAM checkpoints are heavy).
- Never use the vmconnect pause/save button; stop via `shutdown -h now`.

<!-- 📷 screenshots/net-registrations.png — `sofia status profile internal reg` showing client contacts from .110 and .102 -->

## 6. Verify / reproduce

    ip -4 a show eth0 && ip route
    ping -c3 192.168.1.1 && ping -c3 deb.debian.org
    docker compose exec freeswitch fs_cli -x "sofia status"
