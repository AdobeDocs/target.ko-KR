---
keywords: faq;자주 묻는 질문;analytics for target;a4T;리디렉션;리디렉션 오퍼;adobe-mc-sdid;adobe_mc_ref
description: Analytics for [!DNL Target] (A4T)을(를) 사용할 때 리디렉션 오퍼 사용에 대한 질문에 대한 답변을 찾아보십시오. A4T를 통해 [!DNL Target]개 활동에 대한 Analytics 보고를 사용할 수 있습니다.
title: 리디렉션 오퍼 - A4T FAQ
feature: Analytics for Target (A4T)
role: Developer, User
level: Intermediate, Experienced
exl-id: 4706057f-bd8b-4562-94e0-be22b2e19297
TQID: 'https://experienceleague.adobe.com/hB-Umhf7zuD0T13ArxfxId2JA1SAi7siLBdPQklWLmA'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1316'
ht-degree: 14%
---
# 리디렉션 오퍼 - A4T FAQ {#a4t-faq-redirect-offers}

>[!BEGINSHADEBOX]

**이 페이지에서:** 요구 사항, 리디렉션 URL 매개 변수 및 데이터 불일치를 포함하여 [!DNL Analytics]을(를) 보고 소스(A4T)로 사용하는 활동에서 리디렉션 오퍼를 사용하는 것과 관련하여 자주 묻는 질문에 대한 답변을 알아봅니다.

>[!ENDSHADEBOX]

이 페이지에서는 [!DNL Adobe Analytics]이(가) [!DNL Adobe Target]의 보고 소스로 사용될 때(A4T) 리디렉션 오퍼 사용에 대한 FAQ에 대한 답변을 제공합니다.

## 지원 및 요구 사항

+++ A4T에서 리디렉션 오퍼 지원

[!DNL Analytics for Adobe Target]&#x200B;(A4T)은(는) 다음 구현으로 [리디렉션 오퍼](/help/main/c-experiences/c-manage-content/offer-redirect.md#task_33C80CD722564303B687948261484F94)를 지원합니다.

| 구현 | 지원 |
|---|---|
| [!DNL at.js] | 예. [!DNL Analytics]을(를) 보고 소스로 사용하는 활동에서 리디렉션 오퍼를 사용하려면 구현이 &quot;A4T를 사용하는 리디렉션 오퍼에 대한 최소 요구 사항&quot;에 나열된 최소 요구 사항을 충족해야 합니다. |
| [!DNL Adobe Experience Platform Web SDK] | 예. [!DNL Platform Web SDK]을(를) 통한 A4T는 리디렉션 오퍼를 지원합니다. |

+++

+++ A4T를 사용하는 리디렉션 오퍼에 대한 최소 요구 사항

구현은 다음 최소 요구 사항을 충족해야 합니다.

* [!DNL Experience Cloud Visitor ID Service]: [!DNL visitorAPI.js] 버전 2.3.0 이상
* [!DNL Adobe Analytics]: [!DNL appMeasurement.js] 버전 2.1.
* [!DNL Adobe Target]: [!DNL at.js] 버전 1.6.2 이상

리디렉션 오퍼가 있는 페이지와 방문자가 리디렉션되어 도착하는 페이지 모두에 세 개의 라이브러리를 포함해야 합니다.

+++

+++ 시각적 경험 작성기 및 양식 기반 경험 작성기 지원

예. 기본 제공 리디렉션 오퍼가 사용되는 한 [[!UICONTROL 시각적 경험 작성기]](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)(VEC)와 [[!UICONTROL 양식 기반 경험 작성기]](/help/main/c-experiences/form-experience-composer.md)은(는) 모두 [!DNL at.js] 및 [!DNL Platform Web SDK]에서 지원됩니다.

리디렉션에 사용자 지정 코드를 사용하는 경우 리디렉션 URL과 연결된 두 개의 새 매개 변수(`adobe_mc_sdid` 및 `adobe_mc_ref`, [리디렉션 URL 매개 변수](#redirect-url-parameters)에 설명)를 채워야 합니다.

+++

+++ 사용자 지정 또는 HTML 리디렉션 오퍼

아니요, [!DNL Analytics]을(를) 보고 소스로 사용(A4T)하는 활동에는 기본 제공 리디렉션 오퍼를 사용해야 합니다. 이는 [!DNL at.js] 및 [!DNL Platform Web SDK]에 적용됩니다. [!DNL Target] 관점에서 HTML 오퍼는 불투명합니다. [!DNL Target]은(는) HTML의 특정 부분에 리디렉션을 인스턴스화하는 JavaScript이 포함되어 있음을 알 수 없습니다.

+++

## URL 매개 변수 리디렉션 {#redirect-url-parameters}

+++ 리디렉션 URL에 새 쿼리 문자열 매개 변수가 추가됨

다음 쿼리 문자열 매개 변수는 리디렉션 오퍼와 연결되어 있습니다.

| 매개 변수 | 설명 |
|--- |--- |
| `adobe_mc_sdid` | `adobe_mc_sdid` 매개 변수는 기본 페이지의 SDID(Supplemental Data Id)와 Experience Cloud 조직 ID를 새 페이지에 전달합니다. 이 ID를 사용하면 A4T에서 기본 페이지의 [!DNL Target] 요청을 새 페이지의 [!DNL Analytics] 요청과 함께 &quot;결합&quot;할 수 있습니다.<br>URL에서 sdid를 전달할 수 있는 예상 형식은 `ex. adobe_mc_sdid=SDID=123\|MCORGID=123456789@AdobeOrg\|TS=1498569322`입니다(하이브리드 앱의 경우 또는 한 앱에서 웹 사이트 또는 다른 웹 사이트로). |
| `adobe_mc_ref` | `adobe_mc_ref` 매개 변수는 기본 페이지의 참조 URL을 새 페이지에 전달합니다. AppMeasurement.js 버전 2.1 이상에서 사용하는 경우 [!DNL Analytics]은(는) 이 매개 변수 값을 새 페이지의 참조 URL로 사용합니다. |

이러한 매개 변수는 VEC의 기본 제공 리디렉션 오퍼 및 양식 기반 경험 작성기가 사용되고 방문자 ID 서비스가 페이지에 구현될 때 리디렉션 URL에 자동으로 추가됩니다. VEC 또는 양식 기반 작성기에서 사용자 지정 리디렉션 코드를 사용하는 경우 이러한 매개 변수를 사용자 지정 코드와 함께 전달해야 합니다.

+++

+++ 참조 URL을 새 페이지에 전달해야 하는 이유

방문자가 리디렉션 활동이 라이브 상태인 사이트(`www.mysite.com/index.html`)의 홈 페이지로 연결된 [!DNL `www.google.com`]의 링크를 클릭한 다음 새 페이지(`www.mysite.com/index2.html`)로 리디렉션된다고 가정해 보십시오.

이전에는 새 페이지에 대한 [!DNL Analytics] 요청에서 [!DNL `www.google.com`] 대신 [!DNL `www.mysite.com/index.html`]의 참조 URL을 보고했습니다. 이로 인해 참조 URL과 관련하여 [!DNL Analytics]에 정확하지 않은 보고가 발생했습니다(예를 들어 마케팅 채널 보고서에서). 보고서는 [!DNL `www.google.com`]에서 온 방문이라는 사실을 잃어버린 것입니다.

[!DNL at.js] 버전 0.9.6 이상 및 [!DNL AppMeasurement.js] 2.1 이상을 사용하면 새 페이지에 대한 [!DNL Analytics] 요청에서 [!DNL `www.google.com`]의 참조 URL을 보고합니다.

+++

+++ URL에서 매개 변수를 제거하는 웹 서버

IT 팀과 협력하여 `adobe_mc_sdid` 및 `adobe_mc_ref` 매개 변수를 허용 목록에추가된으로 사용하십시오.

+++

+++ A4T 및 추가 매개 변수 없이 활동 리디렉션

다음 내용이 모두 적용되는 경우 사용자 지정 코드 리디렉션을 사용하십시오.

* A4T는 리디렉션 활동에 사용되지 않습니다.
* 방문자 ID 서비스가 구현되었습니다.
* 매개 변수를 URL에 자동으로 추가해서는 안 됩니다.

그러나 레퍼러 정보를 [!DNL Analytics]에 올바르게 보고하기 위해 `adobe_mc_ref` 매개 변수를 URL에 보관하는 것이 좋습니다.

+++

+++ adobe_mc_ref 및 adobe_mc_sdid 매개 변수의 이중 URL 인코딩

A4T와 리디렉션 오퍼를 사용하면 [!DNL Target]에서 `adobe_mc_ref` 및 `adobe_mc_sdid` 매개 변수를 URL에 추가합니다. 이 값들은 이미 URL로 인코딩되어 있고, 대부분의 경우 모든 것이 예상대로 작동합니다. 그러나 일부 고객은 쿼리 문자열 매개 변수를 한 번 더 인코딩하려고 하는 로드 밸런서나 웹 서버를 가질 수 있습니다.

이 이중 인코딩을 사용하면 방문자 API가 `adobe_mc_sdid` 값을 디코딩하려 할 때 SDID 값을 추출할 수 없고 새 SDID가 생성됩니다. 이 프로세스로 인해 잘못된 SDID 값이 [!DNL Target] 및 [!DNL Analytics]&#x200B;(으)로 전송되고 [!DNL Analytics] 보고서에서 리디렉션에 대한 분할이 균일하지 않습니다.

[!DNL Adobe]은(는) IT 팀에 얘기해서 `adobe_mc_ref`과(와) `adobe_mc_sdid`이(가) 어떤 식으로든 변환되지 않도록 허용 목록에추가된으로 유지되도록 할 것을 권장합니다.

+++

## 데이터 불일치 및 카운트

+++ A4T와 Analytics 간의 데이터 불일치

일부 데이터 불일치가 예상됩니다. 자세한 내용은 [A4T를 사용할 때와 사용하지 않을 때 Target과 Analytics 간에 예상되는 데이터 분산](/help/main/c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md)을 참조하십시오.

+++

+++ A4T 활동에서 리디렉션 오퍼를 사용하여 트래픽 분배의 불일치 최소화

[!UICONTROL Analytics for Target]&#x200B;(A4T)으로 구성된 활동에서 리디렉션 오퍼를 사용할 때 제한된 수의 고객이 트래픽 분포에서 높은 차이를 보고했습니다.

다음 사항을 고려하십시오.

* [!DNL Target] 및 [!DNL Analytics] 호출의 순서가 잘못되어 분산 정도가 높아질 수 있습니다.

  [!DNL Target] 호출은 원본 페이지(리디렉션이 발생하는 위치) 및 대상 페이지(리디렉션이 끝나는 위치)에서 [!DNL Analytics] 호출보다 먼저 수행되어야 합니다.

* 리디렉션 오퍼가 A4T 리디렉션 활동에 사용되는지 확인합니다.
* 소스 페이지에 [!DNL Target]개의 위치 요청이 여러 개 있는 경우(리디렉션이 발생하는 경우), [!DNL Adobe]에서는 첫 번째 [!DNL Target] 위치 요청에서 리디렉션 활동을 실행하는 것이 좋습니다.

  첫 번째 [!DNL Target] 위치 요청에서 리디렉션 활동을 실행하면 다른 [!DNL Target] 위치 요청에서 활동 자격이 발생하고 보고서에서 카운트될 가능성이 줄어듭니다. 리디렉션된 방문자는 경험이 표시되지 않으므로 다른 활동의 보고서에서 계산되지 않아도 됩니다.

+++

+++ 원래 페이지 및 리디렉션 페이지에서 계산된 페이지 보기 횟수

at.js 버전 1.6.3 이상을 사용하는 경우 두 페이지에서 페이지 보기 수를 계산하는 것은 문제가 되지 않습니다. 이 경합 조건은 이전 버전을 사용하는 고객에게만 영향을 줍니다. [!DNL Target] 팀은 at.js의 현재 버전과 바로 전 버전, 이렇게 두 버전을 유지 관리합니다. [지원되는 버전](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}이 실행되고 있는지 확인하려면 at.js를 필요에 따라 업그레이드하십시오.

지원되지 않는 이전 버전의 at.js에서는 리디렉션이 첫 페이지에서 실행되기 전에 [!DNL Analytics] 호출이 실행되는 경합 조건이 발생할 수 있습니다. 이 경우 원래 페이지 및 리디렉션 페이지의 페이지 보기가 모두 카운트될 수 있습니다. 방문자가 이 첫 페이지를 실제로 &quot;본&quot; 적이 없는 경우 첫 페이지에 추가 페이지 보기가 표시됩니다.

권장되는 사례는 다음과 같습니다.

* 페이지에서 코드가 실행되는 위치로 인해 페이지 리디렉션의 속도를 높이려면 양식 기반 경험 작성기를 사용하여 리디렉션 활동을 작성하십시오.
* 리디렉션이 원래 페이지를 반환하는 기본 경험까지 모든 경험에 대해 리디렉션 오퍼를 만듭니다. 각 경험에 대한 리디렉션 오퍼를 만들면 잘못 계산되는 경우 모든 경험에서 발생합니다. 보고 및 분석은 여전히 테스트에 유효합니다.

기본(제어) 경험을 포함하여 활동의 모든 경험에 대해 리디렉션 오퍼를 사용하는 이유는 모든 경험에 동일한 조건을 적용하기 위해서입니다. 예를 들어 기본 경험에 리디렉션 오퍼가 없지만 다른 경험에 리디렉션 오퍼가 있는 경우 리디렉션 오퍼가 없는 경험의 속도가 고유한 이점이 있습니다.

리디렉션 오퍼는 테스트와 같은 임시 시나리오에만 권장됩니다. 리디렉션 오퍼는 개인화와 같은 영구 시나리오에 권장되지 않습니다. 우승자가 결정되면 리디렉션을 제거하여 페이지 로드 성능을 개선합니다.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-redirect-offers.md}}
