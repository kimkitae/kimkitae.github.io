---
layout: post
title: "Seeing the NAS folder on Ubuntu wasn’t the check I wanted"
author: KimKitae
date: 2024-10-28 12:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/mount-volumes-nfs-and-smb-from-nas-copy/
translation_url: /posts/mount-volumes-nfs-and-smb-from-nas-copy/
description: "A test file gives me a way to separate the mount point, the permissions and the next startup."
categories: [server]
tags: [ubuntu, nas]
---

My notes on mounting a NAS share on Ubuntu gave NFS and SMB their own setup instructions. Today I’d put one small exercise ahead of both.

I’d put a distinctively named test file on the NAS. Then I’d find it on Ubuntu and read the contents from there. There’s a reason to go to the trouble of making that file.

## The directory can outlive the connection

First we create a local directory where the network storage will appear. That directory can remain when the share is disconnected. Its name alone tells me very little about which storage I’m looking at. Writing there could even leave a file on the server’s local disk by mistake.

![Three checks on the same folder. Location · Can I see the test file from the NAS? / Permissions · Can the service account read it? / Persistence · Is it there after a restart?](/assets/img/posts/renewal/field-mount-volumes-nfs-and-smb-from-nas-copy.en.svg)

*A proposed check using a recognizable test file in place of real data.*

## What I can read and what the service can read

With NFS I’d start by checking which client is allowed to mount the share. With SMB I’d start with the account accessing it. The administrator who set it up might be able to read a file the service account can’t. If the service only needs to read, I’d leave write access out.

I’d mount the share temporarily, check it as the intended account and only then configure it to connect automatically. After a restart, I’d read the same test file as the same account again. It’s the second check I care about. The service needs that file on the day nobody is there to mount the share by hand.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
