---
layout: post
title: "Why I’d open the same file twice after mounting a NAS on Ubuntu"
author: KimKitae
date: 2024-10-28 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/mount-volumes-nfs-and-smb-from-nas-copy/
translation_url: /posts/mount-volumes-nfs-and-smb-from-nas-copy/
description: "My notes for a Synology DS920+ cover both an initial mount and a connection that has to work again after startup."
categories: [server]
tags: [ubuntu, nas]
---

In 2024 I wrote up two ways to use a shared folder from a Synology DS920+ on an Ubuntu server. Both the NFS and SMB sections had the same pair of steps in the middle. Try a temporary mount first. Only then set up the connection for startup.

## Same folder, different starting points

For NFS I enabled the service on the NAS and opened the permissions for the folder. That was where I specified which computer could connect. With SMB I also needed to consider the user account that would access the share.

![Before mounting the share. NFS, SMB, Ubuntu](/assets/img/posts/renewal/field-dec-mount-volumes-nfs-and-smb-from-nas-copy-1-en.svg)

*A reconstruction of the choices in the DS920+ setup. I left out real addresses and accounts.*

On Ubuntu I installed the tools for the chosen method and created a directory where the share would appear. I tried connecting it directly first. If I couldn’t read a file at that point, setting it to reconnect at startup would only give me another encounter with the same problem.

## The name can outlast the mount

I created the directory before mounting the share. It can still exist after the share is unmounted. A file I thought I was writing to the NAS could end up only on the Ubuntu server.

I’d add one more check to those instructions today. Put a distinctively named test file on the NAS. Open it from Ubuntu under the account that will actually use it. After verifying the name and contents, I’d close the file and unmount the temporary share. I’d check that it had disappeared from the list of mounted storage before configuring the automatic mount.

![Reading the same file twice · Temporary mount / After restarting](/assets/img/posts/renewal/field-dec-nas-reads-en.svg)

*A hypothetical check using a test file and the account that would read it.*

After a restart I’d open the same file under the same account. The first time, I’d just connected the share myself. The second read is the one that tells me what the service can do on a morning when I’m not there.
