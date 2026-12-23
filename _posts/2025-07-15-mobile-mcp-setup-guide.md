---
title: "AI가 테스트폰에서 버튼을 찾아 누르기까지"
author: KimKitae
date: 2025-07-15 12:00:00 +0900
last_modified_at: 2026-12-24
description: "2025년 5월, Appium MCP로 설정 화면의 History 아이콘을 찾았습니다. 아이폰에서는 스크린샷과 터치의 좌표 단위가 달랐습니다."
categories: [Automation, MobileTest]
tags: [Mobile-MCP, MCP, Cursor, Claude, Appium, 모바일테스트]
translation_url: /en/posts/mobile-mcp-setup-guide/
pin: true
---

> 사용자 설정 화면에서 History 아이콘을 찾아 Locator를 생성해줘

[2025년 5월 24일에 LinkedIn에 올린 글](https://kr.linkedin.com/posts/%EA%B8%B0%ED%83%9C-%EA%B9%80-88597817a_ai-%EA%B8%B0%EC%88%A0%EC%9D%98-%EA%B8%89%EC%86%8D%ED%95%9C-%EB%B0%9C%EC%A0%84%EC%9C%BC%EB%A1%9C-%EC%9A%B0%EB%A6%AC%EA%B0%80-%EC%9D%BC%ED%95%98%EB%8A%94-%EB%B0%A9%EC%8B%9D%EC%9D%B4-%EA%B7%BC%EB%B3%B8%EC%A0%81%EC%9C%BC%EB%A1%9C-%EB%B3%80%ED%95%98%EA%B3%A0-%EC%9E%88%EC%8A%B5%EB%8B%88%EB%8B%A4-activity-7331843118981402625-OFn7)에 적어 둔 요청입니다. 그때 저는 모바일 테스트를 짜면서 Appium MCP를 쓰고 있었습니다.

일주일 뒤인 [5월 31일에는 제 Appium MCP에 두 가지 기능을 넣었습니다.](https://github.com/kimkitae/appium-mcp/commit/5d3b65f735f7a90999d2e3ff511a4d6e77617dbb) 하나는 스크린샷과 화면 구조를 함께 읽는 기능이고, 다른 하나는 화면에서 고른 좌표를 누르는 기능입니다.

두 번째 기능을 테스트할 때는 이런 경우도 따져야 했습니다. 예를 들어 배율이 2배인 화면의 스크린샷에서 가로 40, 세로 60인 곳을 골랐다면 실제 터치는 20, 30으로 보내야 합니다. 스크린샷은 픽셀로 재고 아이폰 터치는 포인트로 받기 때문입니다. 2배 화면에서는 1포인트가 가로와 세로로 각각 2픽셀이라 두 값을 2로 나눕니다.

지금 [Phone Harness](https://github.com/phone-harness/phone-harness)는 맥에 띄운 아이폰 화면을 읽고 조작합니다. 이 글을 다시 쓰면서 두 저장소의 날짜를 나란히 놓아 봤습니다. [Phone Harness의 첫 커밋](https://github.com/phone-harness/phone-harness/commit/22abed41df1ce5862b289e06e5534bc72704b21d)은 2026년 8월 7일입니다. 제가 그 두 기능을 넣고 14개월이 지난 뒤였습니다.

![2025년 5월 24일 Appium MCP 사용 기록, 5월 31일 화면 읽기와 터치 구현, 2026년 8월 7일 Phone Harness 첫 커밋](/assets/img/posts/renewal/field-dec-priority-ko.svg)

## 버튼 하나 찾는 데 왜 AI까지 썼을까

사람 눈에는 설정 화면의 시계 모양 아이콘이 바로 보입니다. 테스트를 짤 때는 다음번에 앱을 열었을 때도 같은 아이콘을 찾아갈 방법이 필요합니다. 그때 쓰는 단서가 로케이터입니다.

예전에는 제가 직접 화면을 하나씩 열고 요소를 뒤져 가며 그 단서를 찾았습니다. [여러 대의 폰으로 테스트를 돌릴 때](/posts/mobile-automation/)는 앱이 바뀌고 나서야 예전에 쓰던 이름으로 버튼을 못 찾는다는 걸 알게 되는 일도 많았습니다.

그래서 새 테스트를 쓸 때는 지금 보고 있는 화면에서 필요한 항목을 찾아 달라고 했고, 기존 테스트를 손볼 때는 로케이터를 바꾸거나 예전 값이 아직 유효한지 확인하는 데 MCP를 썼습니다. 설정 화면 전체를 살펴봐야 할 때는 화면에 있는 텍스트와 각각의 위치를 찾는 방법을 한꺼번에 정리해 달라고 했고요.

![가상 설정 화면의 History 아이콘과 테스트가 같은 항목을 다시 찾는 데 필요한 단서](/assets/img/posts/renewal/field-dec-appium-history-ko.svg)

*당시 글에 적었던 요청을 예시 화면으로 다시 그렸습니다.*

## 찾은 자리를 눌렀는데 좌표는 절반이었습니다

[제 appium-mcp 저장소](https://github.com/kimkitae/appium-mcp)에서 화면을 읽기 전에 먼저 할 일이 있었습니다. 테스트폰이 여러 대라면 그중 [어느 기기에 연결할지](https://github.com/kimkitae/appium-mcp/commit/efe36e5ed272499116032c2ed75a12a7b7ee391b)부터 정해야 했습니다. 기기를 고르고 나면 [스크린샷과 화면 구조](https://github.com/kimkitae/appium-mcp/commit/5d3b65f735f7a90999d2e3ff511a4d6e77617dbb)를 같이 보고 버튼을 찾을 수 있었습니다.

좌표를 어느 단계에서 바꿀지는 6월과 12월에 한 번씩 손봤습니다.

[6월 11일에 남긴 테스트](https://github.com/kimkitae/appium-mcp/pull/46)를 보면 화면 배율이 2배일 때 가로 40, 세로 60인 지점을 누르라고 했을 때, 실제 터치를 전달하는 쪽에 **가로 20, 세로 30**이 넘어가야 통과합니다. 손가락으로 쓸어 넘기는 동작은 출발점과 도착점을 모두 맞춰야 했습니다.

![배율이 두 배인 가상 화면에서 스크린샷의 40, 60 픽셀과 터치 위치 20, 30 포인트가 같은 지점을 가리키는 모습](/assets/img/posts/renewal/field-dec-appium-coordinates-ko.svg)

*당시 모의 테스트에 사용한 숫자입니다. 실제 단말의 화면 크기나 터치 기록은 아닙니다.*

6월에는 스크린샷을 원래 크기로 두고 누르기 직전에 좌표를 바꿨습니다. [12월 29일에는](https://github.com/kimkitae/appium-mcp/commit/833f8d4a4e16fbac3ece631506b459717ae1a728) 아이폰에서 처음부터 터치에 쓰는 단위에 맞춰 이미지를 줄이는 쪽으로 바꿨습니다. 그러면 화면을 보고 고른 위치를 누를 때 다시 나눌 필요가 없습니다.

[이튿날에는 화면 요소 목록과 이미지도 더 작게](https://github.com/kimkitae/appium-mcp/commit/9c48d2b22ad9e140d3093cf4f402e79913160e0b) 만들었습니다. 처음에는 화면을 통째로 가져오는 기능부터 만들었는데, 연말에는 텍스트 목록만 보고도 찾을 수 있는 버튼에 매번 이미지가 필요한지 따지고 있었습니다.

## 13초에서 멈춰 보면, 테스트 하나가 더 보입니다

이 글을 처음 올린 2025년 7월에는 [Mobile Next의 Mobile MCP](https://github.com/mobile-next/mobile-mcp)를 Cursor와 Claude Desktop에 연결하는 방법을 소개했습니다. 제 저장소에도 이 프로젝트를 바탕으로 작업한 부분이 있습니다. 아래 영상은 두 저장소에 공통으로 걸려 있는 **Mobile Next의 공개 시연 링크**에서 재생됩니다.

<video controls playsinline preload="metadata" aria-label="Mobile Next 공개 시연. 유튜브 검색 결과에서 조회수 조건에 맞는 첫 영상을 엽니다." style="width:100%;height:auto;aspect-ratio:16/9;background:#102129;border-radius:10px" src="https://github.com/user-attachments/assets/c4e89c4f-cc71-4424-8184-bdbc8c638fa1"></video>

[영상 따로 보기](https://github.com/user-attachments/assets/c4e89c4f-cc71-4424-8184-bdbc8c638fa1) · 42초 · 소리 없음

**6초쯤** 보이는 부탁은 유튜브에서 Linus Tech Tips의 맥북 영상을 검색하고, 조회수 100만 회를 넘긴 첫 번째 영상을 열어 달라는 겁니다.

**13초에서** 잠깐 멈춰 보세요. 맨 위 영상은 210만 회, 그다음 영상은 160만 회입니다. **17초쯤** 첫 번째 영상이 열립니다.

여기서 예전부터 테스트를 만들던 버릇이 나옵니다. 조회수를 읽고 조건에 맞는 영상을 골랐든, 그냥 맨 위 영상을 눌렀든 제 눈앞의 화면은 똑같습니다.

2025년 5월에도 테스트 전체를 AI에게 맡기지는 않았습니다. 화면에서 요소를 찾아 누르는 일은 도구가 해도, 어떤 값을 화면에 두고 무엇이 되어야 통과인지는 제가 정했습니다.

그래서 이 장면으로 테스트를 하나만 만든다면, 첫 번째 영상의 조회수를 210만에서 80만으로 낮추겠습니다. 두 번째는 160만 그대로 두고요. **이제는 두 번째 영상이 열려야 통과입니다.** 맨 위만 누르는 방식은 여기서 걸립니다.
