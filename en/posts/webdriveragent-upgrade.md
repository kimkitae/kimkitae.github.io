---
layout: post
title: "iOS 14.4 broke the connection. Appium had to stay put."
author: KimKitae
date: 2021-01-30 00:34:00 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/webdriveragent-upgrade/
translation_url: /posts/webdriveragent-upgrade/
description: "In 2021, after the iOS 14.4 update, my existing WebDriverAgent stopped working. The next failure came during the build, at the Carthage stage, where the replacement folder turned out to lack files the old build had relied on."
categories: [Automation, iOS]
tags: [Automation, iOS]
---

After I updated to iOS 14.4, my existing WebDriverAgent stopped working. It connected the automation to the device. Without that link I couldn’t check a single app feature.

Upgrading Appium along with it might have been simpler. The automation project depended on that particular version, though. I decided to replace just the WebDriverAgent folder.

## What the new folder lacked

The build stalled while Carthage was preparing dependencies. The replacement folder lacked files the existing build relied on. I kept the relevant configuration and support files from the previous folder, restored them in the corresponding locations and fetched the dependencies again.

![Scope of the 2021 change. Keep · The project’s Appium version / Replace · WebDriverAgent on the test side / Check again · Dependencies of the old build](/assets/img/posts/renewal/field-webdriveragent-upgrade.en.svg)

*The scope of the 2021 recovery. I wouldn’t use this as an installation guide today.*

One folder had been doing two jobs. It held the tool I wanted to replace and the files my build needed to prepare it. When I swapped the whole folder, both went away.

## What I would preserve next time

If I were doing this now, I'd first see whether the old combination could be recreated in a fresh environment. Only then would I change the connection tool and compare the two builds. I'd start with the [Appium XCUITest driver documentation](https://appium.github.io/appium-xcuitest-driver/) before reaching for the 2021 folder swap.
