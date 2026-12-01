---
keywords: spa vec;오퍼 가져오기;오퍼 적용;A4T;페이지 전달;보기
description: 최신 프로필 데이터로 보기를 검색하고, A4T를 사용하고, Adobe [!DNL Target] SPA VEC에 대한 페이지 전달 설정을 구성하는 방법에 대해 알아봅니다.
title: SPA VEC에 대한 고급 항목
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 2%
---
# SPA VEC에 대한 고급 항목 {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**이 페이지에서:** 최신 프로필 데이터로 보기를 검색하고, Analytics for Target(A4T)을 사용하고, SPA VEC에 대한 페이지 전달 설정을 구성하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

## 최신 프로필 데이터로 보기 검색 {#getoffers-applyoffers}

at.js 2.x를 사용하면 사이트가 로드될 때 모든 보기 및 작업이 캐시되므로 후속 사용자 작업이 오퍼를 검색하기 위해 서버 호출을 트리거하지 않습니다. 최신 프로필 데이터에 종속된 보기를 검색하려면(후속 사용자 작업이 변경되었을 수 있음) 최신 대상 또는 프로필 데이터로 `getOffers()` 및 `applyOffers()`을(를) 호출하십시오.

+++ 예: 텔레콤 SPA

예를 들어 통신 회사는 at.js 2.x를 사용하는 SPA를 보유하고 있으며 다음 목표를 가지고 있습니다.

* 로그아웃한 사용자나 익명 사용자의 경우 `http://www.telecom.com/home`에서 &quot;첫째 달 무료&quot; 주인공 오퍼와 같은 최신 회사 프로모션을 보여줍니다.
* 로그인한 사용자의 경우 &quot;무료 전화를 받을 수 있습니다!&quot;와 같이 계약이 다가오는 사용자에게 업그레이드 프로모션 오퍼를 표시합니다. `http://www.telecom.com/loggedIn/home`에서 &quot;무료 전화를 사용할 수 있습니다!&quot;와 같이 계약이 예정된 사용자를 위한 업그레이드 프로모션 오퍼를 표시합니다.

개발자는 보기에 이름을 지정하고 다음과 같이 `triggerView()`을(를) 호출합니다.

* `http://www.telecom.com/home`의 경우 보기 이름이 &quot;Logged Out Home&quot;이고 `triggerView("Logged Out Home")`이(가) 호출됩니다.
* `http://www.telecom.com/loggedIn/home`의 경우 보기 이름이 &quot;Logged In Home&quot;이고 경로 변경 시 `triggerView("Logged In Home")`이(가) 호출됩니다.

마케터는 VEC에서 다음 A/B 활동을 실행합니다.

* 매개 변수 &quot;`loggedIn= false`&quot;이(가) 있는 대상에 대해 &quot;첫째 달 무료&quot; 오퍼가 있는 A/B 활동이 `http://www.telecom.com/home`에 표시되었습니다. 여기서 보기 이름은 Logged Out Home입니다.
* &quot;무료 전화를 받을 자격이 있습니다!&quot;를 사용하는 A/B 활동. 보기 이름이 Logged In Home인 `http://www.telecom.com/loggedIn/home`에 표시된 매개 변수 &quot;`loggedIn=true`&quot;을(를) 가진 대상에 대한 오퍼입니다.

다음 사용자 흐름을 고려하십시오.

1. 익명의 로그아웃한 사용자가 페이지에 도달합니다.
1. at.js 2.x를 사용하면 페이지 로드 시 매개 변수 &quot;`loggedIn = false`&quot;이(가) 전달되어 해당 매개 변수에 적합한 활성 활동의 모든 보기를 검색합니다.
1. at.js 2.x는 Logged Out Home 보기 및 &quot;첫째 달 무료&quot; 오퍼를 표시하는 작업을 검색하고 캐시에 저장합니다.
1. `triggerView("Logged Out Home")`이(가) 호출되면 &quot;첫째 달 무료&quot; 오퍼가 캐시에서 검색되어 서버 호출 없이 표시됩니다.
1. 사용자가 **로그인**&#x200B;을 클릭하고 자격 증명을 제공합니다.
1. 웹 사이트가 SPA이므로 전체 페이지가 로드되지 않습니다. 사용자가 `http://www.telecom.com/loggedIn/home`(으)로 라우팅됩니다.

이 시점에서 문제가 발생합니다. `triggerView("Logged In Home")`을(를) 호출하는 코드가 경로 변경 시 배치됩니다. 이 호출은 at.js 2.x에 캐시에서 보기와 작업을 검색하도록 하지만 캐시에 있는 유일한 보기는 Logged Out Home입니다. &quot;무료 전화를 받을 자격이 있습니다!&quot;를 표시하려면 로그인 홈 보기를 검색해야 합니다. 오퍼. 또한 모든 후속 작업은 로그인한 관점에서 수행되므로 로그인한 사용자에 대해 개인화된 오퍼도 표시해야 합니다.

at.js 2.x의 `getOffers()` 및 `applyOffers()` 함수는 이 문제를 해결합니다.

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

`getOffers()`의 응답을 `applyOffers()`에 전달합니다. 그런 다음 &quot;loggedIn = true&quot;와 관련된 모든 보기 및 작업을 확인하고 at.js 캐시를 업데이트합니다. 즉, at.js 2.x는 요청에 따라 최신 대상 데이터로 보기, 작업 및 오퍼를 검색합니다.

+++

## Analytics for Target (A4T) {#spa-a4t}

at.js 2.x에서는 Adobe Analytics 및 Experience Cloud 방문자 ID 서비스가 구현된 경우 `triggerView()` 함수를 통해 SPA용 A4T를 지원합니다. 다음 다이어그램은 플로우를 보여주고 표에서는 각 단계에 대해 설명합니다.

![대상 흐름](/help/main/c-experiences/assets/atjs-spa-flow.png)

| 단계 | 설명 |
| --- | --- |
| 1 | 보기를 렌더링하고 보기와 연결된 시각적 요소를 수정하는 작업을 적용하기 위해 SPA에서 `triggerView()`을(를) 호출합니다. |
| 2 | 보기용으로 타깃팅된 컨텐츠를 캐시에서 읽습니다. |
| 3 | 타깃팅된 콘텐츠는 기본 콘텐츠의 플리커 없이 가능한 한 빨리 나타납니다. |
| 4 | 활동 및 증분 지표에서 방문자를 계산하기 위해 알림 요청이 Target 프로필 스토어에 전송됩니다. |
| 5 | Analytics 데이터가 데이터 수집 서버로 전송됩니다. |
| 6 | Target 데이터는 SDID를 통해 Analytics 데이터에 대응되며 Analytics 보고 저장소로 처리됩니다. 그런 다음 Analytics 데이터는 A4T 보고서를 통해 Analytics 및 Target 모두에서 볼 수 있게 됩니다. |

>[!NOTE]
>
>보기가 트리거될 때마다 노출수 계산을 위해 Adobe Analytics에 알림을 보내지 않으려면 `{page: false}`을(를) `triggerView()` 함수에 전달합니다. 이 옵션은 지속적으로 다시 렌더링되는 구성 요소에 대해 보기가 여러 번 트리거될 때 부풀려진 노출 횟수를 방지합니다. 예:
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## SPA VEC에 대한 페이지 전달 설정 {#page-delivery-settings}

**[!UICONTROL 페이지 전달]** 설정은 [!DNL Target] 활동이 대상에 대해 자격을 부여하고 실행되는 시기를 결정하는 규칙을 구성합니다. VEC의 3단계 안내 활동 만들기 워크플로우에서 열려면 **[!UICONTROL 경험]** 단계로 이동한 다음 **[!UICONTROL 구성]**(톱니바퀴 아이콘) > **[!UICONTROL 페이지 전달]**&#x200B;을 클릭합니다.

![페이지 전달 옵션 대화 상자](/help/main/c-experiences/assets/page-delivery.png)

위에 표시된 **[!UICONTROL 페이지 배달]** 설정을 사용하면 방문자가 `https://www.adobe.com/kr/products`을(를) 포함하는 URL의 `https://www.adobe.com/kr` *또는*&#x200B;에 직접 도달하면 [!DNL Target] 활동이 정규화되고 실행됩니다. 이 구성은 모든 다중 페이지 애플리케이션에 대해 작동하며, 여기서 페이지와의 모든 상호 작용은 페이지 재로드를 호출합니다. 왜냐하면 at.js는 사용자가 탐색하는 URL에 적합한 활동을 검색하기 때문입니다.

SPA는 다르게 작동하므로 SPA VEC 활동에 정의된 보기에 모든 작업을 적용할 수 있는 방식으로 **[!UICONTROL 페이지 배달]** 설정을 구성해야 합니다.

### 예제 사용 사례

이 예제에서는 다음과 같이 변경되었습니다.

![SPA VEC 수정 패널](/help/main/c-experiences/assets/page-delivery-example.png)

* URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` 아래에 있는 홈 보기에서 배경색이 변경되었습니다.
* URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products` 아래에 있는 제품 보기에서 단추 색상이 변경되었습니다.

at.js 2.*x*&#x200B;이(가) 있는 SPA에서 **[!UICONTROL 페이지 배달]** 설정에 `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`만 포함된 경우를 생각해 보십시오.

![페이지 전달 대화 상자](/help/main/c-experiences/assets/spa-page-delivery.png)

다음 그림은 at.js 2.*x*&#x200B;의 페이지 로드 요청에 대한 Target 흐름을 보여줍니다.

![Target 흐름 - at.js 2.0 페이지 로드 요청](/help/main/c-experiences/assets/page-load-request.png)

+++ 사용 여정 1

* 사용자가 `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`(으)로 직접 이동합니다.
* at.js 2.*x*&#x200B;은(는) Edge을 쿼리하여 해당 URL에 대해 활동을 실행해야 하는지 여부를 확인합니다.
* 6단계에서 [!DNL Target] Edge은 브라우저에서 캐시되도록 홈 및 제품 보기에 대한 작업을 반환합니다.

**결과**: 사용자가 홈 보기에서 녹색 배경색을 봅니다. 사용자가 `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`(으)로 이동하면 해당 작업이 제품 보기 아래의 브라우저에서 캐시되므로 단추의 파란색 배경색이 표시됩니다.

제품 페이지로 이동해도 페이지 로드가 트리거되지 않았습니다.

+++

+++ 사용 여정 2

* 사용자가 `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`(으)로 직접 이동합니다.
* at.js 2.*x*&#x200B;은(는) Edge을 쿼리하여 해당 URL에 대해 활동을 실행해야 하는지 여부를 확인합니다.
* 해당 URL에 적합한 활동이 없습니다.
* 적합한 활동이 없으므로 트리거할 at.js 2.*x*&#x200B;에 대해 작업 및 보기가 캐시되지 않습니다.

**결과**: 제품 보기에 대해 `triggerView()`이(가) 정의되어 있고 SPA VEC의 제품 보기에 작업이 수행된 경우에도 예상된 작업이 표시되지 않습니다. **[!UICONTROL 페이지 배달]** 설정에 `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`이(가) 포함된 규칙이 없습니다.

+++

### 모범 사례

사용자는 SPA의 URL에 도달하여 다른 페이지로 이동할 수 있으므로 사용자 여정을 관리하기 어렵습니다. 기본 URL을 포함하는 **[!UICONTROL 페이지 배달]** 규칙을 지정하여 규칙이 전체 SPA를 포함하도록 하십시오. 그러면 A/B 테스트 또는 XT(경험 타깃팅) 활동이 실행되는 페이지에 도달하기 위해 사용자가 취할 수 있는 모든 여정 및 경로를 고려할 필요가 없습니다.

예를 들어 이전 예제의 문제를 해결하려면 **[!UICONTROL 페이지 배달]** 설정에서 기본 URL을 지정합니다.

![페이지 전달 대화 상자](/help/main/c-experiences/assets/conclusion.png)

이 규칙을 사용하면 방문자가 SPA에 도착한 다음 홈 또는 제품 보기로 이동하는 모든 위치에 작업이 적용됩니다.

SPA VEC의 보기에 작업이 추가될 때마다 팝업 메시지가 사용자에게 **[!UICONTROL 페이지 전달]** 규칙을 고려하도록 알려줍니다. 이 메시지는 새 활동마다 첫 번째 작업을 보기에 추가할 때 표시되며, 조직의 모든 구성원이 이러한 규칙을 올바르게 적용하는 방법을 알 수 있도록 해줍니다.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}
