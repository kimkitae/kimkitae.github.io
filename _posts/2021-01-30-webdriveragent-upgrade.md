---
title: "iOS 14.4에서 테스트가 멈췄는데 Appium을 그대로 둔 이유"
author: KimKitae
description: "WebDriverAgent를 교체하다가 빌드까지 멈췄습니다. 두 번째 문제의 단서는 교체하기 전 폴더에 있었습니다."
date: 2021-01-30 00:34:00 +0800
last_modified_at: 2026-12-24
categories: [Automation, iOS]
tags: [Automation, iOS]
translation_url: /en/posts/webdriveragent-upgrade/
---

2021년, 아이폰을 iOS 14.4로 올린 뒤 자동화 테스트가 앱을 열어 보기도 전에 멈췄습니다. Appium이 아이폰을 조작할 때 쓰는 WebDriverAgent가 동작하지 않았습니다.

진행 중인 프로젝트는 그때 쓰던 Appium 버전에 맞춰져 있었습니다. 그대로 두고 아이폰과 연결하는 WebDriverAgent만 새로 받아 교체하기로 했습니다.

## 이번에는 아이폰에 닿기도 전에 멈췄습니다

새 폴더를 넣고 빌드를 돌리자 Carthage에서 막혔습니다. 빌드에 필요한 외부 라이브러리를 준비하는 단계입니다. 예전 빌드가 이 단계에서 찾던 설정과 스크립트가 새 폴더에는 없었습니다.

![바꿀 것과 남길 것. 유지 · 기존 프로젝트의 Appium 버전 / 교체 · 단말과 연결하는 WebDriverAgent / 다시 확인 · 이전 빌드가 사용한 의존성](/assets/img/posts/renewal/field-webdriveragent-upgrade.ko.svg)

*2021년 제 환경에서 바꾼 부분입니다. 지금 설치하실 때는 이 순서를 그대로 따라 하지 마세요.*

이전 폴더에서 빌드에 쓰던 설정과 스크립트를 따로 챙겨 새 폴더의 같은 자리에 넣었습니다. 그러고 나서야 필요한 라이브러리를 다시 내려받을 수 있었습니다. 당시 글은 여기서 끝납니다. 빌드가 끝나고 실제 아이폰에서 첫 동작까지 성공했는지는 기록에 남기지 않았습니다.

![2021년 메모의 마지막 확인 지점. 첫 문제 · 아이폰과 자동화 연결이 멈춤 · Appium 버전은 그대로 유지. 교체 중 · Carthage 단계에서 빌드 중단 · 기존 설정과 스크립트 복원. 기록의 끝 · 필요한 라이브러리를 다시 받음 · 빌드 완료와 단말 응답은 기록 없음](/assets/img/posts/renewal/field-polish-ioscheck-ko.svg)

*다음에 남길 결과  ·  첫 화면의 글자를 읽었는가?*

## 기록을 한 줄 더 남긴다면

지금이라면 [Appium의 XCUITest 드라이버 문서](https://appium.github.io/appium-xcuitest-driver/)에서 먼저 지원 조합을 확인하겠습니다. 그리고 마지막에는 아이폰에서 테스트를 시작해 첫 화면의 문구를 읽었는지 적어 두겠습니다. 그래야 다음에 이 기록을 펼쳤을 때, 빌드에 쓸 파일을 받은 날과 단말이 다시 응답한 날을 구분할 수 있으니까요.
