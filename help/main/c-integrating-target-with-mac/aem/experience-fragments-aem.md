---
keywords: 경험;json;aem;adobe experience manager;adobe target에 내보내기;경험 조각;조각;XF
description: '[!DNL Adobe Target] 활동에서 [!DNL Adobe Experience Manager] [!UICONTROL 경험 조각]을(를) 사용하는 방법을 알아봅니다.'
title: AEM [!UICONTROL 경험 조각]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# AEM [!UICONTROL 경험 조각] {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Experience Manager]&#x200B;(AEM) **[!UICONTROL 경험 조각]**&#x200B;을 설정하는 방법과 [!DNL Target] 활동에서 사용하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Experience Manager]&#x200B;(AEM)에서 만든 **[!UICONTROL 경험 조각]**(XF)을 [!DNL Target] 활동에서 사용하여 최적화 및 개인화를 지원할 수 있습니다.

**[!UICONTROL 경험 조각]** 및 **[!UICONTROL 콘텐츠 조각]**&#x200B;을 지원하는 활동 유형 및 작성기에 대한 자세한 내용과 두 조각 유형에 대한 자세한 내용은 [AEM 경험 조각 및 콘텐츠 조각 개요](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability)를 참조하십시오.

## 요구 사항 {#requirements}

이 기능을 사용하려면 [!DNL Adobe Experience Manager]&#x200B;(AEM) 고객 계정이 필요합니다. **[!UICONTROL 경험 조각]** 기능을 [!DNL Target] 내에 구축해야 하며 [!DNL AEM] as a Cloud Service 또는 [!DNL AEM] 6.5 이상 버전을 사용해야 합니다. 계정 담당자는 이 기능을 사용하기 위해 다음 요구 사항이 충족되었는지 확인할 수 있습니다.

| 제품 | 요구 사항 |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Service 또는 [!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | [!DNL Adobe Target Standard] 또는 [!DNL Adobe Target Premium] 계정 |

통합을 활성화하고 인증 세부 정보를 가져오려면 [Adobe Target 고객 지원 센터](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)에 문의하십시오.

## [!DNL AEM]에서 [!UICONTROL 경험 조각] 설정 {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

[!DNL Target]에서 [!DNL AEM] **[!UICONTROL 경험 조각]**&#x200B;을(를) 사용하려면 다음 단계를 수행해야 합니다.

### 1단계: [!DNL AEM]을 [!DNL Target]과 통합

통합은 다음 설명서에 설명되어 있습니다.

| 버전 | 설명서 |
|---|---|
| [!DNL AEM] as a Cloud Service | [Adobe Target과 통합](https://experienceleague.adobe.com/ko/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | [Adobe I/O을 사용하여 Adobe Target과 통합](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=ko){target=_blank} |
| [!DNL AEM] 6.5 | [Adobe Analytics 및 Adobe Target 선택](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=ko){target=_blank} |

### 2단계: 경험 조각 만들기

[!DNL AEM]에 **[!UICONTROL 경험 조각]**&#x200B;을(를) 만듭니다. 자세한 내용은 다음 설명서를 참조하십시오.

| 버전 | 설명서 |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL 경험 조각]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=ko){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL 경험 조각]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=ko){target=_blank} |

### 3단계: [!DNL Target]과(와) [!UICONTROL 경험 조각]을(를) 공유하도록 [!DNL AEM] 구성

다음 단계에서는 조직의 누군가가 [!DNL Adobe Target] 구성을 만들었다고 가정합니다.

1. [!DNL AEM] 내에서 원하는 **[!UICONTROL 경험 조각]** 또는 포함된 폴더를 선택한 다음 **[!UICONTROL 속성]**&#x200B;을 클릭합니다.

1. **[!UICONTROL 클라우드 서비스]** 탭을 클릭한 다음 **[!UICONTROL Cloud Service 구성]** 드롭다운 목록에서 **[!UICONTROL Adobe Target]**&#x200B;을(를) 선택합니다.

1. **[!UICONTROL 저장 및 닫기]**&#x200B;를 클릭합니다.

### 4단계: [!UICONTROL 경험 조각]을(를) 게시하고 [!DNL Target]&#x200B;(으)로 내보내기

단계별 지침은 [!DNL AEM] 버전에 따라 다릅니다.

| 버전 | 설명서 |
|---|---|
| [!DNL AEM] as a Cloud Service | [Adobe Target으로 [!UICONTROL 경험 조각] 내보내기](https://experienceleague.adobe.com/ko/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [경험 조각을 Target으로 내보내기](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=ko){target=_blank} |

## [!DNL Target] 활동에서 [!UICONTROL 경험 조각] 사용 {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

이전 작업이 수행되면 [!DNL Target]의 **[!UICONTROL 오퍼]** 페이지에 **[!UICONTROL 경험 조각]**&#x200B;이 표시됩니다.

### 가져오기 동작 {#import-behavior}

다음 항목에서는 **[!UICONTROL 경험 조각]**&#x200B;을(를) [!DNL Target]&#x200B;(으)로 가져오는 방법을 설명합니다.

* [!DNL Target]은(는) 현재 10분마다 가져올 **[!UICONTROL 경험 조각]**&#x200B;을(를) 찾습니다. 가져온 **[!UICONTROL 경험 조각]**&#x200B;은(는) [!DNL Target]에서 10분 이내에 사용할 수 있어야 하지만, 이 기간은 앞으로 더 짧아질 것입니다.
* **[!UICONTROL 경험 조각]**&#x200B;을(를) [!DNL Target]&#x200B;(으)로 HTML 또는 JSON 오퍼로 가져옵니다. **[!UICONTROL 경험 조각]**&#x200B;의 &quot;기본&quot; 버전이 [!DNL AEM]에 남아 있습니다. [!DNL Target]에서 **[!UICONTROL 경험 조각]**&#x200B;을(를) 편집할 수 없습니다.
* [!DNL Adobe Developer]을(를) 사용하여 **[!UICONTROL 경험 조각]**&#x200B;을(를) 만들 수 없습니다. 위에서 설명한 대로 AEM을 사용하여 **[!UICONTROL 경험 조각]**&#x200B;을 만듭니다.
* **[!UICONTROL 경험 조각]**&#x200B;이(가) AEM에서 업데이트된 경우 [!DNL Target]에서 최신 변경 사항을 사용할 수 있도록 [!DNL Target]에 다시 게시하고 내보내야 합니다.

### Target에서 경험 조각 보기 {#view-fragments}

오퍼 목록은 **[!UICONTROL HTML XF]** 및 **[!UICONTROL JSON XF]**&#x200B;에서 필터링 및 검색하여 [!DNL Target]에 내보낸 **[!UICONTROL 경험 조각]** 유형을 구분할 수 있습니다.

![경험 조각 유형별 필터링: Target UI의 HTML 또는 JSON](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

**[!UICONTROL 경험 조각]**&#x200B;에 대한 추가 정보를 보려면 목록에서 해당 조각을 마우스로 가리킨 다음 **[!UICONTROL 보기]** 아이콘 ![정보 아이콘](/help/main/assets/icons/InfoOutline.svg)을 클릭하세요. 정보에는 **[!UICONTROL 이름]**, **[!UICONTROL 유형]**, **[!UICONTROL 오퍼 ID]**, **[!UICONTROL 오퍼 경로]** 및 마지막 수정 사항이 포함되어 있습니다. 이 오퍼를 참조하는 활동을 보려면 **[!UICONTROL 전체 세부 정보 보기]**&#x200B;를 클릭하십시오.

![경험 조각 정보 팝업](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### 활동에서 경험 조각 사용 {#consume-fragments}

**[!UICONTROL 경험 조각]**&#x200B;은(는) [시각적 경험 작성기](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)(VEC) 및 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)를 사용하여 [!DNL Target] 활동에서 사용할 수 있습니다.

>[!TIP]
>
>**[!UICONTROL 경험 조각]**&#x200B;에서 인공 지능, 머신 러닝 및 권장 사항 사용:
>
>* [!DNL Target] AI 및 ML 기능을 완전히 사용하려면 활동을 만드는 동안 [자동 할당](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) 또는 [자동 타겟](/help/main/c-activities/auto-target/auto-target-to-optimize.md)을(를) 선택하십시오.
>
>* **[!UICONTROL 경험 조각]**&#x200B;은(는) [!DNL Recommendations] 활동에서 지원되지 않습니다. 그러나 권장 사항에 **[!UICONTROL 경험 조각]**&#x200B;을(를) 사용하려면 **[!UICONTROL A/B 테스트]** 활동(**[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]** 포함) 또는 **[!UICONTROL 경험 타깃팅]**(XT) 활동을 만들고 [오퍼로 권장 사항을 포함](/help/main/c-recommendations/recommendations-as-an-offer.md)하십시오.

#### VEC를 사용하여 경험 조각 사용 {#consume-vec}

1. [!DNL Target]에서 [시각적 경험 작성기](/help/main/c-experiences/experiences.md#experiences-overview)에서 경험을 만들거나 편집하는 동안 페이지에서 [!DNL AEM] 콘텐츠를 삽입할 위치를 클릭한 다음 **[!UICONTROL 콘텐츠 바꾸기]** > **[!UICONTROL 경험 조각]**&#x200B;을 클릭하여 **[!UICONTROL 경험 조각]** 대화 상자를 표시합니다.

   **[!UICONTROL 경험 조각]** 대화 상자에는 이제 [!DNL Target] 내에서 기본적으로 사용할 수 있는 [!DNL AEM]에서 만들어진 콘텐츠가 표시됩니다.

   >[!NOTE]
   >
   >**[!UICONTROL 콘텐츠 바꾸기]** 옵션은 이미지에 사용할 수 없습니다. 이미지에 이 옵션을 사용하려면 원하는 이미지가 들어 있는 컨테이너 요소를 클릭합니다.

   ![experience_fragment_list 이미지](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. 원하는 **[!UICONTROL 경험 조각]**&#x200B;을 선택한 다음 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.

1. 활동 구성을 완료합니다. 구성은 활동 유형에 따라 다릅니다.

   | 활동 유형 | 설명서 |
   |---|---|
   | **[!UICONTROL A/B 테스트]** | [A/B 테스트 만들기](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL 자동 할당]** | [자동 할당](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL 자동 타깃팅]** | [자동 타깃팅](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]** (AP) | [Automated Personalization 활동 만들기](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL 경험 타기팅]** (XT) | [경험 타깃팅 활동 만들기](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **[!UICONTROL A/B 테스트]** 또는 **[!UICONTROL XT]** 활동의 **권장 사항** | [오퍼로서의 Recommendations](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>[!DNL Target]에서 JSON으로 내보낸 **[!UICONTROL 경험 조각]**&#x200B;은(는) VEC를 사용하여 만든 활동에서 사용할 수 없습니다. VEC 기반 활동에서는 HTML **[!UICONTROL 경험 조각]**&#x200B;만 지원됩니다. JSON **[!UICONTROL 경험 조각]**&#x200B;을 사용하려면 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)를 사용하여 만든 활동에서 사용하십시오.

#### 양식 기반 경험 작성기를 사용하여 경험 조각 사용 {#consume-fbec}

1. [!DNL Target]에서 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md#form-experience-composer)에서 경험을 만들거나 편집하는 동안 페이지에서 [!DNL AEM] 콘텐츠를 삽입할 위치를 선택하고 **[!UICONTROL 더 자세히]** 아이콘(![더 자세히 아이콘](/help/main/assets/icons/MoreSmall.svg))을 클릭한 다음 **[!UICONTROL 경험 조각 변경]**&#x200B;을 선택하여 **[!UICONTROL 경험 조각 변경]** 대화 상자를 표시합니다.

   ![experience_fragment_list 이미지](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   **[!UICONTROL 경험 조각]** 대화 상자에는 이제 [!DNL Target] 내에서 기본적으로 사용할 수 있는 [!DNL AEM]에서 만들어진 콘텐츠가 표시됩니다.

1. 원하는 **[!UICONTROL 경험 조각]**&#x200B;을 선택한 다음 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.

1. 활동 구성을 완료합니다.

## [!DNL Target]&#x200B;(으)로 내보낸 [!UICONTROL 경험 조각]에서 clientlibs 및 외부 HTML 제거 {#remove-clientlibs}

AEM에서 제공한 페이지에서 **[!UICONTROL 경험 조각]** 오퍼를 [!DNL Target]과(와) 함께 사용하면 타깃팅된 페이지에 필요한 클라이언트 라이브러리가 이미 포함되어 있습니다. 오퍼에 불필요한 HTML 요소도 필요하지 않습니다.

경우에 따라 전체 HTML 페이지가 **[!UICONTROL 경험 조각]**&#x200B;을 래핑하여 문제가 발생합니다. **[!UICONTROL 경험 조각]**&#x200B;이(가) HTML, HEAD, BODY 등을 포함하는 전체 HTML 페이지가 아닌 HTML의 작은 부분인지 확인하십시오.

자세한 내용은 Target으로 내보낸 [AEM 6.5: [!UICONTROL 경험 조각에서 clientlib 제거]](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}를 참조하십시오.

## 교육 비디오: [!DNL Adobe Target]에서 AEM [!UICONTROL 경험 조각] 사용 {#training-video}

다음 비디오는 **[!UICONTROL 경험 조각]**&#x200B;을 설정하고 사용하는 방법을 보여 줍니다.

>[!VIDEO](https://video.tv.adobe.com/v/34816?captions=kor)

>[!NOTE]
>
>4:54에 설명된 [!DNL AEM] 딥링크 기능이 제거되었습니다.

자세한 내용은 [Adobe Target에서 [!UICONTROL 경험 조각] 사용](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=ko)을 참조하세요.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
