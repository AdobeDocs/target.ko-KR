---
keywords: json 오퍼;json 오퍼 만들기
description: '[!DNL Adobe Target]에서 JSON 오퍼를 만드는 방법과 페이지 또는 애플리케이션에서 해당 콘텐츠를 검색하는 방법을 알아봅니다.'
title: JSON 오퍼 만들기
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 3%
---
# JSON 오퍼 만들기 {#create-json-offers}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]에서 JSON 오퍼를 만드는 방법과 페이지 또는 응용 프로그램에서 해당 콘텐츠를 검색하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 양식 기반 경험 작성기]**&#x200B;에서 사용할 JSON 오퍼가 [!DNL Adobe Target]의 **[!UICONTROL 오퍼 라이브러리]**&#x200B;에 만들어집니다. 양식 기반 활동에서는 SPA 프레임워크 또는 서버측 통합에서 사용하기 위해 [!DNL Target] 의사 결정에서 JSON 형식으로 오퍼를 보내야 하는 사용 사례를 지원합니다.

## JSON 고려 사항

다음 정보는 JSON 오퍼에 적용됩니다.

* JSON 오퍼는 현재 **[!UICONTROL A/B 테스트]**, **[!UICONTROL Automated Personalization]**(AP) 및 **[!UICONTROL 경험 타깃팅]**(XT) 활동에만 사용할 수 있습니다.
* JSON 오퍼는 [양식 기반 활동](/help/main/c-experiences/form-experience-composer.md)에서만 사용할 수 있습니다.
* JSON 오퍼는 [Server Side API 및 Mobile Node.js, Java, .NET 및 Python SDK](https://experienceleague.adobe.com/ko/docs/target-dev/developer/server-side/server-side-overview){target=_blank}를 사용하여 직접 검색할 수 있습니다.
* 브라우저에서 `setJson` 작업에 대한 작업을 필터링하여 [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}을(를) 통해 at.js 1.2.3 이상에서만 JSON 오퍼를 검색할 수 있습니다.
* JSON 오퍼는 문자열이 아닌 기본 JSON 개체로 제공됩니다. 이러한 개체의 소비자는 더 이상 개체를 문자열로 처리하고 JSON 개체로 변환할 필요가 없습니다.
* HTML 오퍼와 같은 다른 오퍼와 달리 JSON 오퍼는 시각적이지 않으므로 자동으로 적용되지 않습니다. 개발자는 [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}을(를) 사용하여 오퍼를 명시적으로 가져오는 코드를 작성해야 합니다.

## JSON 오퍼 만들기 {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

JSON 오퍼에는 [!DNL Target] 의사 결정이 SPA 프레임워크 또는 서버측 통합에 보내는 JSON 콘텐츠가 들어 있습니다.

1. **[!UICONTROL 오퍼]** > **[!UICONTROL 코드 오퍼]**&#x200B;를 클릭합니다.

1. **[!UICONTROL 오퍼 만들기]** > **[!UICONTROL JSON 오퍼 만들기]**&#x200B;를 클릭합니다.

   ![하나의 리디렉션 오퍼와 [추가] 단추를 사용하여 리디렉션 오퍼 대화 상자 변경](assets/json_offer.png)

1. 오퍼의 이름을 입력합니다.

1. (조건부) [[!DNL Target Premium] 계정](/help/main/c-intro/intro.md#premium)의 경우 [작업 공간](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)을(를) 선택하십시오.
1. (조건부) 프로필 속성을 선택합니다.

   Real-Time CDP 프로필 특성은 HTML 및 JSON 오퍼에서 사용할 수 있도록 [!DNL Target]과(와) 공유할 수 있습니다. [공유 [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes)와(과) Real-Time CDP 프로필 특성을 참조하십시오.

1. **[!UICONTROL 코드]** 상자에 JSON 코드를 입력하거나 붙여 넣습니다.

   ![이름 및 Workspace 필드가 포함된 JSON 오퍼 만들기 대화 상자, Adobe Experience Platform 및 Adobe Target 폴더가 포함된 프로필 특성 목록, 코드 상자](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. **[!UICONTROL 만들기]**&#x200B;를 클릭합니다.

**[!UICONTROL 오퍼]** 라이브러리에 JSON 오퍼만 표시하려면 **[!UICONTROL 필터 표시]** 아이콘(![필터 표시 아이콘](/help/main/assets/icons/Filter.svg))을 클릭한 다음 **[!UICONTROL JSON 오퍼]** 확인란을 선택하십시오.

## 작업 배열 구조 {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

JSON 오퍼는 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)(으)로 만든 활동에서만 지원됩니다. 현재 JSON 오퍼는 직접 API 또는 SDK 호출을 통해서만 사용할 수 있습니다.

성공 콜백에 전달되는 작업은 개체의 배열입니다. 예를 들어 단일 JSON 오퍼에는 다음 콘텐츠가 있을 수 있습니다.

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

그러면 작업 배열의 구조는 다음과 같습니다.

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

JSON 오퍼를 추출하려면 작업을 반복하고 `setJson` 작업으로 작업을 찾은 다음, 컨텐츠 배열을 반복합니다.

## 예: 속성 액세스 {#section_85B07907B51A43239C8E3498EF58B1E5}

이 예에서는 다음 JSON 오퍼가 웹 페이지에 전달됩니다.

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

다음 코드는 `greeting` 특성에 액세스합니다.

```javascript
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
