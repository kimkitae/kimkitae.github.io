---
title: "iOS 14.4에서 멈춘 테스트, Appium은 그대로 둬야 했다"
author: KimKitae
description: "2021년 iOS 14.4로 올린 뒤 기존 WebDriverAgent가 동작하지 않았다. 빌드를 돌리자 Carthage 단계에서 막혔고, 새로 받은 폴더에 기존 빌드가 쓰던 파일이 빠져 있었다."
date: 2021-01-30 00:34:00 +0800
last_modified_at: 2026-12-22
categories: [Automation, iOS]
tags: [Automation, iOS]
translation_url: /en/posts/webdriveragent-upgrade/
---

iOS 14.4로 올린 뒤 기존 WebDriverAgent가 동작하지 않았다. 이 도구가 단말과 테스트를 연결해 주니 여기서 멈추면 앱의 어느 기능도 확인할 수 없었다.

Appium도 같이 올리면 간단했을지 모른다. 하지만 진행 중인 자동화 프로젝트가 당시 버전에 맞춰져 있었다. 나는 WebDriverAgent 폴더 하나만 바꾸기로 했다.

## 새 폴더에 없던 것

빌드 도중 의존성을 준비하는 Carthage 단계에서 막혔다. 새로 가져온 폴더에는 기존 빌드 과정이 사용하던 파일들이 없었다. 이전 폴더에서 관련 설정과 실행에 필요한 파일들을 따로 보관해 새 폴더의 같은 위치에 넣고, 필요한 의존성을 다시 받았다.

![바꿀 것과 남길 것. 유지 · 기존 프로젝트의 Appium 버전 / 교체 · 단말과 연결하는 WebDriverAgent / 다시 확인 · 이전 빌드가 사용한 의존성](/assets/img/posts/renewal/field-webdriveragent-upgrade.ko.svg)

*2021년 당시의 복구 범위다. 현재 환경에서 그대로 따라 할 설치 절차는 아니다.*

새 폴더를 받고 나서야 예전 폴더에 두 종류의 파일이 섞여 있었다는 걸 알 수 있었다. 교체하려던 도구의 파일과, 내 환경에서 그 도구를 빌드하려고 쓰던 파일이다. 폴더째 바꾸는 순간 두 번째 것도 같이 사라진다.

## 다음에는 무엇을 보관할까

지금 같은 일을 맡는다면 먼저 새 환경에서 기존 조합을 다시 만들 수 있는지 확인하겠다. 그다음에 연결 도구만 바꿔 두 빌드를 비교해야 차이가 드러난다. 2021년의 폴더 교체법을 꺼내기 전에 [Appium의 XCUITest 드라이버 문서](https://appium.github.io/appium-xcuitest-driver/)를 먼저 확인하는 것도 그 때문이다.
