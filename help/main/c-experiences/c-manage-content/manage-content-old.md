---
keywords: 컨텐츠;자산;컨텐츠 관리;오퍼;자산 관리;선택 모드 들어가기;선택 모드
description: Adobe Target의 오퍼 라이브러리를 사용하여 코드 및 이미지 오퍼를 관리하는 방법을 알아봅니다.
title: 코드 및 이미지 오퍼를 관리하는 방법
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '471'
ht-degree: 16%
---
# 오퍼

코드 오퍼 및 이미지 오퍼 콘텐츠를 관리하려면 [!DNL Adobe Target]의 [!UICONTROL 오퍼] 라이브러리를 사용하세요.

1. 라이브러리를 열려면 **[!UICONTROL 오퍼]**&#x200B;를 클릭하십시오.

   이 라이브러리에는 [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) 및 API를 통해 설정한 오퍼가 있습니다. [!DNL Target Classic] 또는 기타 솔루션에서 만든 오퍼는 [!DNL Target Standard/Premium]에서 편집할 수 있습니다.

   [!UICONTROL 오퍼] 페이지의 오른쪽에는 유형별로 오퍼를 볼 수 있는 두 개의 탭([!UICONTROL 코드 오퍼] 및 [!UICONTROL 이미지 오퍼])이 있습니다.

   ![코드 오퍼 및 이미지 오퍼 탭을 표시하는 오퍼 페이지](/help/main/c-experiences/c-manage-content/assets/offers-page.png)

1. (선택 사항) 유형별로 오퍼를 필터링하려면 **[!UICONTROL 유형]** 드롭다운 목록을 클릭하십시오(HTML 오퍼, [경험 조각](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [리디렉션 오퍼](/help/main/c-experiences/c-manage-content/offer-redirect.md), [원격 오퍼](/help/main/c-experiences/c-manage-content/about-remote-offers.md), [JSON 오퍼](/help/main/c-experiences/c-manage-content/create-json-offer.md) 및 [폴더](/help/main/c-experiences/c-manage-content/create-content-folder.md)).

   ![offers_filter 이미지](assets/offers_filter.png)

1. (선택 사항) **[!UICONTROL Source]** 드롭다운 목록을 클릭하여 소스(Adobe Target, Adobe Target Classic 및 Adobe Experience Manager)별로 오퍼를 필터링합니다.

1. (선택 사항) [!UICONTROL 코드 오퍼] 탭에서 원하는 오퍼 또는 폴더로 마우스를 가져간 후 원하는 아이콘을 클릭하여 추가 작업을 수행합니다.

   ![코드 오퍼 옵션](assets/offer-picker-large.png)

   옵션은 다음과 같습니다.

   * 보기(자세한 내용은 아래 [오퍼 정의 보기](#section_6B059DD121434E6292CAB393507D010E)를 참조하십시오.)
   * 편집
   * 복사
   * 이동(예: 하나 이상의 항목을 폴더로 이동하려면 원하는 항목에 대한 **[!UICONTROL 이동]** 아이콘을 클릭하고 원하는 폴더를 클릭한 다음 **[!UICONTROL 삭제]**&#x200B;를 클릭합니다.)
   * 삭제

   사용 권한에 따라 일부 옵션의 아이콘이 표시되지 않을 수 있습니다. 예를 들어 [!UICONTROL 관찰자] 권한이 있는 사용자는 [!UICONTROL 복사] 옵션을 사용할 수 있는 권한이 없습니다.

   오퍼 및 폴더에서 수행할 수 있는 작업에 대한 자세한 내용은 [자산 라이브러리에서 콘텐츠 작업](/help/main/c-experiences/c-manage-content/assets-working.md)을 참조하세요.

1. (선택 사항) [!UICONTROL 이미지 오퍼] 탭에서 원하는 이미지 오퍼 또는 폴더로 마우스를 가져간 후 원하는 아이콘을 클릭하여 추가 작업을 수행합니다.

   ![이미지 오퍼 옵션](/help/main/c-experiences/c-manage-content/assets/image-offers-icons.png)

   옵션은 다음과 같습니다.

   * 선택
   * 다운로드
   * 속성 보기
   * 편집
   * 주석 달기
   * 복사

   오퍼 및 폴더에서 수행할 수 있는 작업에 대한 자세한 내용은 [자산 라이브러리에서 콘텐츠 작업](/help/main/c-experiences/c-manage-content/assets-working.md)을 참조하세요.

   >[!NOTE]
   >
   >이미지 오퍼는 [Enterprise 사용자 권한](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) 모델의 일부가 아닙니다.


## 오퍼 정의 보기 {#section_6B059DD121434E6292CAB393507D010E}

오퍼를 열지 않고 [!UICONTROL 오퍼] 라이브러리의 팝업 카드에서 오퍼 정의 세부 사항을 볼 수 있습니다.

예를 들어 HTML 오퍼에 대한 다음 오퍼 정의 카드는 정보 아이콘을 클릭하여 액세스할 수 있습니다.

![offer-card-html 이미지](assets/offer-card-html-new.png)

다음 정보를 사용할 수 있습니다.

* 이름
* 오퍼 ID
* 유형
* 마지막 수정 날짜

[!UICONTROL 전체 세부 정보 보기] 링크를 클릭하여 오퍼 콘텐츠와 코드 오퍼를 참조하는 활동을 봅니다. 오퍼를 편집할 때 이 방법으로 다른 활동에 영향을 주는 일을 피할 수 있습니다. 정보에는 [!UICONTROL 라이브 활동] 및 [!UICONTROL 비활성 활동]이 포함됩니다.

각 카드에 사용 가능한 정보는 오퍼 유형에 따라 다릅니다. HTML 오퍼, [경험 조각](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [리디렉션 오퍼](/help/main/c-experiences/c-manage-content/offer-redirect.md), [원격 오퍼](/help/main/c-experiences/c-manage-content/about-remote-offers.md) 또는 [JSON 오퍼](/help/main/c-experiences/c-manage-content/create-json-offer.md).

오퍼 세부 사항 기능은 이미지 오퍼에 적용되지 않습니다.

<!--

## Training video: The Content Repository ![Overview badge](/help/main/assets/overview.png)

This video includes information about managing offers.

* Connection between the [Experience Cloud Asset Library](https://experienceleague.adobe.com/docs/core-services/interface/assets/creative-cloud.html) and the Target Content Library 
* Custom HTML Offers 
* Custom HTML Offer in the [!UICONTROL Visual Experience Composer]

>[!VIDEO](https://video.tv.adobe.com/v/3507957?captions=kor)

-->
