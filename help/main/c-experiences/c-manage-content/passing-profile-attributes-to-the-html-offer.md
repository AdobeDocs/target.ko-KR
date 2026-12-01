---
keywords: 동적 데이터;자산;데이터;오퍼;개인화된 오퍼;개인 오퍼;토큰 바꾸기
description: '[!DNL Adobe Target]이(가) 서버측에서 대체하는 동적 값이 있는 오퍼에 방문자 및 활동 정보를 표시하는 방법을 알아봅니다.'
title: 오퍼에 동적 데이터 전달
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 12%
---
# 오퍼에 동적 데이터 전달 {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**이 페이지에서:** 서버 측에서 [!DNL Adobe Target]이(가) 대체하는 동적 값을 사용하여 오퍼에 방문자 및 활동 정보를 표시하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

오퍼에는 [!DNL Adobe Target] 프로필에 저장된 방문자 정보가 표시됩니다. 활동 이름 또는 경험 이름과 같은 활동 정보를 동일한 방식으로 사용할 수 있습니다. 그런 다음 단일 오퍼는 각 방문자의 관심사, 과거 동작 및 전체 프로필에 따라 개인화된 콘텐츠를 반환합니다.

방문자의 환경 설정, 동작 및 상태가 프로필에 저장될 수 있으므로 다음 방문 시 메시지가 반복될 수 있습니다. 동적 오퍼의 규모도 확장됩니다. 활동 내의 단일 오퍼에 모든 방문자에 대한 개인화된 메시지가 표시됩니다. 방문자의 의도가 바뀌면 웹 사이트의 콘텐츠에 그러한 변경 내용이 자동으로 반영됩니다.

## 비즈니스 사례

* 구매한 마지막 제품의 &quot;리필&quot;하거나 &quot;갱신&quot;하도록 할인된 오퍼를 홍보합니다. 카탈로그의 모든 항목에 대해 별도의 오퍼 대신, 동적 텍스트가 있는 하나의 오퍼가 프로필에서 &quot;마지막으로 구매한 제품&quot;을 읽고 오퍼에 링크를 표시합니다.
* 방문자가 `keyword=world cup`(으)로 랜딩 페이지에 도달합니다. 이 오퍼에는 *월드컵*&#x200B;이라는 용어가 표시됩니다.
* (1) 방문자의 장바구니에 추가된 마지막 항목(Nike Air Max 1000s), (2) 방문자의 색상 선호도(검정), (3) 방문자가 즐겨찾는 신발 이외의 카테고리(후드) 등의 정보로 권장 사항 레이블을 개인화합니다. 예: &quot;이 멋진 &#39;검정&#39; &#39;후드&#39;에 &#39;Nike Air Max 1000s&#39;를 착용하십시오.&quot;

## 예

at.js 2.x에서 프로필 매개 변수는 [targetPageParams()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html)과(와) 함께 페이지 로드 요청에서 전달됩니다.

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

그런 다음 오퍼는 매개 변수를 사용합니다.

* HTML 오퍼 코드: `Get your ${profile.keyword} information here!`
* 방문자에게 표시되는 텍스트: 여기에서 월드컵 정보를 확인하십시오!

## 토큰 교체에 사용할 수 있는 값 {#token-values}

다음 값은 오퍼의 해당 콘텐츠로 대체할 수 있습니다.

| 값 | 예 |
|--- |--- |
| mbox 내부 프로필 매개 변수 | `${profile.age}` |
| 스크립트 프로필 매개 변수 | `${user.lifetimeSpend}` |
| mbox 매개 변수 | `${mbox.favoriteColor}` |
| 캠페인 정보 | `${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}` 및 `${campaign.recipe.trafficType}` |
| 고유 방문자 ID | `${user.pcId}` |
| 고유 세션 ID | `${user.sessionId}` |
| 방문자의 첫 번째 세션(true 또는 false) | `${user.isFirstSession}` |
| 과거 동작 | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

디버깅을 위해 `${campaign.name}`, `${campaign.id}`, `${campaign.recipe.name}`, `${campaign.recipe.id}`, `${offer.name}` 및 `${offer.id}` 등의 정보를 콘솔에 기록할 수 있습니다.

[!DNL Recommendations] 디자인에 대해서는 [디자인 개요](/help/main/c-recommendations/c-design-overview/design-overview.md)의 추가 예제를 참조하십시오.

## 구현

mbox로 전달된 프로필 매개 변수는 다음 구문을 사용합니다.

```text
${profile.parameter}
```

프로필 스크립트에서 생성된 프로필 매개 변수는 다음 구문을 사용합니다.

```text
${user.parameter}
```

[!DNL Recommendations] 디자인에서 동적 특성은 달러 기호( $ ) 앞에 백슬래시( \ )만 사용하여 올바르게 렌더링됩니다.

```text
\${user.endpoint.lastViewedEntity}
```

이러한 변수는 서버측에서 해당 값으로 대체되므로 디스플레이에 따옴표나 다른 JavaScript이 필요하지 않습니다.

오퍼에 노출된 값에는 다음 구문을 사용하는 기본값이 있을 수도 있습니다.

```text
${user.testAttribute default="All Items!"}
```

`testAttribute`이(가) 없거나 비어 있으면 &quot;모든 항목&quot;이 표시됩니다. 작성되었습니다. 빈 속성 값이 유효하고 기본값 대신 작성해야 하는 경우 다음을 사용합니다.

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

표시된 값은 이스케이프 처리되거나 이스케이프 처리되지 않을 수도 있습니다. 예를 들어, 아포스트로피가 있는 값은 페이지의 JavaScript을 손상시키지 않도록 이스케이프할 수 있습니다. 오퍼는 JavaScript으로 기록되므로 하나의 아포스트로피를 인용과 혼동할 수 있습니다. 예:

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

오퍼의 콘텐츠에 사용된 오퍼 매개 변수(`offer.name`, `offer.id`)는 경험 수준에서 평가됩니다. 오퍼가 경험에 설정된 여러 오퍼 중 하나이면 매개 변수는 마지막으로 추가된 오퍼의 값을 가져옵니다.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
