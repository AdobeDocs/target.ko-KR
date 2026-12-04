---
keywords: 경험;json;aem;adobe experience manager;adobe target으로 내보내기;콘텐츠 조각;조각;CF;cf;headless;개인화;실험
description: '[!DNL Adobe Target] 활동에서 [!DNL Adobe Experience Manager] [!UICONTROL 콘텐츠 조각]을(를) 사용하는 방법을 알아봅니다.'
title: AEM [!UICONTROL 콘텐츠 조각]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 13%
---
# AEM [!UICONTROL 콘텐츠 조각] {#aem-content-fragments}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Experience Manager]&#x200B;(AEM) **[!UICONTROL 콘텐츠 조각]**&#x200B;을 설정하는 방법과 [!DNL Target] 활동에서 사용하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Experience Manager]&#x200B;(AEM)에서 만든 **[!UICONTROL 콘텐츠 조각]**(CF)을 [!DNL Target] 활동에서 사용하여 Headless 개인화 및 실험을 지원할 수 있습니다.

**[!UICONTROL 경험 조각]** 및 **[!UICONTROL 콘텐츠 조각]**&#x200B;을 지원하는 활동 유형 및 작성기에 대한 자세한 내용과 두 조각 유형에 대한 자세한 내용은 [AEM 경험 조각 및 콘텐츠 조각 개요](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability)를 참조하십시오.

## 요구 사항 {#requirements}

이 기능을 사용하려면 [!DNL Adobe Experience Manager as a Cloud Service] 고객 계정이 필요하므로 [[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=ko){target=_blank}을(를) 사용해야 합니다. 계정 담당자는 이 기능을 사용하기 위한 요구 사항이 충족되었는지 확인하는 데 도움이 될 수 있습니다.

통합을 활성화하고 인증 세부 정보를 가져오려면 [Adobe Target 고객 지원 센터](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)에 문의하십시오.

## [!DNL AEM]에서 [!UICONTROL 콘텐츠 조각] 설정 {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

[!DNL Target] 활동에서 사용할 **[!UICONTROL 콘텐츠 조각]**&#x200B;을(를) 내보내려면 [!DNL AEM]에서 몇 가지 사전 단계를 수행해야 합니다. 다음 설명서에서는 이러한 기능에 대해 설명합니다.

| 작업 | 설명서 |
|---|---|
| [!DNL Target]&#x200B;(으)로 **[!UICONTROL 콘텐츠 조각]** 내보내기 | [Adobe Target으로 콘텐츠 조각 내보내기](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=ko){target=_blank} |
| **[!UICONTROL 콘텐츠 조각]** 디자인, 만들기, 조정 및 게시 | [[!UICONTROL 콘텐츠 조각]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=ko){target=_blank} 및 [콘텐츠 조각을 사용하여 작업](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html?lang=ko){target=_blank} |

## [!DNL Target] 활동에서 [!UICONTROL 콘텐츠 조각] 사용 {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

이전 작업이 수행되면 **[!UICONTROL 콘텐츠 조각]**&#x200B;이(가) [!DNL Target]의 **[!UICONTROL 오퍼]** 페이지에 표시됩니다.

### 가져오기 동작 {#import-behavior}

다음 항목에서는 **[!UICONTROL 콘텐츠 조각]**&#x200B;을(를) [!DNL Target]&#x200B;(으)로 가져오는 방법을 설명합니다.

* [!DNL Target]은(는) 현재 10분마다 가져올 **[!UICONTROL 콘텐츠 조각]**&#x200B;을(를) 찾습니다. 가져온 **[!UICONTROL 콘텐츠 조각]**&#x200B;은(는) [!DNL Target]에서 10분 이내에 사용할 수 있어야 하지만, 이 기간은 앞으로 더 짧아질 것입니다.
* **[!UICONTROL 콘텐츠 조각]**&#x200B;을(를) JSON 오퍼로 [!DNL Target]에 가져왔습니다. **[!UICONTROL 콘텐츠 조각]**&#x200B;의 &quot;기본&quot; 버전이 [!DNL AEM]에 남아 있습니다. [!DNL Target]에서 **[!UICONTROL 콘텐츠 조각]**&#x200B;을(를) 편집할 수 없습니다.
* [!DNL Adobe I/O]을(를) 사용하여 **[!UICONTROL 콘텐츠 조각]**&#x200B;을(를) 만들 수 없습니다. 위에서 설명한 대로 AEM을 사용하여 **[!UICONTROL 콘텐츠 조각]**&#x200B;을 만듭니다.
* **[!UICONTROL 콘텐츠 조각]**&#x200B;이(가) AEM에서 업데이트된 경우 [!DNL Target]이(가) 최신 변경 내용을 사용할 수 있도록 게시하고 [!DNL Target]&#x200B;(으)로 다시 내보내야 합니다.

### Target에서 컨텐츠 조각 보기 {#view-fragments}

오퍼 목록은 **[!UICONTROL HTML XF]**, **[!UICONTROL JSON XF]** 및 **[!UICONTROL 콘텐츠 조각]**&#x200B;에서 필터링 및 검색하여 [!DNL Target]에 내보내지는 다른 오퍼 형식을 구분할 수 있습니다.

![콘텐츠 조각 유형별 필터링: Target UI의 HTML 또는 JSON](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

**[!UICONTROL 콘텐츠 조각]**&#x200B;에 대한 추가 정보를 보려면 목록에서 해당 조각을 마우스로 가리킨 다음 **[!UICONTROL 보기]** 아이콘 ![정보 아이콘](/help/main/assets/icons/InfoOutline.svg)을 클릭하세요. 정보에는 **[!UICONTROL 이름]**, **[!UICONTROL 유형]**, **[!UICONTROL 오퍼 ID]**, **[!UICONTROL 오퍼 경로]** 및 마지막 수정 사항이 포함되어 있습니다. 이 오퍼를 참조하는 활동을 보려면 **[!UICONTROL 전체 세부 정보 보기]**&#x200B;를 클릭하십시오.

### 활동에서 콘텐츠 조각 사용 {#consume-fragments}

**[!UICONTROL 콘텐츠 조각]**&#x200B;은(는) [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)만 사용하여 [!DNL Target] 활동에서 사용할 수 있습니다. **[!UICONTROL 콘텐츠 조각]**&#x200B;이(가) [!DNL Target]에서 JSON으로 내보내지고 [VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)을(를) 사용하여 만든 활동에서 사용할 수 없으므로 *VEC(시각적 경험 작성기&#x200B;**)를 사용하여 [!DNL Target] 활동에서**&#x200B;사용할 수 없습니다*.

>[!TIP]
>
>**[!UICONTROL 콘텐츠 조각]**&#x200B;에서 인공 지능, 머신 러닝 및 권장 사항 사용:
>
>* [!DNL Target] AI 및 ML 기능을 완전히 사용하려면 **[!UICONTROL A/B 테스트]** 활동을 만드는 동안 [자동 할당](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) 또는 [자동 타겟](/help/main/c-activities/auto-target/auto-target-to-optimize.md)을(를) 선택하십시오.
>
>* **[!UICONTROL 콘텐츠 조각]**&#x200B;은(는) [!DNL Recommendations] 활동에서 지원되지 않습니다. 그러나 권장 사항에 **[!UICONTROL 콘텐츠 조각]**&#x200B;을(를) 사용하려면 **[!UICONTROL A/B 테스트]** 활동(**[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]** 포함) 또는 **[!UICONTROL 경험 타깃팅]**(XT) 활동을 만들고 [오퍼로 권장 사항을 포함](/help/main/c-recommendations/recommendations-as-an-offer.md)하십시오.

다음 단계에서는 **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;의 경험에 **[!UICONTROL 콘텐츠 조각]**&#x200B;을 삽입합니다.

1. [!DNL Target]에서 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md#form-experience-composer)에서 경험을 만들거나 편집하는 동안 페이지에서 [!DNL AEM] 콘텐츠를 삽입할 위치를 선택한 다음 **[!UICONTROL 콘텐츠 조각 변경]**&#x200B;을 선택하여 **[!UICONTROL 콘텐츠 조각 변경]** 목록을 표시합니다.

   **[!UICONTROL 콘텐츠 조각]** 목록에는 이제 [!DNL Target] 내에서 기본적으로 사용할 수 있는 [!DNL AEM]에서 만들어진 콘텐츠가 표시됩니다.

1. 원하는 **[!UICONTROL 콘텐츠 조각]**&#x200B;을 선택한 다음 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

1. 활동 구성을 완료합니다.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
