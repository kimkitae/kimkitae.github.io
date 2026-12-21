---
layout: post
title: "iOS 14.4 broke the connection. Appium had to stay put."
author: KimKitae
date: 2021-01-30 00:34:00 +0800
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/webdriveragent-upgrade/
translation_url: /posts/webdriveragent-upgrade/
description: "A narrow WebDriverAgent update in 2021 exposed a dependency I needed to bring along."
categories: [Automation, iOS]
tags: [Automation, iOS]
---

After I updated to iOS 14.4, my existing WebDriverAgent stopped working. It connected the automation to the device. Without that link I couldn’t check a single app feature.

The project required me to keep our version of Appium. I opted to replace WebDriverAgent alone. With one folder to swap, it was tempting to think the scope of the change would be just as small.

## What the new folder lacked

The build stalled while Carthage was preparing dependencies. The replacement folder lacked files the existing build relied on. I kept the relevant configuration and support files from the previous folder, restored them in the corresponding locations and fetched the dependencies again.

![Scope of the 2021 change. Keep · The project’s Appium version / Replace · WebDriverAgent on the test side / Check again · Dependencies of the old build](/assets/img/posts/renewal/field-webdriveragent-upgrade.en.svg)

*The scope of the 2021 recovery. I wouldn’t use this as an installation guide today.*

What exactly does it mean to go back to a working setup? Knowing the name of the installed version tells me very little about the extra pieces that made it build.

## What I would preserve next time

I’d first see whether I could recreate the old combination in a fresh environment. Only then would I change the device bridge and compare the two builds. I’d start with the [Appium XCUITest driver documentation](https://appium.github.io/appium-xcuitest-driver/) before reaching for my old folder swap.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
