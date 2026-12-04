---
keywords: 다중 페이지;여정 테스트;다중 페이지 활동
description: Adobe [!DNL Target]에서 다중 페이지 활동을 만드는 방법에 대해 알아봅니다. 이를 통해 각 페이지별로 다른 디자인을 사용하여 여러 페이지에 걸쳐 스토리를 만들 수 있습니다.
title: 다중 페이지 활동을 만들려면 어떻게 해야 합니까?
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: d000cc73-4729-4ce0-ab30-756dd3ca8545
TQID: 'https://experienceleague.adobe.com/ZFqgbNp-sLF-ahG-uXKvWY0XPcxO0oZScGkpNX8hDHY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '374'
ht-degree: 13%
---
# 다중 페이지 활동 {#multipage-activity}

>[!BEGINSHADEBOX]

**이 페이지에서:** 다중 페이지 활동을 사용하여 각 페이지별 디자인을 사용하여 여러 페이지에 걸쳐 스토리를 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]의 다중 페이지 활동은 각 페이지별 디자인을 사용하여 여러 페이지에 걸쳐 스토리를 만듭니다.

예를 들어 일정 금액 이상의 구매 시 무료 배송에 대한 오퍼를 테스트할 수 있습니다. 오퍼는 랜딩 페이지, 카테고리 페이지 및 특정 제품 페이지에 나타날 수 있으며, 각 페이지 유형에서 크기는 다르고 위치는 다릅니다. 눈에 띄는 오퍼를 홈 페이지에 표시한 다음, 다른 관련 페이지에서 더 작은 오퍼로 보강할 수 있습니다.

다중 페이지 활동은 데스크탑 사이트와 비응답형 모바일 사이트에 대해 서로 다른 레이아웃을 정의할 수도 있습니다. 사이트에 [!DNL `www.mysite.com`] 대신 [!DNL m.mysite.com]과(와) 같은 별도의 모바일 사이트가 있는 경우 다중 페이지 활동을 만들고 [!DNL m.mysite.com]을(를) 별도의 페이지로 추가한 다음, 모바일 편집을 적용하여 동일한 경험에서 데스크탑 버전과 모바일 버전을 적절하게 변경합니다. 응답형 모바일 사이트의 경우 [모바일 경험 편집](/help/main/c-experiences/c-visual-experience-composer/mobile-viewports.md)을 사용하십시오.

>[!NOTE]
>
>다중 페이지 활동은 동일한 오퍼가 여러 페이지에서 다른 모양을 갖는 활동용으로 디자인되었습니다. 오퍼가 모든 페이지에 동일하게 표시된다면 [템플릿 테스트](/help/main/c-experiences/c-visual-experience-composer/temtest.md#similar-pages)가 더 효율적입니다.

다중 페이지 테스트에서 각 페이지에 대해 템플릿 규칙을 지정할 수 있습니다. 예를 들어, 다중 페이지 테스트의 범주 페이지에 템플릿 규칙을 적용하여 홈 페이지와 모든 범주 페이지에서 다중 페이지 테스트를 실행할 수 있습니다. [유사한 페이지에 동일한 경험 포함](/help/main/c-experiences/c-visual-experience-composer/temtest.md#similar-pages)을 참조하십시오.

## 활동에 페이지 추가 {#add-pages}

활동에 추가된 각 페이지에는 오퍼의 자체 디자인이 있을 수 있습니다.

1. **[!UICONTROL 구성]** 아이콘(![구성 아이콘](/help/main/assets/icons/Setting.svg))을 클릭합니다.

1. **[!UICONTROL 추가 페이지 추가]**&#x200B;를 클릭합니다.

   **[!UICONTROL 페이지]** 창이 화면 왼쪽에 표시됩니다.

   ![구성 아이콘](assets/vec_edit_4.png)

1. 페이지를 지정하고 기본 페이지를 설정합니다.

   **[!UICONTROL 페이지 추가]**( ![아이콘 추가](/help/main/assets/icons/Add.svg) )를 클릭하여 페이지를 추가하고 페이지 이름과 URL을 지정한 다음 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

1. **[!UICONTROL 시각적 경험 작성기]**&#x200B;를 사용하여 오퍼가 각 페이지에서 표시되는 방식을 디자인할 수 있습니다.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-multipage-activity.md}}
