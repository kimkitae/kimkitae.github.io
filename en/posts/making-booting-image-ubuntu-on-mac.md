---
layout: post
title: "Why a freshly erased USB drive can still be busy on a Mac"
author: KimKitae
date: 2024-10-25 12:00:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/making-booting-image-ubuntu-on-mac/
translation_url: /posts/making-booting-image-ubuntu-on-mac/
description: "How can a freshly erased USB drive still be busy? My 2024 notes on making an Ubuntu installer show where the two steps differ."
categories: [server]
tags: [ubuntu]
---

The same USB drive turns up twice in my 2024 notes about installing Ubuntu on an LG Gram. In the first screenshot, Disk Utility on my Mac has finished erasing it. A few lines down, I’ve written that the drive was still in use.

## How can an empty drive be busy?

I downloaded the [Ubuntu installation image](https://ubuntu.com/download). In Disk Utility, I picked the external USB drive and formatted it. I also converted the image into a form I could write from the Mac.

Erasing clears what is on the drive. Unmounting makes the Mac let go of the volume. A freshly erased drive can still have a mounted volume, so as far as the Mac is concerned it is in use. That is why I needed to unmount it before writing the image.

![One drive, three actions. Erase, Unmount, Eject](/assets/img/posts/renewal/field-dec-making-booting-image-ubuntu-on-mac-1-en.svg)

*Three actions from my notes. The last two belong on opposite sides of the write.*

I unmounted the volume before writing and ejected the drive only after the write finished. According to my notes, the write alone took tens of minutes. I wouldn't use that to guess how long another USB drive will take.

## The part of my notes I wouldn’t copy

My old write-up kept the exact disk number I had used. On another Mac, that number could belong to a completely different disk. Writing the image wipes whatever is on the target. If I did this today, I would compare the disk list and capacities before and after plugging in the USB drive. If I couldn't tell which device was the right one, I would stop there.

![Where the work changes hands. Preparation · Check the image on the Mac / Before writing · Compare disks before and after / Final check · Look for setup on the LG Gram](/assets/img/posts/renewal/field-making-booting-image-ubuntu-on-mac.en.svg)

*The write takes place on the Mac. The boot check belongs on the LG Gram.*

If I wrote this job up again, I wouldn't end at the Mac's completion screen. I would add a photo of the LG Gram showing the installer from this USB drive. Looking back later, I could tell that the drive had really been ready.
