---
layout: post
title: "I tested an app chime with the TV on at home"
author: KimKitae
date: 2024-08-01 14:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/compare-sounds-automation/
translation_url: /posts/compare-sounds-automation/
description: "I recorded the part of an Appium scenario where a notification should sound and compared it with a reference clip."
categories: [Automation, Testing]
tags: [Testing, Automation]
---

The TV was on and my family were talking when I ran an Appium test at home. I wanted to pick out one short notification sound from the app. I got a match against my reference clip.

## I thought of the apps that recognise songs

I thought of those apps that can name a song after hearing a few seconds. I already knew which sound I wanted. What I had to decide was when to start listening and when to stop.

I saved the reference sound first. Then I used Appium to get to the right screen and started recording just before the expected chime. Once that part of the scenario was over, I stopped recording, brought the file back from the device and pulled out the audio. I then compared it side by side with the reference.

![The two files in one check · Before the run / During the run / Comparison](/assets/img/posts/renewal/field-dec-compare-sounds-automation-1-en.svg)

*Even on a long run I cared about a short window around the notification.*

I used audio fingerprinting to compare the sounds. My earlier post linked a different project with the same name. [This Dejavu project](https://github.com/worldveil/dejavu) is the one for audio.

## What I can miss when I open a video

A clean recording of the screen transition can look convincing. But [one common Android screen recording method](https://developer.android.com/tools/adb#screenrecord) leaves out audio. No matter how I compare a file with no audio, I cannot tell whether the app was quiet at the time. So checking for an audio track before comparing is the safer order.

![Three questions about a sound. Recording · Could this file capture audio? / Recognition · Can I rule out a different chime? / Scope · What does the result establish?](/assets/img/posts/renewal/field-compare-sounds-automation.en.svg)

*I’d check for an audio track before trying to recognise a chime.*

If I add one more run to that experiment at home, I would leave the TV on and turn off just the app chime. My notes say the tool found the sound when it was there, but they do not say whether it would claim a match when it is not. I would also remember that one observation cannot tell me how this holds up in another room or on another device.
