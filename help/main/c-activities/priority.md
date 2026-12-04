---
keywords: 설정;우선순위
description: '[!DNL Adobe Target]이(가) 사용 중인 [!DNL Target] 인터페이스와 활동 만들기 기능에 따라 페이지에 전달할 활동을 다르게 결정하는 방법을 알아봅니다.'
title: '[!DNL Target]은(는) 다른 활동에 우선 순위를 어떻게 할당합니까?'
feature: Activities
role: User
level: Intermediate, Experienced
exl-id: c32f1699-e564-40dd-8ff1-7c75a672c6ef
TQID: 'https://experienceleague.adobe.com/KSkJ1CDkd4hgwnLQ1RKn8l8r2MDIO-6flcHcdN0c0oQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 19%
---
# 우선순위 {#priority}

>[!BEGINSHADEBOX]

**이 페이지에서:** 경험 작성기 및 사용 중인 [!DNL Target] 요청 유형에 따라 [!DNL Adobe Target]에서 페이지에 전달할 활동을 결정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]은(는) 사용 중인 [!DNL Target] 인터페이스와 활동 만들기 기능([**[!UICONTROL 시각적 경험 작성기(VEC)]**](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) 또는 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md))에 따라 페이지에 전달할 활동을 다르게 결정합니다. 다음 표에는 아래 섹션에 자세히 나와 있는 세 가지 사례가 요약되어 있습니다.

| 시나리오 | 게재할 수 있는 활동 | 콘텐츠 반환됨 |
|---|---|---|
| **[!UICONTROL 시각적 경험 작성기]**&#x200B;만 해당 또는 **[!UICONTROL 양식 기반 경험 작성기]**(전역 [!DNL Target] 요청만 해당) | 다수 | 일치하는 모든 활동의 콘텐츠입니다. 선택기가 겹치면 우선순위가 가장 높은 활동의 콘텐츠가 표시됩니다. |
| **[!UICONTROL 양식 기반 경험 작성기]** 및 **[!UICONTROL 시각적 경험 작성기]** | 다수 | 양식 기반 활동의 우선순위가 가장 높은 경우 해당 컨텐츠와 일치하는 모든 VEC 활동의 컨텐츠. VEC 활동에 가장 높은 우선 순위가 있는 경우 일치하는 모든 VEC 활동의 콘텐츠만 해당됩니다. |
| 비전역 [!DNL Target] 요청이 있는 **[!UICONTROL 양식 기반 경험 작성기]** | 통화당 1개 | 가장 높은 우선 순위 일치 활동의 컨텐츠입니다. |

## VEC 또는 글로벌 요청이 있는 [!UICONTROL 양식 기반 경험 작성기] {#section_4A0A317DFED345649B58B0CB5B410C8B}

회사에서 VEC만 사용하는 경우 동일한 호출에 대해 여러 활동의 콘텐츠가 반환될 수 있습니다. 활동은 다음 결정 플로우를 사용하여 전달됩니다.

1. [!DNL Target] 서버 호출이 [!DNL Target]에 도달합니다. 호출에는 요청된 페이지의 URL에 대한 정보가 전달됩니다.
1. [!DNL Target]은(는) 해당 URL에서 실행 중인 모든 활동을 가져옵니다. 이러한 활동이 게재 후보입니다.
1. [!DNL Target]이(가) 방문자를 후보 활동에 일치시키려고 합니다.

   {{visitor-matching}}

1. 방문자가 일치하는 모든 활동 및 경험에 대한 컨텐츠가 페이지에 반환되므로 동일한 호출에 대해 여러 활동의 컨텐츠를 전달할 수 있습니다.
1. [!DNL Target]은(는) 각 활동의 콘텐츠가 참조하는 [CSS 선택기](/help/main/c-experiences/c-visual-experience-composer/vec-selectors.md)를 비교합니다. 활동이 다른 선택기를 참조하는 경우 모든 콘텐츠가 표시됩니다.
1. 선택기가 겹치거나 중복되는 경우 우선순위가 가장 높은 활동의 콘텐츠가 표시됩니다.

   >[!IMPORTANT]
   >
   >[!DNL Target]은(는) 페이지의 모든 활동에 대한 콘텐츠를 반환하는데, 이 콘텐츠는 우선순위가 가장 낮은 콘텐츠부터 시작하여 가장 낮은 우선순위에서 가장 높은 우선순위 순서로 각 활동에 의해 덮어써집니다. 일반적으로 이렇게 하면 우선순위가 가장 높은 콘텐츠가 표시됩니다. 그러나 우선순위가 낮은 활동이 페이지의 DOM 구조를 변경하는 경우 우선순위가 높은 활동이 페이지 구조를 인식하지 못할 수 있으므로 우선순위가 낮은 콘텐츠가 표시됩니다.

1. 여러 활동이 우선순위 수준을 공유하는 경우 타이 브레이커가 적용됩니다. 활동 중 하나에 대상 타깃팅이 있는 경우 해당 활동이 표시됩니다. 모든 활동에 타겟팅이 있거나 하나도 없는 경우, 먼저 승인된 활동이 표시됩니다.
1. 페이지에서 실행되는 모든 활동의 결과는 카운트되고 보고서에 반영됩니다.

## [!UICONTROL 양식 기반 경험 작성기] 및 VEC {#section_4620253E1CE942DD830724C7822B175F}

회사에서 VEC를 **[!UICONTROL 양식 기반 경험 작성기]** *및*&#x200B;를 사용하는 경우 여러 **[!UICONTROL 양식 기반 경험 작성기]** 및 VEC 활동의 콘텐츠가 전달될 수 있습니다. 이전에는 양식 기반 워크플로우에서 하나의 활동만 전달할 수 있었습니다. 더 이상 게재할 수 있는 양식 기반 활동 수에 제한이 없습니다.

활동 전달은 다음 결정 플로우를 사용하여 결정됩니다.

1. [!DNL Target] 서버 호출이 [!DNL Target]에 도달합니다. 호출에는 [!DNL Target] 요청 및 URL에 대한 정보가 포함되어 있습니다.
1. [!DNL Target]은(는) 해당 [!DNL Target] 요청에서 실행 중인 모든 활동을 가져옵니다. 이러한 활동이 게재 후보입니다.
1. [!DNL Target]이(가) 방문자를 후보 활동에 일치시키려고 합니다.

   {{visitor-matching}}

1. [!DNL Target]은(는) 일치하는 활동 중 우선 순위가 가장 높은 활동을 확인하고 해당 활동이 **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;에서 만들어졌는지 VEC에서 만들어졌는지 확인합니다.
1. 양식 기반 활동의 우선순위가 가장 높으면 해당 콘텐츠가 일치하는 모든 VEC 활동의 콘텐츠와 함께 반환됩니다.
1. VEC 활동의 우선순위가 가장 높으면 일치하는 모든 VEC 활동의 콘텐츠가 반환되지만 양식 기반 활동 콘텐츠는 반환되지 않습니다.
1. 페이지에서 실행되는 모든 활동의 결과는 카운트되고 보고서에 반영됩니다.

**예**

두 가지 활동이 있습니다. 하나는 브랜드 검색 키워드 &quot;Nike&quot;를 타겟팅하고 다른 하나는 비브랜드 키워드 &quot;sneakers&quot;를 타겟팅합니다. 두 활동의 우선 순위를 확인합니다. Nike 활동이 우선순위가 더 높은 경우 해당 콘텐츠가 표시됩니다. 운동화 활동이 우선순위가 더 높은 경우 해당 콘텐츠가 표시됩니다.

타깃팅된 두 활동의 우선순위가 서로 같다면, 가장 최근에 본 활동이 표시됩니다. 방문자가 해당 페이지를 처음 방문했다면 가장 최근에 활성화된 활동이 표시됩니다.

## 비전역 요청이 있는 [!UICONTROL 양식 기반 경험 작성기] {#section_C3F5F09B0B2D4EF795C5929D5C426A8C}

회사에서 양식 기반 작성기의 글로벌 [!DNL Target] 요청 이외의 [!DNL Target]개의 요청을 사용하는 경우 호출당 하나의 활동에서만 콘텐츠를 반환할 수 있습니다. 활동 전달은 다음 결정 플로우를 사용하여 결정됩니다.

1. [!DNL Target] 서버 호출이 [!DNL Target]에 도달합니다. 호출에는 [!DNL Target] 요청 및 URL에 대한 정보가 포함되어 있습니다.
1. [!DNL Target]은(는) 해당 [!DNL Target] 요청에서 실행 중인 모든 활동을 가져옵니다. 이러한 활동이 게재 후보입니다.
1. [!DNL Target]이(가) 방문자를 우선 순위가 가장 높은 후보 활동에 일치시키려고 합니다.

   {{visitor-matching}}

1. 여러 활동이 우선순위 수준을 공유하는 경우 타이 브레이커가 적용됩니다. 활동 중 하나에 대상 타깃팅이 있는 경우 해당 활동이 표시됩니다. 모든 활동에 타겟팅이 있거나 하나도 없는 경우, 먼저 승인된 활동이 표시됩니다.
1. 해당 단일 활동의 콘텐츠가 페이지로 반환됩니다.

## 예 {#section_F6A788AAC3884A2FA03E47F0557A1213}

>[!NOTE]
>
>설정에 따라 우선순위 값은 달라집니다. **[!UICONTROL 낮음]**, **[!UICONTROL Medium]** 또는 **[!UICONTROL 높음]**&#x200B;의 기존 설정을 사용하거나 0에서 999까지 세분화된 우선순위를 사용할 수 있습니다. 자세한 내용은 [활동 설정](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC)을 참조하세요.

**두 활동에서는 서로 다른 선택기에 대해 [!UICONTROL 시각적 경험 작성기]에서 만든 오퍼만 사용합니다**

* 활동 1: target-global-mbox, selector1, visualExpCompOffer1, 우선순위 낮음
* 활동 2: target-global-mbox, selector2, visualExpCompOffer2, 우선순위 높음

응답: visualExpCompOffer1, visualExpCompOffer2

**두 활동에서는 동일한 선택기에 대해 [!UICONTROL 시각적 경험 작성기]에서 만든 오퍼만 사용합니다**

* 활동 1: target-global-mbox, selector1, visualExpCompOffer1, 우선순위 낮음
* 활동 2: target-global-mbox, selector1, visualExpCompOffer2, 우선순위 높음

응답: visualExpCompOffer1, visualExpCompOffer2

## 교육 비디오: 활동 설정(3:02)

이 비디오에는 활동 설정에 대한 정보가 포함되어 있습니다.

* 활동의 목표 입력
* 활동의 우선순위 수준 설정
* 활동 시작 및 종료 시간 예약
* 보고서 필터를 작성하기 위해 보고 대상 추가
* 활동에 대한 메모 입력

>[!VIDEO](https://video.tv.adobe.com/v/3507948?captions=kor)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-priority.md}}
