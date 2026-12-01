---
keywords: spa vec;반응;각;react.js;spa 시각적 경험 작성기;spa 경험 작성기 선택 사항;단일 페이지 앱;단일-페이지-앱;spa;모바일 경험 선택 사항;Target 보기
description: Adobe [!DNL Target]에서 SPA VEC를 사용하여 지속적인 개발에 의존하지 않고 자체적인 방식으로 SPA에 대한 테스트를 만들고 콘텐츠를 개인화하는 방법에 대해 알아봅니다.
title: SPA 시각적 경험 작성기 시작
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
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
source-wordcount: '1030'
ht-degree: 13%
---
# SPA 시각적 경험 작성기 시작 {#spa-vec}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target] **[!UICONTROL 시각적 경험 작성기]**(VEC)를 사용하여 단일 페이지 애플리케이션에서 A/B 테스트 및 경험 타깃팅 활동을 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 시각적 경험 작성기]**(VEC)는 마케터에게 [!DNL Adobe Target]의 글로벌 mbox를 통해 기존의 다중 페이지 애플리케이션에서 활동을 만들고 경험을 개인화할 수 있는 DIY 방법을 제공합니다. 이 접근 방식은 다음 다이어그램에 표시된 대로 지연을 초래하는 페이지 로드 시 또는 후속 서버 호출을 통해 오퍼를 검색하는 데 의존합니다. 단일 페이지 애플리케이션(SPA)의 경우, 이 지연 시간은 사용자 경험과 애플리케이션 성능을 저하시킵니다.

![기존 라이프사이클과 SPA 라이프사이클 비교](/help/main/c-experiences/assets/trad-vs-spa.png)

SPA용 VEC를 사용하면 마케터가 지속적인 개발에 의존하지 않고 SPA에서 테스트를 만들고 콘텐츠를 개인화할 수 있습니다. React 및 Angular과 같이 인기 있는 프레임워크의 [A/B 테스트](/help/main/c-activities/t-test-ab/test-ab.md) 및 [경험 타깃팅](/help/main/c-activities/t-experience-target/experience-target.md)(XT) 활동을 만드는 데 사용할 수 있습니다.

## 보기 및 단일 페이지 애플리케이션 {#spa-views}

SPA용 VEC는 &quot;보기&quot;라는 개념(예: SPA 경험을 함께 구성하는 시각적 요소의 논리 그룹)을 사용합니다. SPA는 사용자 상호 작용에 따라 URL 대신 보기를 통해 전환되는 것으로 간주됩니다. 보기는 전체 사이트 또는 사이트 내의 시각적 요소 그룹을 나타낼 수 있습니다.

다음 표에는 React에 구현된 가상의 전자 상거래 사이트의 예제 보기가 나와 있습니다. 링크는 새 브라우저 탭에서 데모 사이트를 엽니다.

<table>
<thead><tr><th>페이지</th><th>보기에 포함되는 항목</th><th>이름 보기</th><th>예</th></tr></thead>
<tbody>
<tr><td>홈 사이트</td><td>전체 홈 사이트에는 부활절 판매와 최신 제품을 홍보하는 영웅 이미지가 포함되어 있습니다.</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="홈 사이트 스크린샷" width="600"></td></tr>
<tr><td>제품 사이트</td><td>전체 제품 페이지 또는 네 개의 제품이 보기로 그룹화될 때 해당 페이지에 표시됩니다.</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="제품 사이트 스크린샷" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="4개의 제품이 보기로 그룹화된 제품 사이트 스크린샷" width="600"></td></tr>
<tr><td><strong>추가 로드</strong>를 클릭한 후 제품 사이트</td><td>제품의 두 번째 행만 표시합니다. URL은 변경되지 않습니다.</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="두 번째 제품 행이 있는 제품 사이트 스크린샷" width="600"></td></tr>
<tr><td>체크아웃</td><td>배달 옵션(일반 배달 또는 빠른 배달).</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="체크아웃 스크린샷" width="600"></td></tr>
<tr><td><strong>일반 배달</strong>이 선택된 체크아웃</td><td>각 게재 환경 설정에 대해 하나의 보기를 선택하여 선택에 따라 콘텐츠를 개인화합니다.</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="일반 배달이 선택된 체크아웃 스크린샷" width="600"></td></tr>
<tr><td><strong>빠른 배달</strong>(으)로 체크아웃 선택됨</td><td>각 게재 환경 설정에 대해 하나의 보기를 선택하여 선택에 따라 콘텐츠를 개인화합니다.</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="빠른 배달이 선택된 체크아웃 스크린샷" width="600"></td></tr>
</tbody>
</table>

이 보기를 통해 마케터는 **[!UICONTROL 빠른 배달]**&#x200B;을(를) 선택할 때 단추 색상을 파란색에서 빨간색으로 변경하면 두 배달 옵션 모두에 대해 단추를 파란색으로 유지하는 것과 비교하여 전환이 증가하는지 여부를 확인하기 위해 A/B 테스트를 실행할 수 있습니다.

## SPA VEC 설정 및 사용 {#spa-vec-workflow}

SPA에서 VEC를 사용하려면 일회용 개발자 설정 후 마케터가 활동을 만드는 작업이 포함됩니다. 다음 페이지에서는 개발자 설정 및 고급 시나리오에 대해 설명하고 다음 섹션에서는 활동을 만드는 방법에 대해 설명합니다.

* [SPA VEC에 대한 보기 구현](/help/main/c-experiences/spa-implement-views.md): at.js 2.x를 설치하고 각 보기에 대해 `triggerView()`을(를) 호출합니다.
* [SPA VEC의 고급 항목](/help/main/c-experiences/spa-advanced-topics.md): 최신 프로필 데이터로 보기를 검색하고, Analytics for Target(A4T)을 사용하고, 페이지 전달 설정을 구성합니다.

## VEC에서 활동 만들기 {#create-spa-activities}

매개 변수로 전달된 보기 이름을 사용하여 SPA에서 `adobe.target.triggerView()`이(가) 구현되면(SPA VEC에 대한 [보기 구현](/help/main/c-experiences/spa-implement-views.md) 참조) VEC가 이러한 보기를 감지하고 사용자가 A/B 또는 XT 활동에 대한 작업 및 수정 사항을 만들 수 있습니다.

>[!NOTE]
>
>SPA용 VEC는 일반 웹 페이지에서 사용되는 VEC와 동일합니다. `triggerView()`을(를) 구현하는 SPA를 열면 추가 기능을 사용할 수 있습니다.

[수정 사항](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) 패널 및 작업에 대한 두 가지 개선 사항을 통해 VEC가 SPA에서 작동할 수 있습니다.

* **수정 패널:** **[!UICONTROL 수정 사항]** 패널은 보기에 대해 만들어진 작업을 캡처하고 해당 보기에서 보기의 모든 작업을 그룹화합니다.
* **작업:** 작업을 클릭하면 작업이 적용되는 사이트의 요소가 강조 표시됩니다. 보기에서 만든 각 작업에는 **[!UICONTROL 자세히]**(**...**)과 함께 열리는 메뉴가 있습니다. 버튼, 다음 스크린샷에 표시된 옵션

![수정 사항 패널](/help/main/c-experiences/assets/modifications.png)

| 옵션 | 설명 |
| --- | --- |
| 정보 | 작업의 세부 사항을 표시합니다. |
| 편집 | 작업의 속성을 직접 편집합니다. |
| 더 많은 보기에 적용 | **[!UICONTROL 수정]** 패널에 있는 하나 이상의 보기에 작업을 적용하거나 VEC에서 탐색되고 이동한 하나 이상의 보기에 작업을 적용합니다. 작업이 **[!UICONTROL 수정]** 패널에 있지 않아도 됩니다.<br>**참고**: 이 작업 후 **[!UICONTROL 찾아보기]**&#x200B;를 사용하여 VEC의 보기로 이동하여 작업이 유효한지 확인하십시오. 작업을 보기에 적용할 수 없는 경우 오류가 표시됩니다. |
| 수정 사항 삭제 | 작업을 삭제합니다. |

>[!NOTE]
>
>많은 작업은 VEC에 페이지가 로드되기 전에 또는 페이지 로드가 실패할 경우에도 수행할 수 있습니다. 사이트가 로드되기 전에 편집할 수 없는 작업은 인터페이스에서 비활성화됩니다.

고급 시나리오가 필요하면 [SPA VEC에 대한 고급 항목](/help/main/c-experiences/spa-advanced-topics.md)을 참조하십시오.

## 지원되는 활동

| 활동 유형 | 지원됨? |
| --- | --- |
| [A/B 테스트](/help/main/c-activities/t-test-ab/test-ab.md) | 예 |
| A/B 테스트 및 경험 타기팅(XT) 활동에서 [오퍼로서의 권장 사항](/help/main/c-recommendations/recommendations-as-an-offer.md)<br> | 예 |
| [자동 할당](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 예 |
| [경험 타깃팅](/help/main/c-activities/t-experience-target/experience-target.md) | 예 |
| [다변량 테스트](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 아니오 |
| [자동 타깃팅](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 아니오 |
| [자동화된 개인화](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 아니오 |
| [권장 사항](/help/main/c-recommendations/recommendations.md) | 아니오 |

SPA VEC는 자동 타겟을 지원하지 않지만, 자동 타겟 A/B 활동은 at.js 2.x가 설치되어 있고 `triggerView()`이(가) 구현된 사이트에서 계속 실행할 수 있습니다.

## 지원되는 통합

| 통합 | 지원됨? |
| --- | --- |
| [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) | 예 |
| [Experience Cloud 대상자](/help/main/c-integrating-target-with-mac/mmp.md) | 예 |
| [고객 속성](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=ko){target=_blank} | 예 |
| [AEM 경험 구성요소](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) | 예 |

## 지원되는 기능 {#supported-features}

| 기능 | 지원됨? |
| --- | --- |
| [작업 공간 및 속성](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) | 예 |
| [QA 링크](/help/main/c-activities/c-activity-qa/activity-qa.md) | 예 |
| [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md) | 아니오 |
| [사용자 지정 코드](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) | 예 |
| [VEC 선택 사항](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) | 모든 |
| [클릭 추적](/help/main/c-activities/r-success-metrics/click-tracking.md) | 예 |
| [여러 활동 전달](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) | 예 |

## 교육 비디오: Adobe Target에서의 SPA용 VEC 사용

>[!VIDEO](https://video.tv.adobe.com/v/34786?captions=kor)

자세한 내용은 [Adobe Target에서 SPA VEC(단일 페이지 애플리케이션용 시각적 경험 작성기) 사용](https://helpx.adobe.com/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html)을 참조하십시오.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}
