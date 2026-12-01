---
keywords: 고객 여정 분석;target용 고객 여정 분석;고객 여정 분석 보고 소스;target용 보고 소스로서의 고객 여정 분석;cja의 target 보고;Customer Journey Analytics의 target 보고
description: '[!DNL Adobe Customer Journey Analytics]에서 [!DNL Target] 보고를 사용하여 [!DNL Customer Journey Analytics] 전환 지표 및 대상 세그먼트를 기반으로 하는 활동을 만들고 [!DNL Customer Journey Analytics] 보고서를 사용하여 결과를 검사하십시오.'
title: '[!DNL Adobe Customer Journey Analytics]에서 [!DNL Target] 보고란 무엇입니까?'
feature: Integrations
role: User, Admin
level: Intermediate, Experienced
exl-id: 67b20bf6-ffbe-4220-9455-cb3886bb9227
TQID: https://experienceleague.adobe.com/bEwtqdwOsXyDbBUdxZKMl3I3LLTgxdxURvXjrfco-WI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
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
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1935'
ht-degree: 20%
---
# [!DNL Adobe Customer Journey Analytics]의 [!DNL Target] 보고

[Adobe Customer Journey Analytics](https://experienceleague.adobe.com/ko/docs/customer-journey-analytics){target=_blank}과(와) [!DNL Target] 간의 통합은 최적화 프로그램에 강력한 분석과 시간 절약에 유용한 도구를 제공합니다.

[!DNL Customer Journey Analytics]를 [!DNL Target]에 대한 보고 소스로 사용하는 경우의 주요 이점은 다음과 같습니다.

* 마케터가 언제든지 [!DNL Customer Journey Analytics] 성공 지표 또는 보고 세그먼트를 [!DNL Target] 활동 보고서에 동적으로 적용할 수 있습니다. 활동을 실행하기 전에 모든 항목을 지정할 필요는 없습니다.
* 마케터는 [실험 패널](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/panels/experimentation){target=_blank}과 같은 [!DNL Customer Journey Analytics] 기능을 사용하여 웹 사이트 개인화를 추가로 분석할 수 있습니다.
* 마케터는 [!DNL Adobe Journey Optimizer] 및 [!DNL Target]에 대한 단일 보고 소스를 가질 수 있습니다. 두 개인화 제품 모두 [!DNL Customer Journey Analytics]에 연결하여 웹 개인화를 보다 전체적으로 살펴볼 수 있습니다.

## 고려 사항

[!DNL Customer Journey Analytics] 및 [!DNL Target] 통합을 사용하기 전에 다음 정보를 고려하십시오.

>[!IMPORTANT]
>
>이 통합은 [[!UICONTROL Target용 Adobe Analytics]](/help/main/c-integrating-target-with-mac/a4t/a4t.md)(A4T)과 다릅니다. 구현 및 지원되는 활동 유형이 다릅니다. [!DNL Target] 활동에 이 통합을 사용하기 전에 이 문서를 완전히 읽어야 합니다.

* [!DNL Target]용 보고 소스로서의 [!DNL Customer Journey Analytics]를 사용하려면 귀하 및 귀사 모두 [!DNL Customer Journey Analytics] 및 [!DNL Target]에 대한 액세스 권한을 보유해야 합니다. 솔루션에 액세스해야 하는 경우 조직의 관리자 또는 계정 담당자에게 문의하십시오.
* [!DNL Customer Journey Analytics] 보고를 사용하여 [!DNL Target] 활동을 만들려면 [!DNL Target]에 &quot;[!UICONTROL 승인자]&quot; 또는 &#39;[!UICONTROL 편집기]&quot; 역할이 있어야 합니다.
  * [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905) 계정이 있는 경우 *사용자*&#x200B;에서 [역할 및 권한 지정](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions)을 참조하십시오.
  * [Target Premium](/help/main/c-intro/intro.md#premium) 계정이 있는 경우 *Enterprise 사용자 권한*&#x200B;에서 [역할 및 권한](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#roles-permissions)을 참조하십시오.

* [!DNL Customer Journey Analytics]을(를) 보고 소스로 사용하는 [!DNL Target] 활동을 설정하려면 [!DNL Adobe Experience Platform]의 역할에 속해야 합니다. 자세한 내용은 *데이터 설계자 및 엔지니어 자습서에서*&#x200B;권한 구성&#x200B;*의 [역할 추가 [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/ko/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/configure-permissions#add-a-role-in-adobe-experience-platform-requires-a-system-administrator-or-product-admin){target=_blank}를 참조하십시오.*
* 설정에 따라 활동별로 또는 조직 수준에서 보고가 변경될 수 있습니다. *Target의 보고 구성*&#x200B;에서 [Cloud 솔루션 보고](/help/main/administrating-target/reporting.md#solution)를 참조하십시오.
* 하나의 보고 소스 또는 다른 보고 소스를 사용하십시오. 여러 보고 소스에서 한 활동에 대한 데이터를 수집할 수 없습니다.
* [!DNL Customer Journey Analytics]를 보고 소스로 설정하면 보고용 샌드박스를 지정하라는 메시지가 표시됩니다. 수동 트래픽 분할 또는 [!UICONTROL 자동 할당]을 사용하는 A/B 활동의 경우 [!DNL Target]에서 데이터 보기와 [!DNL Customer Journey Analytics] 지표를 선택할 수도 있습니다. 이러한 선택 옵션은 [!UICONTROL 경험 타깃팅], [!UICONTROL 다변량 테스트] 또는 [!UICONTROL 권장 사항] 활동에 사용할 수 없습니다. 구성하는 동안 액세스 권한이 있는 샌드박스 및 데이터 보기만 표시됩니다.
* 기존의 모든 [!DNL Target] 활동은 [!DNL Target] 데이터 수집을 계속 사용하며 이 통합을 활성화해도 영향을 받지 않습니다.
* 이 통합을 사용하려면 기본 구현 방법에 [[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/ko/docs/experience-platform){target=_blank} 및 [!DNL Target]이(가) [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/ko/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}을(를) 통해 구현되었습니다.

  현재 [!DNL Adobe Experience Platform Web SDK]이(가) 구현되지 않은 경우 [[!DNL Adobe Analytics] 소스 연결](https://experienceleague.adobe.com/ko/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics)을 만들어 데이터를 [!DNL Adobe Experience Platform]&#x200B;(으)로 가져올 수도 있습니다. 이 메서드를 사용하려면 [!DNL Customer Journey Analytics]에서 사용하는 [!DNL Adobe Experience Platform] 샌드박스와 함께 [!DNL Analytics] 보고서 세트를 선택해야 합니다.

  ![보고 설정 대화 상자의 샌드박스 옵션](/help/main/c-integrating-target-with-mac/cja/assets/aep-sandbox.png)

  >[!NOTE]
  >
  >[!DNL Adobe Analytics] 원본 연결을 사용하는 경우 [!DNL Adobe Analytics]과(와) [!DNL Customer Journey Analytics]에 모두 보고서가 있습니다. 그러나 이 두 가지 솔루션 간에 알고리즘이 다르기 때문에 결과는 일치하지 않을 수 있습니다.

* 시기에 대한 질문이 있으면 *[!DNL Adobe Customer Analytics]안내서*&#x200B;의 *자주 묻는 질문*&#x200B;에서 [지연 고려 사항](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-faq#latency){target=_blank}을 참조하십시오.

## 지원되는 활동 유형 {#supported-activities}

[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/ko/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank} 또는 [at.js](https://experienceleague.adobe.com/ko/docs/target-dev/developer/client-side/at-js-implementation/overview){target=_blank} JavaScript 라이브러리를 사용할 때 다음 활동 유형이 지원됩니다.

| 활동 유형 | 지원됨? | 데이터 보기가 지원됩니까? |
|--- |--- |--- |
| [수동 트래픽 분할을 사용하는 A/B 활동](/help/main/c-activities/t-test-ab/test-ab.md) | 예 | 예 |
| [자동 할당을 사용하는 A/B 활동](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 예 | 예 |
| [자동 타겟팅을 사용하는 A/B 활동](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 아니요 | 아니오 |
| [경험 타겟팅(XT)](/help/main/c-activities/t-experience-target/experience-target.md) | 예 | 아니오 |
| [다변량 테스트(MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 예 | 아니오 |
| [Automated Personalization(AP) 활동](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 아니요 | 아니요 |
| [추천 활동](/help/main/c-recommendations/recommendations.md) | 예 | 아니오 |

[!UICONTROL 자동 타겟] 및 [!UICONTROL Automated Personalization] 활동은 아직 보고 소스로 [!DNL Customer Journey Analytics]을(를) 지원하지 않습니다.

## [!DNL Customer Journey Analytics]를 보고 소스로 사용하는 활동 만들기 {#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source}

[!DNL Customer Journey Analytics]를 보고 소스로 사용하는 [!DNL Target] 활동을 만드는 것은 일반 [!DNL Target] 활동을 설정하는 것과 유사합니다. 이 워크플로우는 [!UICONTROL 자동 할당] A/B 테스트를 포함하여 위 표의 지원되는 모든 활동 유형에 적용됩니다.

>[!TIP]
>
>[!DNL Target]이(가) 귀하의 계정에서 만든 모든 활동에 대해 [!DNL Customer Journey Analytics]에서 보고를 사용하도록 지정할 수도 있습니다(**[!UICONTROL 관리]** > **[!UICONTROL 보고]** > **[!UICONTROL 보고 Experience Cloud 솔루션]**). 자세한 내용은 [보고 구성 [!DNL Target]](/help/main/administrating-target/reporting.md#solution)에서 *Reporting Cloud 솔루션*&#x200B;을 참조하십시오.

1. **[!UICONTROL 활동]** 목록에서 **[!UICONTROL 활동 만들기]**&#x200B;를 클릭한 다음, 활동 유형(위의 [지원되는 활동 차트](#supported-activities)에 따라)을 선택하고 활동 설정을 시작합니다.

1. 세 부분으로 구성된 활동 만들기 워크플로의 **[!UICONTROL 목표 및 설정]** 페이지로 이동하면 **[!DNL Customer Journey Analytics]**&#x200B;을(를) 보고 소스로 선택합니다.

   ![Customer Journey Analytics를 보고 소스로 사용하는 옵션](/help/main/c-integrating-target-with-mac/cja/assets/cja-as-reporting-source.png)

   >[!NOTE]
   >
   >[!DNL Target] 활동이 라이브로 전환된 후에는 보고 소스를 변경할 수 없습니다.

1. [!DNL Customer Journey Analytics] 보고에 사용하는 데이터와 일치하는 [!DNL Adobe Experience Platform] 샌드박스를 선택하십시오. 이 드롭다운 목록에는 액세스할 수 있는 샌드박스만 표시됩니다. 액세스 권한이 있는 샌드박스 중 하나 이상이 목록에서 누락된 경우 해당 샌드박스에 액세스할 수 있는지 확인하십시오. 문제가 지속되면 [고객 지원 센터](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)에 문의하십시오.

   ![샌드박스 옵션 선택](/help/main/c-integrating-target-with-mac/cja/assets/sandbox.png)

1. 수동 트래픽 분할 또는 [!UICONTROL 자동 할당]을 사용하는 A/B 활동의 경우 **[!UICONTROL 데이터 보기]**&#x200B;를 선택하십시오. 데이터 보기는 [!DNL Customer Journey Analytics] 보고를 위한 [!DNL Analytics] 보고서 세트와 같은 기능을 합니다. 액세스 권한이 있는 선택한 샌드박스의 데이터 보기만 표시됩니다.

   [!UICONTROL 자동 할당] 활동에는 데이터 보기가 필요합니다. 수동 트래픽 분할이 있는 A/B 활동에는 선택 사항입니다.

   ➡️ [Adobe Customer Journey Analytics 설명서에서 데이터 보기에 대해 자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-dataviews/data-views)

1. 목표 지표를 지정합니다. 다음 옵션 중 하나를 선택합니다.

   * **[!UICONTROL 전환]**: 목표에 도달했음을 나타내기 위해 대상자가 수행해야 하는 작업을 선택합니다. [성공 지표에 대해 자세히 알아보세요](/help/main/c-activities/r-success-metrics/success-metrics.md).

   * **[!UICONTROL Customer Journey Analytics 지표 사용]**: 수동 트래픽 분할 또는 [!UICONTROL 자동 할당]을 사용하는 A/B 활동에만 사용할 수 있습니다. 선택한 데이터 보기에서 [!DNL Customer Journey Analytics] 지표 또는 계산된 지표를 선택합니다. 이 지표는 최적화 기준 역할을 합니다. 모델이 [!DNL Customer Journey Analytics] 데이터에 대해 실행되고 [!DNL Customer Journey Analytics] 보고에 사용된 것과 동일한 케이던스로 성능 데이터를 새로 고칩니다.

     [!UICONTROL 자동 할당] 활동에 지표가 필요합니다. 수동 트래픽 분할이 있는 A/B 활동에는 선택 사항입니다. 지표를 선택하는 경우 데이터 보기도 선택해야 합니다.

   ![목표 지표에서 Customer Journey Analytics 지표 옵션 사용](/help/main/c-integrating-target-with-mac/cja/assets/goal-metric.png)

1. **[!UICONTROL 저장 및 닫기]**&#x200B;를 클릭합니다.

## [!DNL Customer Journey Analytics] 연결 설정

[!DNL Target] 활동을 만든 후 보고를 위해 데이터를 가져오도록 [!DNL Customer Journey Analytics]을(를) 구성하십시오. 표준 [!DNL Customer Journey Analytics] 연결 워크플로를 따릅니다. 이미 연결을 설정한 경우 기존 연결을 사용하여 [데이터 보기 설정](#set-up-data-views)으로 건너뛸 수 있습니다.

1. [!DNL Customer Journey Analytics]에서 **[!UICONTROL 데이터 관리]** > **[!UICONTROL 연결]**(으)로 이동한 다음 **[!UICONTROL 새 연결 만들기]**&#x200B;를 클릭합니다.

   [!DNL Customer Journey Analytics]![&#128279;](/help/main/c-integrating-target-with-mac/cja/assets/create-connection.png)에서 새 연결 링크 만들기

1. 활동에 대해 선택한 동일한 [!DNL Adobe Experience Platform] 샌드박스를 포함하여 올바른 정보로 [연결 및 데이터 설정](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-connections/overview){target=_blank}을 구성하십시오.
1. 데이터스트림을 구성할 때 사용한 이벤트 데이터 세트를 추가합니다.
1. **[!UICONTROL Adobe Target 분류 이벤트]** 조회 데이터 세트를 추가한 다음 **[!UICONTROL 다음]**&#x200B;을 클릭합니다.

   ![Customer Journey Analytics의 데이터 세트 추가 대화 상자](/help/main/c-integrating-target-with-mac/cja/assets/add-datasets.png)

1. 이벤트 데이터 세트를 구성하십시오.

   자세한 내용은 *[!DNL Adobe Customer Journey Analytics]안내서*&#x200B;의 *연결 만들기*&#x200B;에서 [데이터 세트 추가 및 구성](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-connections/create-connection#add-dataset){target=_blank}을 참조하십시오.

1. [!UICONTROL Key] 필드를 &quot;key&quot;로 사용하고 [!UICONTROL Matching] 키 필드를 다음 경로로 사용하여 조회 데이터 세트를 구성합니다.

   ```
   _experience.decisioning.propositions.scopeDetails.correlationID
   ```

   ![Customer Journey Analytics의 Adobe Target 분류 이벤트 대화 상자](/help/main/c-integrating-target-with-mac/cja/assets/classifications-events.png)

1. **[!UICONTROL 데이터 세트 추가]**&#x200B;를 클릭한 다음, 다음 화면에서 **[!UICONTROL 저장]**&#x200B;을 클릭하여 연결을 완료합니다.

## 데이터 보기 설정 {#set-up-data-views}

만든 연결을 가리키는 데이터 보기를 [!DNL Customer Journey Analytics]에 설정합니다. 데이터 보기를 사용하면 연결 데이터를 분석 및 [!UICONTROL 실험] 패널에 올바르게 사용할 수 있습니다.

1. 데이터 보기를 설정하고 위에서 만든 연결을 가리키는지 확인합니다.

   자세한 내용은 *[!DNL Adobe Customer Journey Analytics]가이드의 [데이터 보기 만들기 또는 편집](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-dataviews/create-dataview){target=_blank}*&#x200B;을 참조하세요.

1. [!DNL Customer Journey Analytics]에서 [!DNL Target] 데이터를 올바르게 보려면 조회 데이터 세트에서 다음 필드를 차원([!UICONTROL 경험 ID] 및 [!UICONTROL 활동 ID] 포함)으로 추가하십시오.

   * [!UICONTROL 경험 이름]
   * [!UICONTROL 경험 ID]
   * [!UICONTROL 활동 이름]
   * [!UICONTROL 활동 ID]

   ![Customer Journey Analytics의 이름 및 ID 옵션](/help/main/c-integrating-target-with-mac/cja/assets/names-and-ids.png){width="600" zoomable="yes"}

1. [!DNL Customer Journey Analytics] 특성 지표가 방문자 여정에서 올바른 [!DNL Target] 경험에 도달하도록 하려면 [!UICONTROL 활동 이름] 및 [!UICONTROL 활동 ID] 차원에 대한 지속성을 구성하십시오.

   지속성이 구성되지 않으면 [!DNL Customer Journey Analytics]은(는) [!DNL Target] 경험과 동일한 이벤트에서 발생하는 지표만 연결합니다. 예를 들어 방문자가 홈 페이지에서 Target 경험을 보게 되면 이후 페이지의 구매에서 해당 방문자의 매출 지표는 Target 활동에 귀속되지 않습니다.

   지속성에 대한 자세한 내용은 [Adobe Customer Journey Analytics 설명서](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}를 참조하세요.

1. [!UICONTROL 실험] 패널에서 [!DNL Target] 차원을 사용하려면 다음 컨텍스트 레이블을 설정하십시오.

   * [!UICONTROL 활동 이름]의 경우 &quot;실험&quot;을 사용하십시오.
   * [!UICONTROL 경험 이름], &quot;실험 변형&quot;을 사용하십시오.

   ![실험 패널의 컨텍스트 레이블](/help/main/c-integrating-target-with-mac/cja/assets/context-labels.png){width="600" zoomable="yes"}

1. 다른 필드 설정을 완료한 다음 완료되면 **[!UICONTROL 저장 및 계속]**&#x200B;을 클릭합니다.

## [!DNL Customer Journey Analytics]에서 활동 보고서 만들기 및 보기

>[!BEGINSHADEBOX]

이 통합은 [!UICONTROL Target용 Adobe Analytics]&#x200B;(A4T)과 다릅니다.

* [!DNL Target]/[!DNL Customer Journey Analytics] 통합에는 A4T와 같은 미리 작성된 보고서가 포함되어 있지 않습니다. 활동 보고서는 [!DNL Customer Journey Analytics]에 작성되어야 합니다.

* 활동의 목표 지표를 선택할 때 [!UICONTROL CJA 지표 사용]을 선택하면 이 옵션은 특정 성공 지표를 정의해야 하는 시기를 유연하게 지정할 수 있습니다. [!UICONTROL 실험] 패널을 구성할 때 성공 지표가 선택됩니다. 상승도 및 신뢰도는 선택한 CJA 지표에서 계산됩니다.

>[!ENDSHADEBOX]

활동이 라이브되고 연결 및 데이터 보기 설정이 완료되면 [!DNL Customer Journey Analytics]에서 보고 데이터를 사용할 수 있습니다. [!DNL Target]에 있는 활동의 **[!UICONTROL 보고서]** 탭에서 **[!UICONTROL Customer Journey Analytics에서 보기]**&#x200B;를 사용하여 [!DNL Customer Journey Analytics]을(를) 열어 분석하십시오. 현재 이 링크를 클릭하면 [!DNL Customer Journey Analytics] 홈 랜딩 페이지로 리디렉션됩니다.

![CJA 보고 링크](/help/main/c-integrating-target-with-mac/cja/assets/report-link.png)

1. [!DNL Customer Journey Analytics]에서 실험 패널을 만든 다음 **[!UICONTROL 실험]** 드롭다운 메뉴에서 활동을 선택합니다.

   자세한 내용은 [실험 패널](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/panels/experimentation?lang=en#use){target=_blank} 설명서를 참조하세요.

   ![Customer Journey Analytics의 실험 패널](/help/main/c-integrating-target-with-mac/cja/assets/experimentation-panel.png)

   >[!IMPORTANT]
   >
   >활동이 [!UICONTROL 실험] 드롭다운 목록에 표시되지 않는 경우 올바른 데이터 보기가 선택되어 있고 [!DNL Target] 차원에 필요한 컨텍스트 레이블이 포함되어 있는지 확인하십시오([데이터 보기 설정](https://experienceleague.adobe.com/ko/docs/target/using/integrate/cja/target-reporting-in-cja#set-up-data-views){target=_blank}의 3단계 참조).

1. **[!UICONTROL 작성]**&#x200B;을 클릭합니다.

   [!UICONTROL 실험] 패널은 실험의 성과를 더 잘 이해할 수 있도록 풍부한 데이터 및 시각화를 반환합니다. 자세한 내용은 *[!DNL Customer Journey Analytics]* 안내서의 *실험 패널*&#x200B;에서 [[!UICONTROL 패널 출력]](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/panels/experimentation#panel-output){target=_blank}을 참조하세요.

   ![실험](/help/main/c-integrating-target-with-mac/cja/assets/experimentation.png)

[!UICONTROL 실험] 패널에 성공 지표, [!UICONTROL 전환], [!UICONTROL 상승도] 및 [!UICONTROL 신뢰도] 열에 대한 0이 표시되면 [!DNL Target] 활동과 동일한 이벤트에서 성공 지표가 발생하지 않을 수 있습니다. [!DNL Target] 차원에 대해 [지속성](#set-up-data-views)을 사용할지 여부와 사용 사례에 적합한지 여부를 검토하십시오. 자세한 내용은 [지속성](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}을 참조하십시오.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-cja-target-reporting-in-cja.md}}
