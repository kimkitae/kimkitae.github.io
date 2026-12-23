---
layout: post
title: "Why I kept Appium in place when my iOS 14.4 tests stopped"
author: KimKitae
date: 2021-01-30 00:34:00 +0800
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/webdriveragent-upgrade/
translation_url: /posts/webdriveragent-upgrade/
description: "Replacing WebDriverAgent left me with a second problem. The clue to the stalled build was in the folder I’d just replaced."
categories: [Automation, iOS]
tags: [Automation, iOS]
---

In 2021, after I upgraded an iPhone to iOS 14.4, my automation stopped before I could test the app. WebDriverAgent, the tool Appium used to control the phone, had stopped working.

The project depended on the version of Appium we already had. I left it in place and downloaded a replacement for WebDriverAgent alone.

## This time the build stopped before it reached the phone

The build stalled at Carthage, the step that brought in the external libraries I needed. The configuration and supporting files that the old build looked for at this step were missing from the new folder.

![Scope of the 2021 change. Keep · The project’s Appium version / Replace · WebDriverAgent on the test side / Check again · Dependencies of the old build](/assets/img/posts/renewal/field-webdriveragent-upgrade.en.svg)

*This diagram shows my 2021 setup. Don’t use it as an installation guide today.*

I took the build settings and scripts from the old folder, put them in the same locations in the new one and downloaded the dependencies again. That’s where my notes end. I didn’t record whether the build finished or whether the first action on the iPhone worked.

![Where my 2021 notes end. First issue · Device connection stopped · Kept the Appium version in place. New build · Carthage stalled · Restored build settings and scripts. Last record · Downloaded the dependencies · Build and device results unknown](/assets/img/posts/renewal/field-polish-ioscheck-en.svg)

*Next time  ·  Could the test read the first screen?*

## The line I wish I’d written

Today I’d start by checking the supported combinations in the [Appium XCUITest driver documentation](https://appium.github.io/appium-xcuitest-driver/). Then I’d run a test on the iPhone and record whether it could read the text on the first screen. That way I’d know whether I’d only downloaded the dependencies or whether the phone had actually responded.
