---
layout: post
title: Three Years of Network Dropouts on My Proxmox Host
categories: [homelab, linux, networking]
---

My main Proxmox host had been losing its network connection several times a day for more than three years, and I never noticed.
The onboard Intel network card hung, the kernel reset it, and a few seconds later everything worked again.
One evening the card got stuck in a reset loop and took the whole host off the network, and that finally made the problem visible.
This post is the short version of how I found it, what causes it, and the one-line fix.

## How It Showed Up

It started as a DNS question.
My phone sometimes did not resolve the names of my local services, while other devices seemed fine.
I spent a while looking at split DNS, DHCP options and the phone's private DNS setting.
Then Chrome on the phone showed `ERR_ADDRESS_UNREACHABLE` instead of a DNS error.
The name was resolved correctly, but the address behind it could not be reached.

A quick check from other devices settled it: Every service on the Proxmox host was unreachable, including the host itself.
There was no console attached, so the only way back was the power button.

## Reading the Logs

After the reboot, the kernel log of the previous boot told the story.
It was full of messages from the `e1000e` driver of the onboard Intel NIC:

```
e1000e 0000:00:19.0 enp0s25: Detected Hardware Unit Hang:
e1000e 0000:00:19.0 enp0s25: Reset adapter unexpectedly
```

That evening alone had 198 resets in about 70 minutes, one after the other.
Counting the resets per day over the whole uptime was the real surprise:

```sh
journalctl -b -1 -k -g "Reset adapter" --no-pager -o short-iso | cut -c1-10 | uniq -c
```

Every single day had between 4 and 28 resets, each a few seconds without network.
Searching all boots in the journal showed the first hang in March 2023, on kernel 5.15.
It was present on every kernel since, through 6.2 and 6.8.
So the loop was not a new problem, only the first time it did not recover by itself.

## The Cause

The hang is a long-known bug in the Intel 82579, I217 and I218 chips that sit on many mainboards as the onboard NIC.
It is triggered by TCP segmentation offload (TSO).
With TSO, the kernel hands the card one large block of data, up to 64 KB, and the card cuts it into normal packets in hardware.
Under certain conditions this hardware path stops processing the transmit queue.
The log shows this as a hardware read pointer (`TDH`) that no longer moves while the software write pointer (`TDT`) keeps growing.
After about ten seconds without any transmitted packet, the kernel's watchdog resets the card.

The bug was never fixed in the hardware or the driver.
The standard workaround is to not use that hardware path.

## The Fix

Turning off the offloads makes the kernel send ready-made packets of normal size, which the card simply transmits:

```sh
ethtool -K enp0s25 tso off gso off gro off
```

TSO is the one that matters.
GSO and GRO are turned off as a precaution, as most reports of this bug suggest.
The cost is a little more CPU load under heavy traffic, which is negligible at gigabit speed.

The setting is lost on reboot, so it goes into `/etc/network/interfaces`, below the `iface` line of the physical NIC:

```
iface enp0s25 inet manual
    post-up /sbin/ethtool -K enp0s25 tso off gso off gro off
```

Since the change, the card has not reset once in more than three weeks, compared to up to 28 times a day before.
The alert described below has stayed quiet ever since its first test.

If the hangs continue, the next known trigger is PCIe power saving, which can be turned off with the kernel parameter `pcie_aspm=off`.
The last resort is a separate network card.

## Getting Told Next Time

Three years of unnoticed dropouts are a good argument for an alarm.
A small script counts the resets of the last ten minutes and sends the number to a [Home Assistant](https://www.home-assistant.io/) webhook:

```sh
#!/bin/sh
N=$(journalctl -k -g "Reset adapter" --since "-10min" -q --no-pager | wc -l)
[ "$N" -gt 0 ] && curl -s -X POST -H 'Content-Type: application/json' \
  -d "{\"count\": $N}" http://HOME_ASSISTANT:8123/api/webhook/nic-alert
exit 0
```

A systemd timer runs it every ten minutes, and a Home Assistant automation with a webhook trigger pushes the message to my phone.
Home Assistant runs as a VM on the same host, so the webhook reaches it over the internal bridge even while the physical NIC hangs.
The push to the phone then arrives as soon as the network is back.

## What I Learned

- **Short outages hide well**: A few seconds a few times a day look like flaky Wi-Fi, a slow app or a DNS problem, never like a server problem.
- **The kernel log knows**: A single `journalctl` query would have shown the problem at any time in the last three years.
- **The symptom is rarely where the cause is**: The search started at the phone and DNS and ended at a network chip in the server.

The analysis of the kernel log and the fix were worked out together with Claude in a chat, from the log excerpts I pasted.

## References

- [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment/overview): the virtualisation host
- [e1000e driver documentation](https://docs.kernel.org/networking/device_drivers/ethernet/intel/e1000e.html): the Linux driver for these chips
- [Home Assistant webhook trigger](https://www.home-assistant.io/docs/automation/trigger/#webhook-trigger): receiving the alert
