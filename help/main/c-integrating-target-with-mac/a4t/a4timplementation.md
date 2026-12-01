---
keywords: A4T;Adobe Analytics;Analytics 기반 활동;Analytics 보고서 세트;보고서 세트;Analytics Target 통합;보고서 세트 구성;at.js;atjs;adobe experience platform web sdk;aep web sdk;platform web sdk
description: Adobe [!DNL Target] 및 Adobe Analytics에서 Analytics for [!DNL Target] (A4T)을 구현하는 데 필요한 단계를 알아봅니다.
title: '[!DNL Target] 구현에 대한 분석'
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '1048'
ht-degree: 4%
---
# [!DNL Target] 구현에 대한 분석 {#a4t-implementation}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Experience Platform Web SDK] 또는 at.js를 사용하여 [!DNL Analytics for Target]&#x200B;(A4T)을 구현하는 단계에 대해 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Analytics]을(를) [!DNL Adobe Target]의 보고 소스로 구현(A4T)하려면 몇 가지 단계가 필요합니다. 단계는 A4T가 [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=ko) 또는 at.js로 구현되는지 여부에 따라 다릅니다.

## Adobe Experience Platform Web SDK에 대한 ![Adobe Experience Platform Web SDK 배지](/help/main/assets/platform.png) 구현 단계 {#platform}

다음 단계에서는 Platform Web SDK을 사용하는 사이트에 통합을 배포합니다.

1. [!DNL Analytics] 및 [!DNL Target]에 대한 프로비저닝을 요청합니다. A4T가 구현되기 전에 계정을 프로비저닝해야 합니다. [이 양식을 사용하여 프로비저닝을 요청](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}하세요.

1. 사용자 권한을 설정합니다. [!DNL Target]에서 [!DNL Analytics]을(를) 기반으로 하는 활동을 만들려면 먼저 사용자 계정 요구 사항을 충족해야 합니다. [사용자 권한 요구 사항](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)을 참조하세요.

1. Edge 구성 도구를 사용하여 [!DNL Adobe Experience Platform]에서 Edge 구성을 만듭니다. 구성은 [데이터스트림 만들기 및 구성](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=ko)을 참조하십시오.

1. 사이트 페이지에서 Platform Web SDK을 [설치](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=ko) 및 [구성](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html?lang=ko)합니다. SDK은 [!DNL Target]개의 경험을 제공하고 추적 및 분석 목적으로 [!DNL Analytics]을(를) 적용합니다.

1. 보고 옵션을 활성화합니다. [!DNL Target] UI에서 **[!UICONTROL 관리]** > **[!UICONTROL 보고]**&#x200B;를 클릭한 다음 **[!UICONTROL 활동당 선택]** 또는 **[!UICONTROL Adobe Analytics]**&#x200B;을 선택합니다.

   * 각 활동을 만들 때 **[!UICONTROL 활동당 선택]**&#x200B;을(를) 통해 [!DNL Target]과(와) [!DNL Analytics] 중에서 선택할 수 있습니다.
   * **[!UICONTROL Adobe Analytics]**&#x200B;은(는) 만들어지는 모든 활동에 대해 [!DNL Analytics]을(를) 보고 소스로 설정합니다.

## at.js에 대한 ![at.js 배지](/help/main/assets/atjs.png) 구현 단계 {#section_73961BAD5BB4430A95E073DE5C026277}

다음 단계에서는 at.js를 사용하는 사이트에 통합을 배포합니다. 필요한 라이브러리 버전은 [구현 요구 사항](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A)에 나와 있습니다.

1. [!DNL Analytics] 및 [!DNL Target]에 대한 프로비저닝을 요청합니다. [!DNL Analytics]이(가) [!DNL Target]의 보고 소스로 구현된 후에는 계정을 프로비저닝해야 합니다. [이 양식을 사용하여 프로비저닝을 요청](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}하세요.

1. 사용자 권한을 설정합니다. [!DNL Target]에서 [!DNL Analytics] 기반 활동을 만들려면 먼저 사용자 계정 요구 사항을 충족해야 합니다. [사용자 권한 요구 사항](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)을 참조하세요.

1. [!DNL Adobe Experience Cloud] 솔루션에서 사용자를 식별하는 Experience Cloud 방문자 ID 서비스를 구현합니다. 필요한 Experience Cloud 방문자 ID 버전을 구현하거나 이 버전으로 마이그레이션합니다.

   설치 지침은 *Experience Cloud 방문자 ID 서비스* 설명서의 [Target용 Experience Cloud ID 서비스 구현](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html?lang=ko)을 참조하십시오.

1. AppMeasurement for JavaScript 또는 s_code의 AppMeasurement를 업데이트합니다. 필요한 appMeasurement.js 버전을 구현하거나 이 버전으로 마이그레이션합니다.

   새 구현은 *Analytics 구현 안내서*&#x200B;에서 [JavaScript 구현 개요](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html?lang=ko)를 참조하십시오. 마이그레이션의 경우 동일한 안내서에서 [JavaScript용 AppMeasurement으로 마이그레이션](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html?lang=ko)을 참조하십시오.

1. at.js를 다운로드하고 업데이트합니다. 프로덕션 계정을 사용하여 필요한 at.js 버전을 구현하거나 이 버전으로 마이그레이션합니다. 코드에서는 수정할 필요가 없습니다.

1. at.js 호스팅 at.js가 이전에 배포된 경우에는 기존 파일을 업데이트된 버전으로 바꾸십시오. 그렇지 않으면 방문자 ID 서비스 및 JavaScript용 AppMeasurement 파일과 함께 파일을 호스팅하십시오. 이러한 파일은 사이트의 모든 페이지에 액세스할 수 있는 웹 서버에서 호스팅해야 합니다. 다음 단계에서는 이러한 파일에 대한 경로가 필요합니다.

1. 모든 사이트 페이지에서 at.js를 참조합니다. 각 페이지의 태그에 다음 코드 행을 추가하여 VisitorAPI.js 아래에 at.js를 포함합니다.

   ```javascript
   <script language="JavaScript" type="text/javascript"
   src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
   ```

   VisitorAPI.js는 at.js 앞에 로드되어야 합니다. 기존 at.js 파일이 업데이트되면 로드 순서를 확인합니다.

   기본적으로 페이지에서 전달된 SDID는 [!DNL Target] 및 [!DNL Analytics] 요청을 백엔드에서 자동으로 결합합니다. 보고를 위해 [!DNL Target]과(와) 관련된 분석 데이터를 [!DNL Analytics]&#x200B;(으)로 보내는 방법과 시점도 제어할 수 있습니다. 기본 결합을 옵트아웃하려면 다음 접근 방식 중 하나를 사용합니다. 2.1 미만의 at.js 버전은 이를 지원하지 않습니다.

   +++ 모든 요청(전역 설정)에 대한 페이로드 전송

   **window.targetGlobalSettings**&#x200B;를 통해 **analyticsLogging = client_side**&#x200B;을(를) 설정합니다.

   예:

   ```javascript
   window.targetGlobalSettings = {
     analyticsLogging: "client_side"
   };
   ```

   이 설정에는 전역 효과가 있습니다. at.js의 모든 호출은 [!DNL Target] 요청 내에서 **analyticsLogging: &quot;client_side&quot;**&#x200B;을(를) 전송하고 모든 요청에 대해 분석 페이로드가 반환됩니다. 반환된 페이로드의 형식은 다음과 같습니다.

   ```javascript
   "analytics": {
     "payload": {
         "pe": "tnt",
         "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
     }
   }
   ```

   [데이터 삽입 API](https://helpx.adobe.com/kr/analytics/kb/data-insertion-api-post-method-adobe-analytics.html)를 통해 페이로드를 [!DNL Analytics]에 전달할 수 있습니다. 자동 할당 및 자동 타겟 활동의 경우 sessionId도 전달해야 합니다. 자세한 내용은 *Adobe Target SDK* 안내서의 [Analytics for Target(A4T) 보고](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=ko){target=_blank}를 참조하십시오.

   +++

   +++ 단일 호출에 대한 페이로드 전송(온디맨드)

   글로벌 설정을 원하지 않고 더 많은 요구 방식이 필요한 경우 at.js 함수 [getOffers()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html){target=_blank}를 사용하고 **analyticsLogging: &quot;client_side&quot;**&#x200B;를 전달하십시오. Analytics 페이로드는 이 호출에 대해서만 반환되며, [!DNL Target] 백엔드는 페이로드를 [!DNL Analytics]에 전달하지 않습니다. 이 방법을 사용하면 모든 at.js [!DNL Target] 요청에 대해 기본적으로 페이로드가 아니라 지정된 경우에만 페이로드가 반환됩니다.

   예:

   ```javascript
   adobe.target.getOffers({
     request: {
       experienceCloud: {
         analytics: {
           logging: "client_side"
         }
       },
       prefetch: {
         mboxes: [{
           index: 0,
           name: "a1-serverside-xt"
         }]
       }
     }
   })
   .then(console.log)
   ```

   이 호출은 분석 페이로드를 추출할 수 있는 응답을 호출합니다. 응답은 다음과 같습니다.

   ```javascript
   {
     "prefetch": {
       "mboxes": [{
         "index": 0,
         "name": "a1-serverside-xt",
         "options": [{
           "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
           "type": "html",
           "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
           "responseTokens": {
             "profile.memberlevel": "0",
             "geo.city": "bucharest",
             "activity.id": "167169",
             "experience.name": "USA Experience",
             "geo.country": "romania"
           }
         }],
         "analytics": {
           "payload": {
             "pe": "tnt",
             "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
           }
         }
       }]
     }
   }
   ```

   [데이터 삽입 API](https://helpx.adobe.com/kr/analytics/kb/data-insertion-api-post-method-adobe-analytics.html)를 통해 페이로드를 [!DNL Analytics]에 전달할 수 있습니다.

   +++

1. 구현의 유효성을 검사합니다. JavaScript 라이브러리가 업데이트되면 페이지를 로드하여 [!DNL Target] 호출의 `mboxMCSDID` 매개 변수 값이 [!DNL Analytics] 페이지 보기 호출의 `sdid` 매개 변수 값과 일치하는지 확인하십시오. 호출 순서가 항상 예측 가능하지 않은 단일 페이지 애플리케이션(SPA)에서 일치 여부를 확인하는 것은 특히 중요합니다.

   >[!NOTE]
   >
   >A4T가 올바르게 작동하려면 이 값 일치가 필요합니다.

1. (선택 사항) 이전 통합 코드를 제거합니다. Adobe에서는 구현을 단순화하고 시스템 간의 불일치를 처리할 필요가 없도록 이전 통합을 제거할 것을 권장합니다. `mboxLoadSCPlugin`을(를) 포함하여 이전 SC에 배포된 모든 코드를 T&amp;T 통합에서 제거할 수 있습니다.

1. 보고 옵션을 활성화합니다. [!DNL Target] UI에서 **[!UICONTROL 관리]** > **[!UICONTROL 보고]**&#x200B;를 클릭한 다음 **[!UICONTROL 활동당 선택]** 또는 **[!UICONTROL Adobe Analytics]**&#x200B;을 선택합니다.

   * 각 활동을 만들 때 **[!UICONTROL 활동당 선택]**&#x200B;을(를) 통해 [!DNL Target]과(와) [!DNL Analytics] 중에서 선택할 수 있습니다.
   * **[!UICONTROL Adobe Analytics]**&#x200B;은(는) 만들어지는 모든 활동에 대해 [!DNL Analytics]을(를) 보고 소스로 설정합니다.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}
