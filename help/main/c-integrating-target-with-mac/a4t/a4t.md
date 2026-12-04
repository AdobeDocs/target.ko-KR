---
keywords: A4T;Analytics;Analytics for Target;Analytics 보고 소스;Target용 보고 소스로서의 Adobe Analytics;atjs;at.js;Adobe Experience Platform Web SDK;Platform Web SDK;Platform SDK
description: '[!DNL Target] (A4T)용 [!DNL Analytics]을(를) 사용하여 [!DNL Analytics] 전환 지표 및 대상 세그먼트를 기반으로 하는 활동을 만들고 [!DNL Analytics] 보고서를 사용하여 결과를 검사하십시오.'
title: A4T 시작
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 17%
---
# A4T 시작 {#get-started-a4t}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Analytics for Target]&#x200B;(A4T)이 무엇인지, 활동 보고에 어떤 영향을 주는지, 어떤 활동 유형에서 이를 지원하는지, A4T 보고서가 [!DNL Target]에 어떻게 표시되는지 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Analytics for Target]&#x200B;(A4T)은 [!DNL Target] 활동이 [!DNL Analytics] 전환 지표 및 대상 세그먼트를 사용하도록 허용하고 [!DNL Analytics] 보고서에서 결과를 검사할 수 있는 솔루션 간 통합입니다. [!DNL Analytics]이(가) 활동의 보고 소스인 경우 해당 활동의 보고 및 세분화는 전적으로 [!DNL Analytics] 데이터 수집에 따라 다릅니다.

## 개요 {#section_92B66069210C40DBA937790E8CC596CF}

[!DNL Analytics]과(와) [!DNL Target] 사이의 [!DNL Analytics for Target] 통합은 최적화 프로그램에 분석 및 시간 절약 도구를 제공합니다.

[!DNL Target]에서 [!DNL Analytics] 데이터를 사용하면 다음과 같은 세 가지 주요 이점이 있습니다.

* 마케터는 언제든지 [!DNL Target] 활동 보고서에 [!DNL Analytics] 성공 지표 또는 보고 세그먼트를 적용할 수 있으므로 활동을 실행하기 전에 모든 항목을 지정할 필요는 없습니다.
* 단일 데이터 소스는 데이터가 두 개의 개별 시스템에서 수집될 때 발생하는 분산을 제거합니다.
* 기존 [!DNL Analytics] 구현은 필요한 모든 데이터를 수집하므로 보고서에 필요한 데이터를 수집하기 위해 페이지에서 mbox를 구현할 필요는 없습니다.

사용자 지정 및 계산된 지표를 포함한 모든 [!DNL Analytics] 지표는 [!DNL Target] 및 [!DNL Analytics]의 **[!UICONTROL Target 활동]** 보고서에서 사용할 수 있습니다. 유일한 예외는 지원되지 않는 **[!UICONTROL 상승도 및 신뢰도]**&#x200B;에 대한 계산된 지표입니다. [!DNL Analytics]에서 사용할 수 있는 모든 세그먼트를 두 솔루션에 적용할 수 있습니다. 지표 또는 대상은 활동이 시작된 후 또는 완료된 후에도 [!DNL Target]의 보고서에 적용할 수 있습니다.

분류 기간이 경과하면 웹 사이트에서 데이터가 수집된 후 약 1시간 후에 이 보고서에 데이터가 표시됩니다. 보고서의 모든 지표, 세그먼트 및 값은 활동이 설정될 때 선택된 보고서 세트에서 가져옵니다.

at.js 및 [!DNL Adobe Experience Platform Web SDK]을(를) 통한 A4T 구현은 [Analytics for [!DNL Target] 구현](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)에 설명되어 있습니다.

## 고려 사항 {#a4t-considerations}

A4T를 활동의 보고 소스로 사용하기 전에 다음 사항을 검토하십시오.

* [!DNL Target]의 보고 소스로 [!DNL Analytics]을(를) 사용하려면 사용자와 회사가 모두 [!DNL Analytics] 및 [!DNL Target]에 액세스할 수 있어야 합니다. 솔루션을 얻으려면 [계정 담당자에게 문의](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB)하세요.
* 보고 소스는 각 활동에 대해 설정됩니다. [!DNL Target]은(는) 보고를 위해 데이터를 계속 수집하므로 활동이 [!DNL Target]에서 수집한 데이터를 기반으로 하는 경우 [!DNL Target] 데이터를 계속 사용할 수 있습니다.
* 각 활동에서는 단일 보고 소스를 사용합니다. 두 소스에서 동일한 활동에 대한 데이터를 수집할 수 없습니다.
* A4T를 사용하면 활동에 사용할 수 있는 모든 성공 지표는 [!DNL Analytics] 지표입니다. 그러나 at.js를 사용하면 목표 지표는 mbox 호출을 기반으로 할 수 있습니다. 예를 들어 [!DNL Target]의 기본 클릭 추적 기능을 A4T와 함께 사용할 수 있으므로 [!DNL Analytics] 클릭 추적 코드를 구현하지 않아도 됩니다.
* [!DNL Target] UI에서 A4T 활동 보고에 [!DNL Analytics]개의 데이터가 표시됩니다. 예를 들어 **[!UICONTROL 방문자]** 지표는 [!DNL Analytics] **[!UICONTROL 방문자]** 지표이며 [!DNL Target] **[!UICONTROL 방문자]** 지표는 아닙니다. 이제 **[!UICONTROL 참여자]**&#x200B;라고 합니다. 이 차이는 기본 트래픽 지표(**[!UICONTROL 방문자]**, **[!UICONTROL 방문 횟수]**, **[!UICONTROL 페이지 보기 수]**) 및 전환 지표에 가장 중요합니다.
* 기존 [!DNL Target] 활동은 [!DNL Target] 데이터 수집을 계속 사용하며 A4T를 사용해도 영향을 받지 않습니다.
* 활동은 A4T에서 하나의 mbox 기반 지표만 사용할 수 있습니다.
* [!DNL Target]에서 [!DNL Analytics]&#x200B;(으)로의 서버 간 호출이 [!DNL Analytics]&#x200B;(으)로 활동 및 경험 정보를 보냅니다. 통합에서 [!DNL Target] 또는 [!DNL Analytics]에 대한 서버 호출을 추가하지 않습니다.

  경우에 따라 [!DNL Target]에서 [!DNL Analytics]&#x200B;(으)로의 분류가 실패하여 활동이 [!DNL Analytics]의 데이터를 표시하지 않습니다. 문제 해결은 [Analytics 및 Target 통합 문제 해결(A4T)](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)을 참조하십시오. 추가 지원이 필요하면 [클라이언트 지원 팀에 문의](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB)하십시오.

## 지원되는 활동 유형 {#section_F487896214BF4803AF78C552EF1669AA}

다음 표에는 [!DNL Adobe Experience Platform Web SDK] 또는 at.js와 함께 A4T를 지원하는 활동 유형이 나와 있습니다.

| 활동 유형 | A4T 호환 가능 | 참고 |
|--- |--- |--- |
| [수동 트래픽 분할을 사용하는 A/B 활동](/help/main/c-activities/t-test-ab/test-ab.md) | 예 |  |
| [자동 할당을 사용하는 A/B 활동](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 예 | [자동 할당 및 자동 타겟팅 활동에 대한 A4T 지원](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)을 참조하십시오. |
| [자동 타겟팅을 사용하는 A/B 활동](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 예 | 자동 타겟 활동에 대한 A4T 지원은 [!DNL Platform Web SDK] 및 at.js 모두에서 사용할 수 있습니다. |
| [경험 타겟팅(XT)](/help/main/c-activities/t-experience-target/experience-target.md) | 예 |  |
| [다변량 테스트(MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 예 | **[!UICONTROL 요소 기여도]** 보고서에 mbox 기반 목표 지표가 필요합니다. **[!UICONTROL 요소 기여도]** 보고서는 현재 [!DNL Analytics] 지표를 지원하지 않습니다. |
| [Automated Personalization(AP) 활동](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 아니요 |  |
| [추천 활동](/help/main/c-recommendations/recommendations.md) | 예 |  |
| [리디렉션 오퍼를 사용하는 모든 활동](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | 예 |  |

일부 활동 유형에서는 아직 A4T를 지원하지 않으므로 `orderConfirmPage` mbox와 같은 중요한 전환 mbox를 유지하거나 구현하십시오.

## A4T 보고서의 예 {#section_F0A43A1CB2F04E8282B909E4D7034361}

A4T 보고서는 [!DNL Target]에서 사용할 수 있으며 [!DNL Analytics]에서도 열 수 있습니다.

[!DNL Target]에서 A4T 보고서를 보려면 **[!UICONTROL 활동]**&#x200B;을 클릭하고 [!DNL Analytics]을(를) 보고 소스로 사용하는 활동을 클릭한 다음 **[!UICONTROL 보고서]** 탭을 클릭하십시오.

>[!NOTE]
>
>**[!UICONTROL 활동]** 페이지 상단의 **[!UICONTROL 보고 Source]** 드롭다운 목록에는 A4T를 사용하는 활동만 표시됩니다.

보고서의 **[!UICONTROL 표 보기]**&#x200B;와 **[!UICONTROL 그래프 보기]** 사이를 전환하려면 보고서의 오른쪽 상단에 있는 해당 아이콘을 클릭합니다.

다음 그림은 사용 가능한 [!DNL Analytics]개의 목표 지표를 표시하는 **[!UICONTROL 보고서 지표]** 드롭다운 목록과 함께 A4T 보고서의 **[!UICONTROL 그래프 보기]**&#x200B;를 보여 줍니다.

Analytics 목표 지표 목록에서 보고서 지표 드롭다운 목록이 열려 있는 A4T 보고서의 ![그래프 보기](assets/a4t_report_graph2.png)

다음 그림은 A4T 보고서의 **[!UICONTROL 표 보기]**&#x200B;를 보여줍니다.

![각 경험에 대한 고유 방문자 수, 전환율, 상승도 및 신뢰도 열이 있는 A4T 보고서의 표 보기](assets/a4t_report_graph1.png)

[!DNL Target] 대신 [!DNL Analytics]에서 보고서를 보려면 보고서 상단의 **[!UICONTROL Analytics에서 보기]**&#x200B;를 클릭하십시오.

## 분석 자습서에 대한 우수 사례 {#section_3438E6E77A464424B717A4FD333B84B2}

[!DNL Adobe Experience League]에서 제공한 [Analytics &amp; Target: 분석 모범 사례](https://express.adobe.com/page/Lo3Spm4oBOvwF/) 자습서에서는 A4T 데이터 분석을 다룹니다.

## 교육 비디오

다음 비디오에는 이 페이지의 개념에 대한 자세한 정보가 포함되어 있습니다.

### Analytics for Adobe Target(A4T) (4:32) ![개요 배지](/help/main/assets/overview.png)

이 비디오에서는 [!DNL Target]에서 [!DNL Analytics]을(를) 보고 소스로 사용하여 최적화 프로그램의 분석을 추진하는 방법에 대해 설명합니다. 여기에는 다음이 포함됩니다.

* A4T 정의 및 사용 이유
* A4T 작동 방식
* A4T의 사전 요구 사항

>[!VIDEO](https://video.tv.adobe.com/v/3421728?captions=kor)

### Analytics/Adobe Target 통합(A4T) (40:33) ![튜토리얼 배지](/help/main/assets/tutorial.png)

이 비디오는 Adobe 고객 지원 팀에서 진행한 이니셔티브인 &quot;[운영 시간](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7)&quot; 기록입니다. 여기에는 다음이 포함됩니다.

* 통합을 설정하고 작동하는지 확인하는 방법
* 통합 작동 방식
* Analytics에서 사용할 이상적인 보고서
* A4T와 관련된 일반적인 질문에 대한 답변

[Analytics/Target 통합(A4T) 운영 시간](https://helpx.adobe.com/kr/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* [Analytics for [!DNL Target] 구현](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md): at.js 및 Platform Web SDK에 대한 구현 정보가 포함되어 있습니다.
>* [리디렉션 오퍼 - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [Adobe Experience Platform Web SDK 개요](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=ko): Platform Web SDK에 대한 개요 정보가 포함되어 있습니다.
>* [Target 개요](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=ko): [!DNL Target] 및 [!DNL Platform Web SDK]와 관련된 정보가 포함되어 있습니다.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
