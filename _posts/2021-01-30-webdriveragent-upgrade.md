---
title: "iOS 14.4에서 멈춘 테스트, Appium은 그대로 둬야 했다"
author: KimKitae
description: "도구 하나만 교체하려다 기존 빌드에 기대고 있던 부분을 발견한 2021년의 기록이다."
date: 2021-01-30 00:34:00 +0800
last_modified_at: 2026-12-21
categories: [Automation, iOS]
tags: [Automation, iOS]
translation_url: /en/posts/webdriveragent-upgrade/
---

iOS 14.4로 올린 뒤 기존 WebDriverAgent가 동작하지 않았다. 이 도구가 단말과 테스트를 연결해 주니 여기서 멈추면 앱의 어느 기능도 확인할 수 없었다.

자동화 프로젝트 때문에 Appium은 당시 버전을 유지해야 했다. 나는 연결을 맡은 WebDriverAgent만 교체하기로 했다. 바꿀 폴더가 하나라서 변경 범위도 그만큼 작을 거라고 보기 쉬운 상황이었다.

## 새 폴더에 없던 것

빌드 도중 의존성을 준비하는 Carthage 단계에서 막혔다. 새로 가져온 폴더에는 기존 빌드 과정이 사용하던 파일들이 없었다. 이전 폴더에서 관련 설정과 실행에 필요한 파일들을 따로 보관해 새 폴더의 같은 위치에 넣고, 필요한 의존성을 다시 받았다.

![바꿀 것과 남길 것. 유지 · 기존 프로젝트의 Appium 버전 / 교체 · 단말과 연결하는 WebDriverAgent / 다시 확인 · 이전 빌드가 사용한 의존성](/assets/img/posts/renewal/field-webdriveragent-upgrade.ko.svg)

*2021년 당시의 복구 범위다. 현재 환경에서 그대로 따라 할 설치 절차는 아니다.*

여기서 생각해 볼 만한 건 ‘원래대로 돌아간다’는 말의 범위다. 설치했던 버전 이름을 안다고 해서 그 버전 옆에 어떤 준비물이 붙어 있었는지까지 알 수 있는 건 아니다.

## 다음에는 무엇을 보관할까

지금 같은 일을 맡는다면 먼저 새 환경에서 기존 조합을 다시 만들 수 있는지 확인하겠다. 그 뒤 연결 도구만 바꿔야 차이가 드러난다. 당시의 폴더 교체법보다 [Appium의 XCUITest 드라이버 문서](https://appium.github.io/appium-xcuitest-driver/)를 먼저 확인하는 것도 그 때문이다.

*2026년 12월 21일 개정 · 처음 발행한 날짜는 그대로 두고 당시의 선택과 지금의 생각을 중심으로 다시 썼다.*
