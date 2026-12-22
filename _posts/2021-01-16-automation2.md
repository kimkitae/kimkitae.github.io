---
title: "Espresso 예제를 다시 열었더니 느낌표가 하나 더 있었습니다"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-22
description: "안드로이드 화면에 적힌 인사말과 제가 테스트에서 찾던 문구를 나란히 놓고 봤습니다."
categories: [Automation, Android, Espresso]
tags: [Espresso]
translation_url: /en/posts/automation2/
---

안드로이드 자동화를 연습할 수 있도록 만든 [Espresso 예제](https://github.com/kimkitae/PracticeAutomationEspressoAndroid)입니다. 이 글을 고치려고 화면을 정의한 파일과 테스트를 한쪽씩 열어 봤습니다.

첫 화면에 넣은 문구는 ‘Hello World’였습니다. 제가 테스트에서 기다리는 문구는 ‘Hello World!’였고요.

![첫 화면을 두고 달라진 한 글자. 화면에 쓴 문구, 검사할 문구, 차이](/assets/img/posts/renewal/field-dec-automation2-1-ko.svg)

*인사말은 공개 예제에서 확인한 그대로입니다. 화면 배치는 설명을 위해 다시 그렸습니다.*

## 버튼을 누르기도 전입니다

테스트에서 찾는 첫 번째 버튼의 이름과 화면에 붙인 이름도 달랐습니다. 이번에는 저장소에 남은 파일을 대조했습니다. 실제 기기에서 어느 지점까지 실행되는지는 확인하지 않았습니다.

그럼 제가 예제로 보여 주려던 동작은 무엇이었을까요? 첫 번째 버튼을 누르면 결과 문구가 바뀝니다. 두 번째 버튼을 누르면 입력란에 적은 내용이 결과 자리에 표시됩니다.

![버튼을 누른 뒤 볼 자리. 첫 번째 버튼, 입력란, 두 번째 버튼](/assets/img/posts/renewal/field-dec-automation2-2-ko.svg)

*두 번째 버튼에 사용할 문구는 가상의 입력값입니다.*

두 번째 동작을 확인하려면 결과 자리에 아직 없는 말을 입력해 보는 편이 좋겠습니다. 이미 ‘안녕하세요’가 떠 있는 상태라면 버튼이 아무 일도 하지 않아도 마지막 화면은 똑같거든요.

## 두 예제를 같이 보니

같은 날 소개한 [Appium 예제](/posts/automation1/)에서는 제가 클릭을 두 번 해 놓고 결과를 확인하지 않았습니다. 여기서는 처음에 확인하는 문구부터 맞춰야 했습니다.

다시 누군가와 연습한다면 화면을 열기 전 종이에 두 줄을 적어 보겠습니다. 처음에 보여야 하는 말과, 눌렀기 때문에 비로소 보여야 하는 말. 이번엔 느낌표까지요.
