---
layout: post
title: "Ubuntu could see the network interface. It had no address."
author: KimKitae
date: 2024-10-28 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/setting-network-setting/
translation_url: /posts/setting-network-setting/
description: "The two jobs look identical until the machine restarts. Either way an address shows up on screen. The difference appears on the next boot."
categories: [server]
tags: [ubuntu]
---

Under the first screen in my Ubuntu networking notes I wrote that no IP address had been assigned yet. I could see the interface I wanted in the device list. I knew its name but had no address to use to reach the server.

## Why DHCP appeared twice

One section described requesting an address directly on the running machine. The other used Netplan, Ubuntu’s network configuration tool, to specify that the interface should obtain an address automatically.

Both routes can leave me looking at the same thing, an interface with an address. The difference matters at the next boot. This time the server has to request an address without me sitting there to do it.

![Three jobs in my notes. Connect now, Next startup, Fixed address](/assets/img/posts/renewal/field-dec-setting-network-setting-1-en.svg)

*I’d record how the interface was configured alongside the address it received.*

I also spotted a mistake in the older wireless example. I’d nested the device name one level too deep. In [Netplan’s wireless configuration](https://netplan.readthedocs.io/en/stable/netplan-yaml/), the actual interface belongs directly in the list of wireless devices, with the networks underneath it. I’d check the local device list before copying any name from an example.

## If the server is somewhere else

Today I’d open a second terminal before confirming a remote change. I’d keep the original settings, arrange console access in case the connection drops and try the change with a time limit.

![Before confirming the change. Current session · Keep a way back to the console / Trial settings · Check within the time limit / Fresh session · Connect to the intended address](/assets/img/posts/renewal/field-setting-network-setting.en.svg)

*How I’d check that I could start a fresh connection to the changed address.*

It’s reassuring when the terminal I left open still responds after a change. What I want to see is the first line of a new session opened at the changed address. I’d keep the original connection open until I saw it.
