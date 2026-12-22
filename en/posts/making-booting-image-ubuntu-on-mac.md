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

I needed to install Ubuntu on an LG Gram. The computer I had for making the boot drive was a Mac. My 2024 notes include a picture of the USB drive being erased in Disk Utility. A little further down I’d recorded an error about the device being busy.

## How can an empty drive be busy?

I downloaded the [Ubuntu installation image](https://ubuntu.com/download), prepared the USB drive in Disk Utility and converted the image to the form I used for writing it on the Mac.

A drive can be empty while the Mac still has its volume mounted. That’s why the note about a busy device sits next to the step for unmounting it.

![One drive, three actions. Erase, Unmount, Eject](/assets/img/posts/renewal/field-dec-making-booting-image-ubuntu-on-mac-1-en.svg)

*Three actions from my notes. The last two belong on opposite sides of the write.*

I unmounted the volume before writing the image and ejected the drive afterwards. I allowed tens of minutes for the write in my old notes. I wouldn’t use that number to predict how long another drive will take.

## The part of my notes I wouldn’t copy

My old example included a disk number. I have no idea which disk that number would identify on another Mac. Writing the image erases existing contents on the target. I’d compare the disk list before and after plugging in the drive and check its capacity. If I couldn’t identify the target confidently, I’d stop there.

![Where the work changes hands. Preparation · Check the image on the Mac / Before writing · Compare disks before and after / Final check · Look for setup on the LG Gram](/assets/img/posts/renewal/field-making-booting-image-ubuntu-on-mac.en.svg)

*The write takes place on the Mac. The boot check belongs on the LG Gram.*

If I documented the job again, I’d add one last photo. A picture of the Gram reading that USB drive and opening the installer would tell me more next time than a picture of the Mac finishing the write.
