---
keywords: 브라우저 선택 사항;유형;브라우저 유형;브라우저 언어;언어;버전;브라우저 버전
description: '[!DNL Adobe Target]에서 페이지를 방문할 때 특정 브라우저나 특정 브라우저 옵션을 사용하는 타겟 사용자에 대한 대상을 만드는 방법을 알아봅니다.'
title: 브라우저 유형에 따라 방문자를 타깃팅할 수 있습니까?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8f73984fe921e25296d5b7d30f186936c127a3ea
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 21%
---
# [!UICONTROL 브라우저] {#browser}

>[!BEGINSHADEBOX]

**이 페이지에서:** 사용자가 사용하는 브라우저, 언어 또는 버전, iPad 및 iPhone 특성을 업데이트하는 방법을 기준으로 대상의 방문자를 타깃팅하거나 제외하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

대상 빌더의 [!UICONTROL 브라우저] 범주는 페이지를 방문할 때 특정 브라우저나 특정 브라우저 옵션을 사용하는 사용자를 타깃팅합니다. 다음 브라우저를 타깃팅할 수 있습니다.

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Opera]**
* [!DNL iPad]
* [!DNL iPhone]

## 브라우저를 타깃팅하는 방법 선택 {#how-to-target}

브라우저를 타깃팅하는 방법에는 두 가지가 있습니다.

### 사전 빌드된 대상 {#pre-built-audience}

사전 빌드된 대상을 사용하여 특정 브라우저를 사용하여 사이트를 방문하는 방문자만 타겟팅합니다. 예를 들어 [!DNL Chrome] 확장의 경우 [!DNL Chrome]명의 사용자만 대상으로 지정합니다.

활동을 설정할 때 드롭다운 목록에서 브라우저를 선택합니다. 이 선택 사항은 활동을 지정된 브라우저를 사용하는 방문자에게만 타깃팅합니다.

![Chrome 사용자 타깃팅](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### 사용자 지정된 브라우저 대상 규칙 {#customized-rule}

사용자 지정된 대상은 여러 브라우저를 타깃팅하거나 특정 브라우저, 브라우저 버전 또는 브라우저 언어에 대한 규칙 또는 제외를 설정합니다. 이 기능은 브라우저 속성을 기반으로 활동을 타깃팅할 때 상당한 유연성을 제공합니다.

1. [!DNL Target] 인터페이스에서 **[!UICONTROL 대상]** > **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.

1. 대상자의 이름을 지정하고 선택적 설명을 추가합니다.

1. **[!UICONTROL 브라우저]**&#x200B;를 대상 빌더 창으로 끌어서 놓습니다.

   ![규칙 > 브라우저](assets/target_browser.png)

1. **[!UICONTROL 선택]**&#x200B;을 클릭한 후 다음 옵션 중 하나를 선택합니다. 자세한 내용은 [브라우저 옵션](#browser-options)을 참조하세요.

   * **유형:** 특정 브라우저를 타깃팅하거나 제외합니다.
   * **언어:** 특정 언어를 사용하도록 설정된 특정 브라우저를 타깃팅하거나 제외합니다.
   * **버전:** 특정 브라우저 버전을 타깃팅하거나 제외합니다.

1. (선택 사항) 대상에 대한 추가 규칙을 설정합니다.

1. **[!UICONTROL 완료를 클릭합니다]**.

다음 예제는 버전 91 또는 92에서 [!DNL Microsoft Edge]명의 사용자를 포함하는 대상을 보여줍니다.

![Target Edge 91 또는 92](assets/target_edge.png)

## 브라우저 옵션 {#browser-options}

브라우저 유형, 언어 또는 버전을 기반으로 활동 참여자를 타깃팅하거나 제외합니다. 여러 선택 사항은 OR로 연결됩니다.

| 옵션 | 사용 대상 | 연산자 |
| --- | --- | --- |
| **[!UICONTROL 유형]** | 특정 브라우저를 타깃팅하거나 제외합니다. 브라우저를 하나 이상 선택하십시오. | **[!UICONTROL 같음]**&#x200B;은(는) 선택한 브라우저를 대상으로 합니다. **[!UICONTROL 같지 않음]**&#x200B;은(는) 선택한 브라우저를 제외합니다. |
| **[!UICONTROL 언어]** | 특정 언어를 사용하도록 설정된 특정 브라우저를 타깃팅하거나 제외합니다. 언어를 하나 이상 선택하십시오. | **[!UICONTROL 같음]**&#x200B;은(는) 선택한 브라우저 언어를 대상으로 합니다. **[!UICONTROL 같지 않음]**&#x200B;에서 선택한 브라우저 언어를 제외합니다. |
| **[!UICONTROL 버전]** | 특정 브라우저 버전을 타깃팅하거나 제외합니다. | **[!UICONTROL 같음]**, **[!UICONTROL 다음과 같지 않음]**, **[!UICONTROL 다음보다 큼]**, **[!UICONTROL 다음보다 크거나 같음]**, **[!UICONTROL 다음보다 작음]** 및 **[!UICONTROL 다음보다 작거나 같음]** |

### 언어 {#language}

예를 들어 오퍼가 영어로만 제공되는 경우 해당 언어가 영어로 설정된 브라우저를 타깃팅합니다. 또는 페이지가 더블바이트를 사용하지 않는 경우 동아시아 언어로 설정된 브라우저를 제외합니다.

브라우저 언어를 포함하거나 제외하면 언어가 위치보다 중요한 경우 지역을 기반으로 타깃팅하는 것보다 더 정확한 방문자 타깃팅을 수행할 수 있습니다. 예를 들어 영어로 작성된 문서를 제공하려면 영어를 사용하는 국가를 대상으로 하거나 영어로 설정된 브라우저를 대상으로 합니다. 브라우저에 타깃팅하면 영어가 기본 언어가 아닌 국가에 있는 영어 사용자가 문서를 사용할 수 있게 됩니다.

영어, 프랑스어, 독일어, 일본어, 한국어, 포르투갈어, 러시아어, 스페인어 및 중국어 번체 등의 브라우저 언어를 타깃팅하거나 제외할 수 있습니다.

### 버전 {#version}

예를 들어, 페이지가 [!DNL Internet Explorer] 버전 11 이전 버전에서 올바르게 표시되지 않으면 해당 버전을 제외하는 대상을 만듭니다. 브라우저 유형이 [!DNL Internet Explorer]인 규칙을 설정하고 버전이 11보다 작거나 같은 두 번째 규칙을 추가합니다.

텍스트 필드에는 주 버전만 입력할 수 있습니다. 지정된 버전은 해당 릴리스의 모든 부 버전이 포함되어 있습니다. 예를 들어 버전 10이 지정된 경우 버전 10.1의 방문자도 포함됩니다.

### [!DNL Target] UI를 사용하여 만든 대상자 {#ui}

다음 설정을 앞으로 사용할 수 있습니다.

* **브라우저 일치 항목[!DNL Apple]**: **[!UICONTROL 모바일]** > **[!UICONTROL 장치 공급업체]** **[!UICONTROL 일치 항목]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **브라우저가 태블릿과 일치함**: **[!UICONTROL 모바일]** > **[!UICONTROL 태블릿임]** > **[!UICONTROL 참]**

  ![모바일이 태블릿입니다](/help/main/r-release-notes/assets/is-tablet.png)

* **브라우저가 iPad과 일치함**: **[!UICONTROL 모바일]** > **[!UICONTROL 장치 마케팅 이름]** **[!UICONTROL 일치]** [!DNL iPad] 및 컨테이너가 **[!UICONTROL 모바일]** > **[!UICONTROL 태블릿임]**&#x200B;인 [!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **브라우저가 iPhone과 일치함**: **[!UICONTROL 모바일]** > **[!UICONTROL 장치 마케팅 이름]** **[!UICONTROL 일치]** [!DNL iPhone] 및 컨테이너는 **[!UICONTROL 모바일]** > **[!UICONTROL 휴대폰임]**&#x200B;이 [!DNL true]입니다.

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

조건이 무효화된 경우와 같이 다른 많은 설정도 가능합니다. 무효화된 조건의 예로는 다음이 있습니다.

* **브라우저가 iPhone과 일치하지 않음**: **[!UICONTROL 모바일]** > **[!UICONTROL 장치 공급업체]** **[!UICONTROL 이(가) 일치하지 않음]** **[!UICONTROL Apple]** 및 **[!UICONTROL 모바일]** > **[!UICONTROL 휴대폰입니다]**&#x200B;이(가) **[!UICONTROL false]**&#x200B;입니다.

  ![휴대폰이 아님](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **브라우저가 iPad과 일치하지 않음**: **[!UICONTROL 모바일]** > **[!UICONTROL 장치 공급업체]** **[!UICONTROL 이(가) 일치하지 않음]** **[!UICONTROL Apple]** 및 **[!UICONTROL 모바일]** > **[!UICONTROL 태블릿임]**&#x200B;이(가) 있는 Or 컨테이너가 **[!UICONTROL false]**&#x200B;입니다.

  ![태블릿 아님](/help/main/r-release-notes/assets/tablet-false.png)

### 프로필 스크립트를 사용하여 생성된 대상자 {#profile-scripts}

`user.browserType`이(가) 기존 [!DNL Target Classic] 대상자 또는 프로필 스크립트에서 사용되는 경우 다음 사항을 변경합니다.

* **BrowserType이 iPhone입니다.** `user.browserType=="iphone"`을(를) `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`(으)로 바꾸기
* **BrowserType이 iPhone이 아닙니다.** `user.browserType!="iphone"`을(를) `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`(으)로 바꾸십시오.
* **BrowserType이 iPad입니다.** `user.browserType=="ipad"`을(를) `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`(으)로 바꾸기
* **BrowserType이 iPad이 아닙니다.** `user.browserType!="ipad"`을(를) `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`(으)로 바꾸십시오.

## 교육 비디오 {#training-video}

+++ 대상자 만들기

이 비디오에는 대상 카테고리 사용에 대한 정보가 포함되어 있습니다.

* 대상자 만들기
* 대상 카테고리 정의

>[!VIDEO](https://video.tv.adobe.com/v/3507775?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
