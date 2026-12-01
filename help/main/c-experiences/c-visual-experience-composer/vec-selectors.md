---
keywords: 경험 타깃팅;랜딩 페이지 테스트
description: 요소 선택기는 하나 이상의 요소를 식별할 수 있는 CSS 표현식입니다. Adobe [!DNL Target] VEC(시각적 경험 작성기)에서 요소 선택기를 사용하는 방법을 알아봅니다.
title: VEC(시각적 경험 작성기)에서 요소 선택기를 사용할 수 있습니까?
feature: Visual Experience Composer (VEC)
role: Admin, Developer
level: Experienced
exl-id: f4ddb30a-f599-4fe5-861c-2deeeb9a70dd
TQID: 'https://experienceleague.adobe.com/sqvUyLFddt7HPHH62jwpOZmwTIMSg-hyLIUr8w-x7vg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '478'
ht-degree: 4%
---
# [!UICONTROL 시각적 경험 작성기]에 사용된 요소 선택기 {#vec-selectors}

>[!BEGINSHADEBOX]

**이 페이지에서:** 요소 선택기가 [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC)에서 작동하는 방법, 사용되는 선택기를 선택하는 방법, [!DNL Target]에서 요소에 대한 선택기를 생성하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

요소 선택기는 하나 이상의 요소를 식별할 수 있는 CSS 표현식입니다. CSS 선택기에 대한 기본 정보는 *[!DNL Mozilla Developer Network]*(MDN)의 [선택기](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_started/Selectors) 문서에서 사용할 수 있습니다.

요소 클래스를 사용할지 또는 요소 ID를 사용할지 여부는 계정 환경 설정에 지정됩니다. **[!UICONTROL 관리]** > **[!UICONTROL 시각적 경험 작성기]**&#x200B;를 클릭한 다음 선호하는 CSS 선택기를 선택하십시오.

* **[!UICONTROL 요소 ID 사용]**: 여러 요소에 동일한 ID를 사용하거나 페이지 로드 시 요소 ID가 변경될 수 있는 경우 비활성화합니다.
* **[!UICONTROL 요소 클래스 사용]**: 페이지의 요소 클래스가 변경될 수 있는 경우 비활성화합니다.
* **[!UICONTROL 기본 설정 선택기 사용]**: VEC에서 고유한 선택기를 사용하여 웹 사이트의 주요 영역을 식별할 수 있도록 설정합니다.

>[!NOTE]
>
>요소 클래스는 **[!UICONTROL A/B 테스트]**, **[!UICONTROL Automated Personalization]** 및 **[!UICONTROL 다변량 테스트]** 활동에서 선택기로 사용할 수 있습니다.

CSS 선택기를 사용할 시점과 고유한 ID를 사용할 시점에 대해서는 [시각적 경험 작성기 모범 사례 및 제한 사항](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md#vec-best-practices)을 참조하십시오.

## [!DNL Target]에서 요소에 대한 선택기를 생성하는 방법 {#generate-selector}

[!DNL Target]은(는) 간단한 알고리즘을 사용하여 선택기를 만듭니다. 생성 논리는 다음과 같습니다.

1. 요소에 ID가 있는 경우(예: `id="container"`) 요소에 대한 선택기는 `#container`입니다.

   예:

   ```html
   <div class="wrapper">
     <div id="container"> <!-- Selector is computed for this element -->
       <ul class="navigation">
         <li class="item active"> Home </li>
         <li class="item"> Men </li>
         <li class="item"> Women </li>
         <li class="item"> Kids </li>
       </ul>
     </div>
   </div>
   ```

1. 요소에 클래스 특성이 포함되어 있으면 [!DNL Target]은(는) 요소에 있는 모든 클래스의 첫 번째 클래스를 사용하려고 시도합니다.

   [!DNL Target]이(가) `<HTML>` 요소 또는 ID가 있는 요소를 찾을 때까지 상위 요소를 구문 분석하려고 합니다. 요소에 ID가 포함되어 있고 선택기가 하위 항목에서 계산될 때마다 이 요소의 ID는 선택기에 기여합니다.

   예:

   ```html
   <div class="wrapper">
     <div id="container"> <!-- id is present here. It contributes to selector -->
       <ul class="navigation">
         <li class="item active"> Home </li> <!-- Selector is computed for this element -->
         <li class="item"> Men </li>
         <li class="item"> Women </li>
         <li class="item"> Kids </li>
       </ul>
     </div>
   </div>
   ```

   이 예제에서 선택기는 `#container` > `ul.navigation:eq(0)` > `li.item:eq(0)`입니다(&quot; > &quot;는 바로 아래 하위를 나타냄).

   `eq`은(는) &quot;tagName=UL&quot;과(와) 첫 번째 클래스 `navigation`이(가) 있는 요소의 인덱스를 제공합니다. 따라서 `index`는 0입니다. 자세한 내용은 MDN의 [선택기](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_started/Selectors) 문서를 참조하십시오.

1. 요소에 클래스가 없는 경우 [!DNL Target]은(는) 요소에 `tagName`을(를) 사용하고 `<HTML>` 요소나 ID가 있는 요소가 발견될 때까지 상위 요소를 트래버스합니다.

   예:

   ```html
   <div class="wrapper">
     <div id="container"> <!-- id is present here. It contributes to selector -->
       <ul class="navigation">
         <li> Home </li>
         <li> Men </li>
         <li class="active"> Women </li>
         <li> Kids </li><!-- Selector is computed for this element -->
       </ul>
     </div>
   </div>
   ```

   선택기는 `#container` > `ul.navigation:eq(0)` > `li:nth-of-type(4)`입니다.

이 프로세스에서는

* CSS 선택기는 DOM에서 요소를 고유하게 식별하는 한 사용할 수 있습니다.
* 위의 접근 방식은 [!DNL Target]에서 사용하는 방식입니다. [!DNL Target]은(는) 이 접근 방식을 의무화하지 않습니다. 요소를 고유하게 식별하는 한 모든 선택기를 추가할 수 있습니다.
* 선택기에서 모든 속성을 사용할 수 있습니다. 이 문서에서는 클래스 이름만 예로 사용합니다.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-vec-selectors.md}}
