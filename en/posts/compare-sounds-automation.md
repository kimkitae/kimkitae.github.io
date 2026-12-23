---
layout: post
title: "I tested an app chime with the TV on at home"
author: KimKitae
date: 2024-08-01 14:00:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/compare-sounds-automation/
translation_url: /posts/compare-sounds-automation/
description: "I recorded the part of an Appium scenario where a notification should sound and compared it with a reference clip."
categories: [Automation, Testing]
tags: [Testing, Automation]
---

I was running an Appium test at home in 2024, with the TV on and my family talking. I was after one short notification sound from the app, somewhere in all that. When I compared the recorded audio with my reference clip, I got a match.

## I thought of the apps that recognise songs

You know those apps that can name a song after hearing a few seconds of it? I thought of them. In my case, I already knew which sound I wanted. What I had to decide was when to start listening and when to stop.

I saved the reference sound first. Then I used Appium to get to the right screen and started recording just before the expected chime. Once that window had passed, I stopped recording, brought the file back and pulled out the audio. That is what I compared with the saved reference.

![The two files in one check · Before the run / During the run / Comparison](/assets/img/posts/renewal/field-dec-compare-sounds-automation-1-en.svg)

*Even on a long run I cared about a short window around the notification.*

I used audio fingerprinting to compare the sounds. My earlier post linked a different project with the same name. [This Dejavu project](https://github.com/worldveil/dejavu) is the one for audio.

## What I can miss when I open a video

A clean recording of the screen transition can look convincing. But [one common Android screen recording method](https://developer.android.com/tools/adb#screenrecord) leaves out audio. If the file has no audio, no amount of comparing will tell me whether the app was quiet at the time. It is safer to check for sound in the file before comparing anything.

![Three questions about a sound. Recording · Could this file capture audio? / Recognition · Can I rule out a different chime? / Scope · What does the result establish?](/assets/img/posts/renewal/field-compare-sounds-automation.en.svg)

*I’d check for an audio track before trying to recognise a chime.*

If I could add one more run to that experiment at home, I would leave the TV on and turn off only the app chime. I know the match worked when the sound was there. I don't know whether it would also report a match with the chime off. And that one result can't tell me how well this holds up in another room or on another device.
