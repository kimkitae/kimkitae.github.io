---
layout: post
title: "I made the Ubuntu USB on a Mac. The last check belonged on the LG Gram."
author: KimKitae
date: 2024-10-25 12:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/making-booting-image-ubuntu-on-mac/
translation_url: /posts/making-booting-image-ubuntu-on-mac/
description: "The computer writing an installer and the one booting it can tell me different things."
categories: [server]
tags: [ubuntu]
---

When I installed Ubuntu on an LG Gram, I made the bootable USB on my Mac. Almost everything in my old notes happens on the Mac. The computer that actually needs the drive barely appears until the end.

## Where I would pause

Once I have the [Ubuntu installation image](https://ubuntu.com/download), the most consequential choice is where to write it. Writing the image erases the contents of the target disk. A mistake here matters long before the first boot.

I’d compare the disk list before and after plugging in the USB drive. Did a new device appear? Is it external? Does its capacity fit the drive in my hand? Any doubt would stop me. A disk number copied from an old example tells me too little.

![Where the work changes hands. Preparation · Check the image on the Mac / Before writing · Compare disks before and after / Final check · Look for setup on the LG Gram](/assets/img/posts/renewal/field-making-booting-image-ubuntu-on-mac.en.svg)

*The machine that writes the image hands the work to the one that must read it.*

## The check I can’t finish on the Mac

Once the write finishes and I’ve safely ejected the drive, I’m done with the Mac. On the Gram I’d check whether the drive appears in the boot menu and whether selecting it brings up Ubuntu setup.

A missing device and a stall after selection give me different places to look. Next time I’d write down which machine reached which screen instead of leaving myself a note that says “USB ready.”

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
