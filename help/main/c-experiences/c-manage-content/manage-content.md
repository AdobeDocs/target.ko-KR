---
keywords: 컨텐츠;자산;컨텐츠 관리;오퍼;자산 관리;선택 모드 들어가기;선택 모드
description: '[!DNL Adobe Target]의 [!UICONTROL 오퍼] 라이브러리에서 코드 및 이미지 오퍼를 관리하는 방법을 알아봅니다.'
title: 오퍼 시작
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 5%
---
# 오퍼 시작 {#manage-offers}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]의 **[!UICONTROL 오퍼]** 라이브러리에서 코드 및 이미지 오퍼를 관리하는 방법을 알아봅니다. 오퍼를 검색하고 필터링하고 검색하며 빠른 작업을 수행합니다.

>[!ENDSHADEBOX]

**[!UICONTROL 오퍼]** 라이브러리를 표시하려면 [!DNL Target] UI 상단의 **[!UICONTROL 오퍼]** 탭을 클릭하십시오.

![오퍼 페이지](assets/offers-page-new.png)

**[!UICONTROL 오퍼]** 라이브러리에는 [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager]&#x200B;(AEM), [!DNL Adobe Mobile Services]&#x200B;(AMS) 및 API를 통해 설정된 오퍼가 있습니다. [!DNL Target Classic] 또는 기타 솔루션에서 만든 오퍼는 [!DNL Target Standard/Premium]에서 편집할 수 있습니다. [!DNL Adobe Target] API 또는 [!DNL Adobe Target] MCP 서버를 통해 만든 오퍼는 [!DNL Target] UI에서도 편집할 수 있습니다.

라이브러리는 스크린샷에 번호가 매겨진 다음 요소와 함께 모든 코드 및 이미지 오퍼에 대한 개요를 제공합니다.

1. **왼쪽 탐색 레일**: **[!UICONTROL 코드 오퍼]** 표시와 **[!UICONTROL 이미지 오퍼]** 사이를 전환합니다.
1. **[!UICONTROL 폴더 표시] / [!UICONTROL 폴더 숨기기]** 아이콘( ![필터 표시/필터 숨기기 아이콘](/help/main/assets/icons/RailLeft.svg) ): 오퍼 폴더 구조의 표시를 전환합니다. 자세한 내용은 [오퍼 폴더 만들기](/help/main/c-experiences/c-manage-content/create-content-folder.md)를 참조하십시오.
1. **[!UICONTROL 필터 표시]** 아이콘( ![필터 표시 아이콘](/help/main/assets/icons/Filter.svg) ): **[!UICONTROL 유형]**, **[!UICONTROL Source]** 및 **[!UICONTROL AEM 유형]**&#x200B;별 필터 오퍼입니다. 자세한 내용은 [오퍼 라이브러리 필터링](#filters)을 참조하십시오.
1. **필드 검색**: **[!UICONTROL 검색]** 필드에서 오퍼를 빠르게 찾거나 라이브러리에 표시되는 오퍼 수를 줄입니다. 검색에는 **[!UICONTROL 오퍼 이름]**, **[!UICONTROL AEM 경로]** 및 **[!UICONTROL AEM 태그]**&#x200B;가 포함됩니다. 검색 옵션은 세션 지속적입니다.
1. **[!UICONTROL 폴더 만들기]**: 코드 오퍼, 이미지 오퍼 및 하위 폴더 구조를 만드는 기타 폴더를 보관할 폴더를 만듭니다. 자세한 내용은 [오퍼 폴더 만들기](/help/main/c-experiences/c-manage-content/create-content-folder.md)를 참조하십시오.
1. **[!UICONTROL 오퍼 만들기]**: 오퍼를 만듭니다. 각 오퍼 유형에 대한 자세한 내용은 다음을 참조하십시오.

   * HTML 오퍼
   * [JSON 오퍼](/help/main/c-experiences/c-manage-content/create-json-offer.md)
   * [오퍼 리디렉션](/help/main/c-experiences/c-manage-content/offer-redirect.md)
   * [원격 오퍼](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **일괄 작업 확인란**( ![일괄 작업 아이콘](/help/main/assets/icons/Rectangle.svg) ): 일괄 작업을 수행할 모든 오퍼 또는 특정 오퍼를 선택합니다. 사용 가능한 작업은 권한 및 오퍼 상태에 따라 다릅니다. 자세한 내용은 [빠른 작업 수행](#quick-actions)을 참조하세요.
1. **[!UICONTROL 이름]**: 각 오퍼의 이름입니다. 테이블 헤더를 클릭하여 목록을 이름별로 오름차순 또는 내림차순으로 정렬합니다. 각 이름 옆에 두 개의 아이콘이 있습니다.

   * **[!UICONTROL 빠른 정보]** 아이콘( ![빠른 정보 아이콘](/help/main/assets/icons/InfoOutline.svg))은 팝업 카드에 오퍼에 대한 자세한 정보를 표시합니다.
   * **[!UICONTROL 추가 작업]** 아이콘( ![추가 작업 아이콘](/help/main/assets/icons/MoreSmallList.svg))은 권한 및 오퍼 상태에 따라 빠른 작업 **[!UICONTROL 편집]**, **[!UICONTROL 복사]**, **[!UICONTROL 삭제]** 및 **[!UICONTROL 이동]** 메뉴를 엽니다.

   자세한 내용은 [빠른 작업 수행](#quick-actions)을 참조하세요.

1. **[!UICONTROL 유형]**: 오퍼 유형: **[!UICONTROL HTML 오퍼]**, [[!UICONTROL 리디렉션 오퍼]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL 원격 오퍼]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) 및 [[!UICONTROL JSON 오퍼]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
1. **[!UICONTROL Source]**: 오퍼를 만든 위치: [!DNL Adobe Target], [!DNL Adobe Target Classic] 또는 [!DNL Adobe Experience Manager].
1. **[!UICONTROL 마지막 업데이트]**: 오퍼를 마지막으로 수정한 날짜 및 시간과 만든 사람입니다. 날짜별로 목록을 오름차순 또는 내림차순으로 정렬하려면 테이블 헤더를 클릭하십시오.

## 오퍼 라이브러리 필터링 {#filters}

**[!UICONTROL 필터 표시]** 아이콘(![오퍼 페이지의 필터 표시 아이콘](/help/main/assets/icons/Filter.svg))은 다음 범주의 오퍼를 필터링합니다.

* **[!UICONTROL 유형]**: **[!UICONTROL HTML 오퍼]**, [[!UICONTROL 리디렉션 오퍼]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL 원격 오퍼]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) 및 [[!UICONTROL JSON 오퍼]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
* **[!UICONTROL Source]**: [!DNL Adobe Target], [!DNL Adobe Target Classic] 및 [!DNL Adobe Experience Manager].
* **AEM 유형**: [콘텐츠 조각](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md) 및 [경험 조각](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md). 조각 유형에 대한 자세한 내용은 [AEM 경험 조각 및 콘텐츠 조각 개요](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)를 참조하십시오.

필터는 세션을 지속합니다.

## 빠른 작업 수행 {#quick-actions}

각 오퍼 옆에 있는 아이콘을 통해 빠른 작업을 사용할 수 있습니다.

### 빠른 정보 {#section_6B059DD121434E6292CAB393507D010E}

오퍼 이름 옆의 **[!UICONTROL 빠른 정보]** 아이콘( ![빠른 정보 아이콘](/help/main/assets/icons/InfoOutline.svg))은 오퍼를 열지 않고 팝업 카드에 오퍼의 정의를 표시합니다. 카드에 다음 정보가 표시되며 사용 가능한 옵션은 오퍼 유형(**[!UICONTROL HTML 오퍼]**, [[!UICONTROL JSON 오퍼]](/help/main/c-experiences/c-manage-content/create-json-offer.md), [[!UICONTROL 리디렉션 오퍼]](/help/main/c-experiences/c-manage-content/offer-redirect.md) 또는 [[!UICONTROL 원격 오퍼]](/help/main/c-experiences/c-manage-content/about-remote-offers.md))에 따라 다릅니다.

* **[!UICONTROL 이름]**
* **[!UICONTROL 오퍼 ID]**
* **[!UICONTROL 유형]**
* **[!UICONTROL 마지막 수정일]**

카드의 **[!UICONTROL 전체 세부 정보 보기]** 링크에 **[!UICONTROL 라이브 활동]** 및 **[!UICONTROL 비활성 활동]**&#x200B;을 포함하여 코드 오퍼와 이를 참조하는 활동의 특성이 표시됩니다. 이 정보는 오퍼를 편집할 때 다른 활동에 영향을 주지 않도록 합니다. 이미지 오퍼에는 적용되지 않습니다.

### 추가 작업

**[!UICONTROL 코드 오퍼]**&#x200B;와 **[!UICONTROL 이미지 오퍼]**&#x200B;에 사용할 수 있는 작업이 약간 다릅니다.

#### [!UICONTROL 코드 오퍼] 옵션

오퍼 이름 옆에 있는 **[!UICONTROL 추가 작업]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmallList.svg))은 빠른 작업 메뉴를 엽니다. 권한 및 오퍼 상태에 따라 다음 작업을 사용할 수 있습니다.

* **[!UICONTROL 편집]**
* **[!UICONTROL 복사]**
* **[!UICONTROL 삭제]**
* **[!UICONTROL 이동]**: 하나 이상의 항목을 폴더로 이동하려면 항목 옆에 있는 **[!UICONTROL 이동]**&#x200B;을 클릭하고 폴더를 클릭한 다음 **[!UICONTROL 이동]**&#x200B;을 클릭합니다.

권한은 어떤 옵션이 표시될지 결정합니다. 예를 들어 **[!UICONTROL 관찰자]** 권한이 있는 사용자는 **[!UICONTROL 복사]** 옵션을 사용할 수 있는 권한이 없습니다.

오퍼 및 폴더에 사용할 수 있는 작업에 대한 자세한 내용은 [라이브러리에서 콘텐츠 작업](/help/main/c-experiences/c-manage-content/assets-working.md)을 참조하세요.

#### [!UICONTROL 이미지 오퍼] 옵션

**[!UICONTROL 이미지 오퍼]** 탭에서 이미지 오퍼 또는 폴더를 마우스로 가리킨 다음 작업의 아이콘을 클릭합니다. 다음 옵션을 사용할 수 있습니다.

* **[!UICONTROL 선택]**
* **[!UICONTROL 다운로드]**
* **[!UICONTROL 속성 보기]**
* **[!UICONTROL 추가 작업]**
* **[!UICONTROL 편집]**
* **[!UICONTROL 주석]**
* **[!UICONTROL 복사]**

오퍼 및 폴더에 사용할 수 있는 작업에 대한 자세한 내용은 [라이브러리에서 콘텐츠 작업](/help/main/c-experiences/c-manage-content/assets-working.md)을 참조하세요.

>[!NOTE]
>
>이미지 오퍼는 [Enterprise 사용자 권한](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) 모델의 일부가 아닙니다.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-manage-content.md}}
