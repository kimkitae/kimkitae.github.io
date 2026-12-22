---
layout: post
title: "Why a freshly erased USB drive can still be busy on a Mac"
author: KimKitae
date: 2024-10-25 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/making-booting-image-ubuntu-on-mac/
translation_url: /posts/making-booting-image-ubuntu-on-mac/
description: "I revisited the steps I used to prepare Ubuntu installation media on a Mac for an LG Gram."
categories: [server]
tags: [ubuntu]
---

I needed to install Ubuntu on an LG Gram, and the machine I used to prepare the boot USB was a Mac. In my 2024 notes, a screenshot of the drive being erased in Disk Utility comes first. A little further down, I had written down an error saying the USB was busy. An empty drive, and still the Mac said it was in use.

## How can an empty drive be busy?

I downloaded the [Ubuntu installation image](https://ubuntu.com/download), prepared the USB drive in Disk Utility and converted the image to the form I used for writing it on the Mac.

Erasing the drive does not mean the Mac has let go of its volume. The drive can be empty while the Mac still keeps that volume mounted, which is why the busy error sits next to the step for unmounting it.

![One drive, three actions. Erase, Unmount, Eject](/assets/img/posts/renewal/field-dec-making-booting-image-ubuntu-on-mac-1-en.svg)

*Three actions from my notes. The last two belong on opposite sides of the write.*

I unmounted the volume before writing the image and ejected the drive only after the write finished. My notes say the write took tens of minutes. I would not use that number to guess how long a different USB drive will take.

## The part of my notes I wouldn’t copy

My old example recorded the disk number I used. That number could point to a different disk on another Mac. Writing the image wipes whatever is already on the target, so today I would compare the disk list and capacity before and after plugging in the USB drive. If I could not identify the target with confidence, I would stop there.

![Where the work changes hands. Preparation · Check the image on the Mac / Before writing · Compare disks before and after / Final check · Look for setup on the LG Gram](/assets/img/posts/renewal/field-making-booting-image-ubuntu-on-mac.en.svg)

*The write takes place on the Mac. The boot check belongs on the LG Gram.*

If I wrote this job up again, I would finish with a photo of the LG Gram reading the USB drive and opening the installer. A photo of the Mac finishing the write would tell me less the next time I do this.
