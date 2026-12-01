---
keywords: 시각적 경험 작성기 선택 사항;경험 작성기 선택 사항;경험 선택 사항;오퍼 결정;오퍼 결정;ajo;여정 최적화 도구
description: '[!DNL Adobe Journey Optimizer]에서 만든 오퍼 결정을 활동에 추가하는 방법을 알아봅니다.'
title: 오퍼 의사 결정 사용
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="이전" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1008'
ht-degree: 3%
---
# 오퍼 의사 결정 사용 {#offer-decision}

>[!BEGINSHADEBOX]

**이 페이지에서:** 요구 사항, 샘플 사용 사례 및 제한 사항을 포함하여 [!DNL Adobe Journey Optimizer]에서 만든 오퍼 결정을 [!DNL Target] 활동에 추가하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Journey Optimizer]개의 오퍼 결정이 있는 [!DNL Adobe Target]은(는) 웹과 모바일에서 방문자에게 다음 최상의 오퍼를 결정하고 전달합니다.

[!DNL Adobe Journey Optimizer]에서 만든 오퍼 결정은 **[!UICONTROL 시각적 경험 작성기]**(VEC) 또는 **[!UICONTROL 양식 기반 작성기]**&#x200B;를 사용하여 [!DNL Target] 활동(수동 **[!UICONTROL A/B 테스트]** 또는 **[!UICONTROL 경험 타깃팅]**)에 추가하여 [!DNL Target]에서 제공하는 인바운드 채널의 방문자에게 개인화된 오퍼를 테스트하고 전달할 수 있습니다.

[!DNL Adobe Journey Optimizer] 및 오퍼 결정에 대한 자세한 내용은 [Journey Optimizer 시작](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=ko) 및 [의사 결정 관리 정보](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=ko-KR)를 참조하십시오.

## 요구 사항 {#requirements}

[!DNL Target]에서 오퍼 결정 사용에 다음 요구 사항이 적용됩니다.

| 요구 사항 | 세부 사항 |
|---|---|
| 구현 | [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=ko){target=_blank}을(를) 사용하여 [!DNL Adobe Target Standard] 또는 [!DNL Adobe Target Premium]을(를) 구현했습니다. [!DNL Target]이(가) at.js 또는 다른 [!DNL Target] SDK로 구현된 경우에는 이 기능을 사용할 수 없습니다. |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate]&#x200B;(AJO + Offer Decisioning) 또는 [!DNL Adobe Experience Platform] 및 **[!UICONTROL Offer Decisioning]** 응용 프로그램 서비스 추가 기능입니다. |
| 활동 유형 | [!DNL Target]/[!DNL Adobe Journey Optimizer] 통합은 [수동 **[!UICONTROL A/B 테스트]**](/help/main/c-activities/t-test-ab/test-ab.md#types) 및 [**[!UICONTROL 경험 타깃팅]**](/help/main/c-activities/t-experience-target/experience-target.md)(XT) 활동만 지원합니다. 이 기능은 다른 활동 유형에는 사용할 수 없습니다. |

## 샘플 사용 사례 {#sample-use-cases}

다음 예제에서는 [!DNL Target]/[!DNL Adobe Journey Optimizer] 통합을 사용하여 [!DNL Target] 활동에서 오퍼 결정을 전달하는 방법을 보여 줍니다.

### 스포츠 머천다이징

Sporting League의 마케터는 홈페이지(데스크탑 및 모바일 웹 사이트 모두)의 콘텐츠를 개인화하려고 합니다. 콘텐츠는 여러 차원을 기반으로 개인화되며 관련 프랜차이즈 상품을 쇼핑할 수 있는 오퍼가 표시됩니다. 차원은 다음과 같습니다.

* 방문자가 가장 좋아하는 팀
* 최근 선수 또는 선수 활동(예: 팀 이동, 계약 업데이트 또는 부상)

예를 들어 도르트문트, 프랑크푸르트, 보훔 등의 각 지역과 이러한 팀의 암시적이고 명시적인 팬인 사용자에 대해 개인화된 경험이 제공됩니다. 지표로, 마케터는 상품 사이트 방문 횟수 및 클릭 수를 확인합니다.

마케터는 기본 경험과 개인화된 경험(각 지역 및 팀에 대한 오퍼가 있는 오퍼 결정 포함) 간에 **[!UICONTROL A/B 테스트]** 활동(50/50 분할)을 디자인합니다. 이 활동은 통제 경험과 개인화된 경험에 대한 전환 및 상승도를 결정합니다.

### 게임 스트리밍 플랫폼

게임 조직의 마케터는 독일, 프랑스, 멕시코, 브라질 등 다양한 지역의 데스크탑 및 모바일 사용자에게 게임 스트리밍 플랫폼에 대한 개인화된 오퍼를 제공하려고 합니다. 방문자가 이러한 지역 중 하나에서 데스크탑 또는 모바일 웹 사이트에 액세스하면 게임 스트리밍에 대한 오퍼가 로컬 언어로 제공되고 해당 가격이 로컬 통화로 제공됩니다.

[!DNL Adobe Journey Optimizer]에서 대상이 지정된 각 지역에 대해 개인화된 홈 페이지 대표 오퍼를 만들 수 있으며 기본 홈 페이지 대표 기능이 있는 대체 오퍼를 만들 수도 있습니다. 그런 다음 이러한 오퍼와 해당 자격 규칙을 통합하는 오퍼 결정을 만들 수 있습니다. 그런 다음 [!DNL Target]에서 [!DNL Experience Targeting]&#x200B;(XT) 활동을 만들 수 있으며 해당 오퍼 결정을 데스크톱 또는 모바일 웹 사이트에 삽입하여 방문자에게 개인화된 경험을 전달할 수 있습니다.

## 오퍼 결정을 사용하는 경험 만들기 {#create-experience}

개인화된 오퍼를 테스트하고 게재하려면 [!DNL Target] 활동의 경험에 오퍼 결정을 추가하십시오.

1. **[!UICONTROL 시각적 경험 작성기]**(VEC)에서 수동 **[!UICONTROL A/B 테스트]** 또는 **[!UICONTROL 경험 타깃팅]**(XT) 활동을 편집하거나 만드는 동안 페이지 요소를 클릭하여 [옵션 메뉴](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)를 표시합니다.

   ![시각적 경험 작성기의 옵션 메뉴](assets/options-menu1.png)

   >[!NOTE]
   >
   >**[!UICONTROL 오퍼 결정]**&#x200B;을 사용하는 경험은 [**[!UICONTROL 양식 기반 경험 작성기]**](/help/main/c-experiences/form-experience-composer.md)에서도 만들 수 있습니다.

1. **[!UICONTROL 콘텐츠 바꾸기]**&#x200B;를 클릭한 다음 **[!UICONTROL 오퍼 결정]**&#x200B;을 클릭합니다.

   **[!UICONTROL 오퍼 결정]** 옵션은 [수동 **[!UICONTROL A/B 테스트]**](/help/main/c-activities/t-test-ab/test-ab.md#types) 또는 [**[!UICONTROL 경험 타깃팅]**](/help/main/c-activities/t-experience-target/experience-target.md)(XT) 활동을 편집하거나 만들 때만 사용할 수 있습니다. 이 옵션은 다른 활동 유형에는 사용할 수 없습니다. 메뉴에서 사용할 수 있는 옵션은 선택한 요소에 따라 달라집니다.

   ![시각적 경험 작성기의 옵션 메뉴](assets/options-menu.png)

1. VEC 오른쪽의 **[!UICONTROL 오퍼 결정 추가]** 레일에서 원하는 샌드박스를 선택한 다음 **[!UICONTROL 오퍼 결정 선택]**&#x200B;을 클릭합니다.

   [!DNL Adobe Experience Platform]의 [sandbox](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=ko){target=_blank}이(가) 인스턴스를 가상 환경으로 분할합니다. 예를 들어 프로덕션 환경과 스테이징 환경이 존재할 수 있습니다. [!DNL Adobe Journey Optimizer]의 [placement](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=ko){target=_blank}을(를) 사용하면 올바른 오퍼 콘텐츠가 올바른 위치에 표시되는지 확인할 수 있습니다.

   ![오퍼 결정 추가 대화 상자의 샌드박스 및 배치 드롭다운 목록](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. 원하는 오퍼 배치 및 오퍼 결정을 선택한 다음 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.

   ![오퍼 결정 선택 대화 상자](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. 웹 사이트가 VEC에 표시되고, 여기서 새로 만든 오퍼 결정은 **[!UICONTROL 수정]** 레일에 표시됩니다. **[!UICONTROL 오퍼 결정]** 레일 하단의 **[!UICONTROL 오퍼 미리 보기]** 아래에 있는 오퍼를 클릭하여 오퍼 결정을 검사할 수 있습니다.

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![오퍼 미리 보기](assets/offer-preview2.png)

1. 안내가 있는 3파트로 구성된 워크플로의 **[!UICONTROL 타깃팅]** 및 **[!UICONTROL 목표 및 설정]** 단계를 완료하여 활동 만들기를 완료합니다.

   >[!IMPORTANT]
   >
   >[!DNL Target] 활동이 개인화되도록 하려면 현재 활동의 시작 및 종료 날짜가 [!DNL Adobe Journey Optimizer]에 있는 오퍼 결정의 시작 및 종료 날짜와 동기화되어 있는지 확인하십시오. [!DNL Target] 시작 및 종료 날짜가 오퍼 결정의 날짜 범위를 벗어나는 경우 기본 [!DNL Target] 콘텐츠가 방문자에게 표시됩니다.

## 참고 사항 및 제한 사항 {#limitations}

오퍼 결정 작업 시 다음 정보를 고려하십시오.

* 활동에서 오퍼 결정을 사용하는 경우 [[!UICONTROL 보고 소스로 Analytics]](/help/main/c-integrating-target-with-mac/a4t/a4t.md)(A4T)를 사용할 수 없습니다. 오퍼 결정이 활동에 사용되는 경우 활동 설정 중 **[!UICONTROL 목표 및 설정]** 페이지에서 [!DNL Target]을(를) 보고 소스로 선택합니다.
* 텍스트/html 컨텐츠 유형의 오퍼는 deliveryURL 컨텐츠 전달을 지원하지 않습니다. deliveryURL은 클라이언트가 컨텐츠를 명시적으로 가져오고 작성하는 역할을 담당하는 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)를 통해서만 지원됩니다.
* [!DNL Target] 보고에서는 오퍼 결정 수준 보고를 제공하지 않습니다.
* 오퍼 결정을 포함하는 [!DNL Target] 경험에 대해 [QA 링크](/help/main/c-activities/c-activity-qa/activity-qa.md)을(를) 시각화하는 것은 해당 오퍼 결정에 대한 [!DNL Adobe Journey Optimizer]의 빈도 제한 설정에 영향을 줍니다.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
