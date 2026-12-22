# Ubuntu Network Troubleshooting with Wireshark

**A practical cybersecurity and network troubleshooting project**  
December 2026 | VMware Workstation | Ubuntu | Kali Linux | Wireshark | iptables

## Project overview

While installing Wireshark on an Ubuntu virtual machine, I discovered that Ubuntu had an IP address but could not access the internet. Rather than reinstalling the operating system, I investigated the issue by testing network connectivity, comparing two virtual machines, capturing network traffic in Wireshark, and examining Linux firewall rules.

The root cause was an overly restrictive inbound firewall rule. I corrected the rule ordering by permitting established and related connections and loopback traffic while retaining the firewall's blocking rule.

**Result: Ubuntu regained internet access, with 0% packet loss, and Wireshark was successfully installed and used to verify the repair.**

## Lab environment

All troubleshooting and packet analysis were performed on my own virtual machines.

| Component | Configuration |
|---|---|
| Host operating system | Windows 11 |
| Virtualization software | VMware Workstation |
| Virtual network | VMnet8 (NAT) |
| Subnet | `192.168.119.0/24` |
| NAT gateway | `192.168.119.2` |
| Affected Ubuntu VM | `192.168.119.131` — `ens33` |
| Working Kali VM | `192.168.119.135` — `eth0` |
| Diagnostic tools | Wireshark, ping, ip, iptables, nftables |

## 1. Identifying the connectivity problem

The first symptom appeared when I tried to update Ubuntu's package list:

```bash
sudo apt update
```

Ubuntu reported temporary failures resolving its package repository domains. A direct ping to a public IP address also failed, indicating that DNS was not necessarily the only issue.

![Ubuntu apt update failure showing repository resolution errors](evidence/01-apt-update-failure.webp)

## 2. Comparing Ubuntu with a working virtual machine

I used Kali Linux as a working reference on the same NAT network. On both machines, I checked their network interfaces and routing tables.

```bash
ip -br a
ip route
```

Both virtual machines had valid addresses in the same subnet and the same default gateway. Kali had working internet access, so the comparison made a general VMware NAT failure much less likely.

**Kali Linux — working network configuration**

![Kali network interface and default route](evidence/02-kali-network-config.webp)

**Ubuntu — affected network configuration**

![Ubuntu network interface and default route](evidence/03-ubuntu-network-config.webp)

I then tested Ubuntu's connection to Kali and a public IP address.

```bash
ping -c 4 192.168.119.135
ping -c 4 1.1.1.1
```

Both tests failed with 100% packet loss. The UFW command was also unavailable, which meant I needed to inspect the underlying firewall rules directly.

![Ubuntu unsuccessful ping tests](evidence/04-ubuntu-ping-failure.webp)

## 3. Investigating with Wireshark

To determine whether Ubuntu's packets were reaching their destination, I started a packet capture on Kali's `eth0` interface and sent four ICMP echo requests from Ubuntu.

The display filter isolated the relevant traffic:

```text
icmp && ip.addr == 192.168.119.131
```

![Wireshark capture in Kali showing four requests from Ubuntu and four replies to Ubuntu](evidence/05-kali-icmp-packet-capture.webp)

Wireshark showed four echo requests from Ubuntu and four corresponding echo replies sent by Kali. However, Ubuntu's ping command still reported 100% packet loss.

This was a key finding: Ubuntu's outbound traffic was reaching Kali, and Kali was responding. The next step was to investigate why the replies were not being processed successfully by Ubuntu.

## 4. Finding the root cause

I examined Ubuntu's existing Linux firewall configuration:

```bash
sudo iptables -S
sudo nft list ruleset
```

The INPUT chain contained a catch-all drop rule after rules allowing inbound TCP traffic on ports 22 and 80. The ruleset did not contain the necessary acceptance rule for established and related traffic before that drop.

At the time of inspection, the drop rule's counter recorded **1,254 packets**. This counter represented all packets matched by that rule, not only the ping traffic.

![Ubuntu nftables ruleset with the INPUT chain drop rule and packet counter](evidence/06-firewall-drop-counters.webp)

This explained the failed ping tests and internet access: outbound requests could be sent, but returning traffic was blocked by the inbound firewall policy.

## 5. Correcting the firewall configuration

Before making changes, I backed up the current IPv4 firewall rules:

```bash
sudo iptables-save > ~/iptables-before-fix.rules
```

I then inserted two targeted rules at the beginning of the INPUT chain.

```bash
sudo iptables -I INPUT 1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -I INPUT 1 -i lo -j ACCEPT
```

- The connection-tracking rule allows inbound packets belonging to established connections or traffic related to them.
- The loopback rule permits local system communication on the `lo` interface.
- The existing catch-all drop rule remains in place. The solution does not flush the firewall or allow every new inbound connection.

These commands were used to correct this specific lab's ruleset. Firewall changes in other environments should be made only after reviewing the existing policy and obtaining authorization.

## 6. Verifying the repair

After applying the two rules, I tested the internet connection again.

```bash
ping -c 4 google.com
```

Ubuntu successfully resolved the hostname and received all four replies, with 0% packet loss.

![Firewall repair commands and successful ping test showing zero percent packet loss](evidence/07-fix-ping-success.webp)

To identify the mechanism for preserving the repaired configuration, I checked service status:

```bash
systemctl is-enabled netfilter-persistent
systemctl is-enabled nftables
```

The output confirmed that `netfilter-persistent` was enabled and `nftables` was disabled as a standalone service. The appropriate command for retaining the corrected rules on this VM is:

```bash
sudo netfilter-persistent save
```

![Firewall persistence service status](evidence/08-persistence-service.webp)

A separate log of the save operation or reboot is not included in the collected screenshots; the service-status evidence identifies the persistence mechanism.

## 7. Installing and testing Wireshark on Ubuntu

With network connectivity restored, I updated Ubuntu and installed Wireshark.

```bash
sudo apt update
sudo apt install wireshark -y
sudo usermod -aG wireshark "$USER"
```

I opened Wireshark on the Ubuntu VM and captured traffic on `ens33` while sending another ping. Using the `icmp` display filter, I confirmed that the four requests and four corresponding replies were now visible in Ubuntu's capture.

![Final Wireshark capture on Ubuntu showing successful ICMP request and reply pairs](evidence/09-ubuntu-wireshark-success.webp)

## Results

| Test | Before repair | After repair |
|---|---|---|
| IPv4 addressing and default gateway | Valid | Valid |
| Ubuntu internet ping | 100% packet loss | 0% packet loss |
| DNS resolution | Failed | Successful |
| ICMP packet analysis | Kali saw replies, but Ubuntu reported no replies | Ubuntu captured four request/reply pairs |
| Wireshark on Ubuntu | Installation blocked by connectivity errors | Installed and tested |

## What I learned

- A valid IP address and gateway do not guarantee a working internet connection.
- Comparing a working VM with an affected VM helps isolate the problem.
- Packet captures provide evidence that is more reliable than guessing.
- Firewall rule order matters, including rules for established connections and loopback traffic.
- Targeted firewall corrections are preferable to disabling security controls or reinstalling an operating system.
- Testing and documentation are essential parts of network troubleshooting.

This project demonstrates hands-on experience in Linux networking, traffic analysis, firewall troubleshooting, root-cause analysis, and technical documentation.

## Evidence

The `evidence/` directory contains nine original screenshots from the troubleshooting session. They are screenshots of the actual lab, not recreated examples. No raw packet capture, credentials, or firewall backup file is included.
