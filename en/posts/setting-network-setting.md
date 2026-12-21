---
layout: post
title: "Why I open a second terminal before changing a server address"
author: KimKitae
date: 2024-10-28 12:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/setting-network-setting/
translation_url: /posts/setting-network-setting/
description: "Revisiting my Ubuntu networking notes made me work backward from the connection I’ll need after the change."
categories: [server]
tags: [ubuntu]
---

There’s an odd dependency in changing a server address remotely. The very connection I use to make the change depends on the settings I’m editing. If it breaks, I may lose the place from which I meant to undo the change.

I used to describe wired and wireless setup, then automatic and fixed addresses. Now I’d decide what I want to see in a second terminal before entering an address.

## A route back

I’d first check the actual network interface name on the server. A name from an example might refer to nothing on my machine. I’d save the old settings and confirm that I can reach a console if I lose remote access.

Then I’d use [Netplan](https://netplan.readthedocs.io/en/stable/netplan-yaml/) to try the change for a limited time. The trial is designed to revert an unconfirmed change. I’d still want a separate route back to the machine.

![Before confirming the change. Current session · Keep a way back to the console / Trial settings · Check within the time limit / Fresh session · Connect to the intended address](/assets/img/posts/renewal/field-setting-network-setting.en.svg)

*I’d check that a new connection can start before closing the existing one.*

## What an open terminal can’t tell me

Text can still appear in an old session without telling me whether the next person can reach the new address. I’d open a fresh connection using the address we intend to use and make sure I’ve reached the right server. If we usually connect by name, I’d try that name too.

My finish line is simple. I can close the window in front of me and still get back to the same machine to carry on working.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
