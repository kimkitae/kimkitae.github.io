---
layout: post
title: "Why I’d open the same file twice after mounting a NAS on Ubuntu"
author: KimKitae
date: 2024-10-28 12:00:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/mount-volumes-nfs-and-smb-from-nas-copy/
translation_url: /posts/mount-volumes-nfs-and-smb-from-nas-copy/
description: "If a shared folder looks empty on Ubuntu, is the NAS share empty? Or am I looking at an empty local directory?"
categories: [server]
tags: [ubuntu, nas]
---

Say I open a shared folder on Ubuntu and find nothing in it. The folder name won't tell me whether I'm looking at the NAS. The same name can sit in the same place before I mount the share and after I unmount it. That was true of both methods I documented in 2024 for connecting my DS920+, NFS and SMB.

## Same folder, different starting points

For NFS, I enabled the service on the NAS, then opened the shared folder's permissions and specified which computer could connect. With SMB, I had to turn to the share service and also check which user account would access the folder.

![Before mounting the share. NFS, SMB, Ubuntu](/assets/img/posts/renewal/field-dec-mount-volumes-nfs-and-smb-from-nas-copy-1-en.svg)

*A reconstruction of the choices in the DS920+ setup. I left out real addresses and accounts.*

On Ubuntu I installed the tools for the chosen method and created a directory where the share would appear. I tried connecting it directly first. If I could not read a file at that point, an automatic mount at boot would only bring back the same problem.

## The name can outlast the mount

I create an empty directory on Ubuntu before mounting the share there. That directory can still exist after I unmount it. If I write a file then, I might think it's on the NAS when it's only on the Ubuntu server.

Today I'd add one more check. I'd put a test file with a distinctive name on the NAS and open it from Ubuntu under the account that will actually use it. Once the name and contents check out, I'd close the file and unmount the temporary share. I'd make sure the share is gone from the list of mounted storage before setting up the automatic mount.

![Reading the same file twice · Temporary mount / After restarting](/assets/img/posts/renewal/field-dec-nas-reads-en.svg)

*A hypothetical check using a test file and the account that would read it.*

After a reboot, I'd open that file again under the same account. The first read tells me I can connect the share by hand. The second tells me whether the server can find the file without any help from me.
