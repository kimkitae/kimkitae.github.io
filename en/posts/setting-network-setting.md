---
layout: post
title: "Ubuntu could see the network interface. It had no address."
author: KimKitae
date: 2024-10-28 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/setting-network-setting/
translation_url: /posts/setting-network-setting/
description: "My old networking notes contained two ways to ask for an address. I had to read them again to see why I’d kept both."
categories: [server]
tags: [ubuntu]
---

Under the first screen in my Ubuntu networking notes I wrote that no IP address had been assigned yet. I could see the interface I wanted in the device list. I knew its name but had no address to use to reach the server.

## Why DHCP appeared twice

One section described requesting an address directly on the running machine. The other used Netplan, Ubuntu’s network configuration tool, to specify that the interface should obtain an address automatically.

Both can leave an address on the screen. Send somebody a picture of that screen and they’d have a hard time telling which job I’d done. The difference matters when the machine starts again.

![Three jobs in my notes. Connect now, Next startup, Fixed address](/assets/img/posts/renewal/field-dec-setting-network-setting-1-en.svg)

*I’d record how the interface was configured alongside the address it received.*

I also spotted a mistake in the older wireless example. I’d nested the device name one level too deep. In [Netplan’s wireless configuration](https://netplan.readthedocs.io/en/stable/netplan-yaml/), the actual interface belongs directly in the list of wireless devices, with the networks underneath it. I’d check the local device list before copying any name from an example.

## If the server is somewhere else

Today I’d open a second terminal before confirming a remote change. I’d keep the original settings, arrange console access in case the connection drops and try the change with a time limit.

![Before confirming the change. Current session · Keep a way back to the console / Trial settings · Check within the time limit / Fresh session · Connect to the intended address](/assets/img/posts/renewal/field-setting-network-setting.en.svg)

*How I’d check that I could start a fresh connection to the changed address.*

Being able to type in the window I already have tells me that connection is alive. To see whether I can come back later I need to connect from another window using the usual name or address. That’s the extra line I’d put under my first screenshot now.
