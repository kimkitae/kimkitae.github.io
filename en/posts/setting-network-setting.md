---
layout: post
title: "Ubuntu could see the network interface. It had no address."
author: KimKitae
date: 2024-10-28 12:00:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/setting-network-setting/
translation_url: /posts/setting-network-setting/
description: "Both jobs can look the same when the address first appears on screen. The next boot shows which setting stayed."
categories: [server]
tags: [ubuntu]
---

Under the first screen in my Ubuntu networking notes, I wrote that no IP address had been assigned yet. The interface I wanted was there in the device list. I knew its name, but I had no address for reaching the server.

## Why DHCP appeared twice

One part of those notes requested an address directly on the running machine. Another used Netplan, Ubuntu’s network configuration tool, to tell the interface to obtain an address automatically. I wrote up the fixed-address setup separately.

Right after either DHCP step, I’d be looking at the same thing, an interface with an address. The difference shows at the next boot. That time the server has to get an address without me sitting there to ask for it.

![Three jobs in my notes. Connect now, Next startup, Fixed address](/assets/img/posts/renewal/field-dec-setting-network-setting-1-en.svg)

*I’d record how the interface was configured alongside the address it received.*

I also found a mistake in the older wireless example. I had nested the device name one level too deep. In [Netplan’s wireless configuration](https://netplan.readthedocs.io/en/stable/netplan-yaml/), the actual interface name goes directly under the wireless devices, with the networks underneath it. I’d check my own device list before copying a name from any example.

## If the server is somewhere else

Today I’d open a second terminal before confirming a remote change. I’d keep the original settings, arrange console access in case the connection drops and try the change with a time limit.

![Before confirming the change. Current session · Keep a way back to the console / Trial settings · Check within the time limit / Fresh session · Connect to the intended address](/assets/img/posts/renewal/field-setting-network-setting.en.svg)

*How I’d check that I could start a fresh connection to the changed address.*

I’d leave the original session open and connect to the new address from another terminal. That tells me I can get back in now. I’d save the other check for the next planned reboot. Does the server get an address on its own, and can I start a fresh session at that address?
