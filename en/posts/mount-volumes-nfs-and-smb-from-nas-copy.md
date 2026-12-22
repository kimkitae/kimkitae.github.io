---
layout: post
title: "Why I’d open the same file twice after mounting a NAS on Ubuntu"
author: KimKitae
date: 2024-10-28 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/mount-volumes-nfs-and-smb-from-nas-copy/
translation_url: /posts/mount-volumes-nfs-and-smb-from-nas-copy/
description: "An empty folder on Ubuntu could mean the share is empty. Or I might be looking at an empty local directory. How do I tell which one I opened?"
categories: [server]
tags: [ubuntu, nas]
---

A folder can keep the same name in the same place before I mount a share and after it is unmounted. That makes it surprisingly easy to mistake an empty local directory for a folder on the NAS. It’s true of both ways I documented for connecting my DS920+ in 2024, NFS and SMB.

## Same folder, different starting points

For NFS I enabled the service on the NAS and opened the folder permissions, where I specified which computer could connect. With SMB I also had to check which user account would access the share, alongside the share service.

![Before mounting the share. NFS, SMB, Ubuntu](/assets/img/posts/renewal/field-dec-mount-volumes-nfs-and-smb-from-nas-copy-1-en.svg)

*A reconstruction of the choices in the DS920+ setup. I left out real addresses and accounts.*

On Ubuntu I installed the tools for the chosen method and created a directory where the share would appear. I tried connecting it directly first. If I could not read a file at that point, an automatic mount at boot would only bring back the same problem.

## The name can outlast the mount

I created the directory before mounting the share. It can still exist after the share is unmounted. A file I thought I was writing to the NAS could end up only on the Ubuntu server.

I would add one more check to those instructions today. Put a test file with a distinctive name on the NAS. Open it from Ubuntu under the account that will actually use it. After verifying the name and contents, close the file and unmount the temporary share. Confirm the share has disappeared from the list of mounted storage, then set up the automatic mount.

![Reading the same file twice · Temporary mount / After restarting](/assets/img/posts/renewal/field-dec-nas-reads-en.svg)

*A hypothetical check using a test file and the account that would read it.*

After a reboot, I’d open that file again under the same account. The first read tells me I can connect the share myself. The second tells me whether the server can find the file without me there.
