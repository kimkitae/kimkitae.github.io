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

The TV was on and my family was talking. Both made it into the recording. When I compared the file with the reference, it still matched the notification I was looking for. I was pleased enough with that result to write it down in 2024.

## I thought of the apps that recognise songs

Play a few seconds of music and an app tells you the song. In my case I already knew the answer. I needed to know whether a particular sound played at a particular point in a test.

I registered the reference sound first. Then I used Appium to get to the right screen and started recording just before the expected chime. Once that part of the scenario was over, I stopped recording, brought the file back from the device and extracted the audio.

![The two files in one check · Before the run / During the run / Comparison](/assets/img/posts/renewal/field-dec-compare-sounds-automation-1-en.svg)

*Even on a long run I cared about a short window around the notification.*

I used audio fingerprinting to compare the sounds. My earlier post linked a different project with the same name. [This Dejavu project](https://github.com/worldveil/dejavu) is the one for audio.

## What I can miss when I open a video

A clean recording of the screen transition can look convincing. But [one common Android screen recording method](https://developer.android.com/tools/adb#screenrecord) leaves out audio. Nothing I do to a silent video track can tell me whether the app was quiet at the time.

![Three questions about a sound. Recording · Could this file capture audio? / Recognition · Can I rule out a different chime? / Scope · What does the result establish?](/assets/img/posts/renewal/field-compare-sounds-automation.en.svg)

*I’d check for an audio track before trying to recognise a chime.*

I’d add one more recording to that experiment at home. Leave the TV on and turn off just the app chime. I wrote down that the tool found the sound when it was there. My notes don’t tell me whether it would also have claimed a match when it wasn’t.
