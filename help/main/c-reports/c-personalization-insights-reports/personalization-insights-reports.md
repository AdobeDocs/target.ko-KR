---
keywords: 타기팅;AP 보고서;자동화된 개인화 보고서;자동 타깃;자동 타깃;자동 타깃 보고서;자동 타깃 보고서;개인화;인사이트;자동화된 세그먼트;faq;자주 묻는 질문;중요 속성
description: Automated Personalization(AP) 및 자동 타겟(AT) 활동용 전문 보고서 - 자동화된 세그먼트와 중요 속성을 사용하는 방법에 대해 알아봅니다.
title: Personalization 인사이트 보고서는 어떻게 사용합니까?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ko#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 19%
---

# [!UICONTROL Personalization 인사이트] 보고서 시작 {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**이 페이지에서:** **[!UICONTROL Personalization Insights]** 보고서에 표시되는 내용, 사용 가능한 시간, 액세스하는 방법, 표시된 특성을 해석하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

두 개의 전문 보고서는 **[!UICONTROL AP(Automated Personalization]**) 및 AT(Auto-Target **) 활동인 [**&#x200B;[!UICONTROL 자동화된 세그먼트] **&#x200B; 보고서](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) 및 [**&#x200B;[!UICONTROL 중요 특성&#x200B;]&#x200B;**보고서](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)의 사용자가 사용할 수 있습니다.** AP 및 AT 활동 이면의 [!DNL Target] 개인화 모델이 방문자 트래픽을 개인화하는 방법에 대한 자세한 정보를 제공합니다. [Random Forest 알고리즘](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)은(는) 이러한 모델의 기본입니다.

두 개의 **[!UICONTROL Personalization Insights]** 보고서를 사용할 수 있습니다.

| 보고서 | 세부 사항 |
|--- |--- |
| **[!UICONTROL 자동화된 세그먼트]** | 다른 방문자가 AP 또는 AT 활동의 오퍼와 경험에 다르게 응답합니다. 이 보고서는 [!DNL Target] 개인화 모델에서 정의한 다양한 자동화된 세그먼트가 활동의 오퍼 및 경험에 응답하는 방식을 보여 줍니다. |
| **[!UICONTROL 중요 속성]** | 다른 활동에서 다른 속성은 모델이 개인화를 결정하는 방법에 대해 더 중요하거나 덜 중요합니다. 이 보고서는 모델 및 모델의 상대적 중요도에 영향을 미친 주요 속성을 보여 줍니다. |

보고서는 [!DNL Target] 개인화 모델이 어떤 콘텐츠에 어떤 방문자를 보내기로 결정했는지 설명합니다. 이러한 이유로 AP 또는 AT 활동에서 제공하는 모든 트래픽의 하위 세그먼트인 개인화 모델을 사용한 트래픽만 반영합니다. 보고서는 전체 승자 모델에서 제공하는 제어 트래픽 또는 트래픽을 고려하지 않습니다.

## 고려 사항

**[!UICONTROL Personalization Insights]** 보고서를 사용할 때는 다음 사항을 고려하십시오.

* AP 및 AT 활동은 [[!DNL Target Premium] 솔루션](/help/main/c-intro/intro.md#premium)의 일부로 사용할 수 있습니다. [!DNL Target Premium] 라이센스가 없는 [!DNL Target Standard]에는 포함되지 않습니다.

* **[!UICONTROL Personalization 인사이트]** 보고서는 다음과 같이 구성된 AP 및 AT 활동에만 사용할 수 있습니다.

  * [!DNL Target] 보고 > **[!UICONTROL 전환]**

    예:

    ![Target 보고 > 전환](/help/main/c-reports/assets/conversion.png)

  * [!DNL Analytics] 보고 > [!DNL Conversion]

    예:

    ![분석 보고 > 전환](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * [!DNL Analytics] 보고 > **[!UICONTROL Analytics 지표 사용]** > **[!UICONTROL 방문 전환율 최대화]**

    예:

    ![Analytics 지표 사용 > 방문 전환율 최대화](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* 활동이 이미 활성화된 후에 수익에서 전환하도록 최적화 목표가 변경된 활동도 지원되지 않습니다.

* **[!UICONTROL Personalization 인사이트]** 보고서는 **[!UICONTROL 보고서 지표]** 드롭다운 목록에서 **[!UICONTROL 기본 목표]**&#x200B;를 선택한 경우에만 사용할 수 있습니다.

* **[!UICONTROL Personalization Insights]** 보고서는 [기본 환경](/help/main/administrating-target/hosts.md)에서만 지원됩니다.

* **[!UICONTROL Personalization 인사이트]** 보고서는 **[!UICONTROL Live]** 상태이고 적어도 15일 동안 활성화되어 트래픽을 받는 활동에 대해서만 생성됩니다.

## 보고서 액세스 {#access-the-reports}

두 보고서는 활동이 활성화된 후 15일 후에 해당 활동의 **[!UICONTROL 보고서]** 탭에서 사용할 수 있습니다.

1. **[!UICONTROL 활동]**&#x200B;을 클릭한 다음, 목록에서 원하는 [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) 또는 [자동 타겟](/help/main/c-activities/auto-target/auto-target-to-optimize.md) 활동을 클릭합니다.

   긴 활동 목록을 필터링하려면 [보고서 표시](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)를 참조하세요.

1. **[!UICONTROL 보고서를 클릭합니다]**.

   ![Target 보고 > 전환](/help/main/c-reports/assets/personalize_report.png)

1. 활동의 성능에 대한 정보를 제공하는 [Automated Personalization 요약](/help/main/c-reports/personalization-reports/reports-ap.md) 또는 [자동 타겟 요약](/help/main/c-reports/personalization-reports/auto-target-summary-report.md) 보고서가 첫 번째 화면 아이콘으로 표시됩니다. 두 개의 추가 아이콘은 두 개의 **[!UICONTROL Personalization Insights]** 보고서를 나타냅니다. **[!UICONTROL 자동화된 세그먼트]**( ![자동화된 세그먼트 보고서](/help/main/assets/icons/AutomatedSegment.svg)) 및 **[!UICONTROL 중요 특성]**( ![중요 특성 아이콘](/help/main/assets/icons/ViewList.svg)). **[!UICONTROL 자동 타겟]**&#x200B;에는 **[!UICONTROL 요약]** 보고서의 그래픽 보기를 위한 추가 그래프 아이콘이 있습니다.

   >[!IMPORTANT]
   >
   >**[!UICONTROL Personalization 인사이트]** 보고서는 활동을 활성화한 후 적어도 15일 이후에나 사용할 수 있습니다. 이 초기 기간 동안에는 보고서에 액세스하거나 해당 아이콘을 클릭할 수 없습니다. 15일 이후에는 활동에 개인화된 트래픽이 충분하다고 가정하여 보고서를 사용할 수 있습니다.

   ![Target 보고 > 전환](/help/main/c-reports/assets/personalize_report_2.png)

1. 활동을 활성화한 후 15일이 지나면 보려는 보고서의 아이콘을 클릭합니다.

1. 원하는 날짜 범위를 선택합니다.

   **[!UICONTROL 요약]** 보고서(성과 보고)와 달리 **[!UICONTROL Personalization 인사이트]**&#x200B;는 고정 날짜 범위에서만 사용할 수 있으며, 이 범위는 **[!UICONTROL 날짜 범위 사전 설정]** 드롭다운 목록에서 액세스할 수 있습니다. 이러한 고정 날짜 범위를 사용하면 **[!UICONTROL 개인화 인사이트]**&#x200B;에서 사용자 활동의 단기 패턴에서 인사이트를 파생할 가능성을 줄이기 위해 충분히 큰 데이터 범위를 사용할 수 있습니다.

   날짜 범위에 대해 **종료 날짜**&#x200B;와 **기간** 설정을 선택할 수 있습니다. **시작** 날짜는 종료 날짜 및 기간에 대한 선택 사항에 따라 자동으로 변경되므로 회색으로 표시됩니다.

1. 보고서 데이터를 검토합니다.

1. (선택 사항) Excel 및 기타 도구에서 분석할 [CSV 형식으로 보고서를 다운로드](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar)하려면 **[!UICONTROL 다운로드]**( ![다운로드 아이콘](/help/main/assets/icons/Download.svg)) 아이콘을 클릭합니다.

   UI의 보고서에는 선택 정보가 포함되어 있지만 CSV 다운로드에는 추가 세부 정보가 포함되어 있습니다. 각 보고서의 세부 사항은 자체 페이지에 설명되어 있습니다.

## [!UICONTROL Personalization Insights]의 특성 해석 {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

AP 또는 AT 모델에서 사용되는 **[!UICONTROL Personalization Insights]** 보고서에 두 가지 유형의 특성이 있습니다.

* **Target에서 자동으로 수집한 특성:** [!DNL Target]은(는) 기본 데이터 집합을 사용하여 **[!UICONTROL Personalization Insights]**&#x200B;에 반영된 AP 및 AT 활동에서 개인화 알고리즘을 만듭니다. 데이터 형식, 예제 특성 및 **[!UICONTROL Personalization 인사이트]** 명명 규칙에 대해서는 [Target의 Personalization 알고리즘에 대한 데이터 수집](/help/main/c-activities/t-automated-personalization/ap-data.md)을 참조하십시오. 이러한 속성이 고려되지만 개별 활동의 모델은 최종 모델에서 모든 속성을 사용하지 않을 수 있습니다.
* **Target에 전달된 특성:** [Target Personalization 알고리즘을 위한 데이터 업로드](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)를 참조하십시오.

[!DNL Target]은(는) 추가 데이터를 전달하여 AP 및 AT 활동에서 개인화 알고리즘을 만드는 데 사용되는 기본 데이터 집합을 보강하는 다양한 방법을 제공합니다.

| 데이터 유형 | 설명 | 데이터 유형 이름 지정 규칙 |
|--- |--- |--- |
| 프로필 스크립트, 프로필 업데이트 API 및 인페이지 프로필 속성을 포함한 프로필 속성 | [!DNL Target] 사용자 프로필에 포함하기로 한 모든 정보입니다.<br>이 정보는 프로필 스크립트, 프로필 업데이트 API를 사용하여 업로드된 정보 또는 &quot;profile&quot;이 접두사로 추가된 mbox 내부 프로필 매개 변수에서 제공될 수 있습니다. | `Custom - Profile - [parameter name]` |
| 페이지 매개 변수(&quot;mbox 매개 변수&quot;라고도 함) | 나중에 사용할 수 있도록 방문자 프로필에 저장되지 않은 페이지 코드를 통해 직접 전달된 이름/값 쌍입니다. | `Custom - Mbox Parameter - [parameter name]` |
| 고객 속성 | 고객 속성을 사용하면 FTP를 통해 방문자 프로필 데이터를 Experience Cloud에 업로드할 수 있습니다. 업로드한 후에는 [!DNL Adobe Analytics] 및 [!DNL Adobe Target]의 데이터를 사용할 수 있습니다. | `Custom - Customer Attributes - [parameter name]` |
| 공유 대상([!DNL Adobe Audience Manager] 또는 [!DNL Adobe Analytics]) | [!DNL Adobe Audience Manager] 또는 [!DNL Adobe Analytics]을(를) 통해 만들고 [!DNL Target]과(와) 공유한 대상자입니다. | `Custom - Experience Cloud Segment - [segment name]` |
| 공유 대상([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | [!DNL Adobe Experience Platform]/[!DNL Real-time CDP]을(를) 통해 만들고 대상을 통해 [!DNL Target]과(와) 공유한 대상입니다. | `Custom - Adobe Experience Platform Segment - [segment name]` |
| 공유 특성([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | [!DNL Adobe Experience Platform]/[!DNL Real-time CDP]을(를) 통해 만들고 대상을 통해 [!DNL Target]과(와) 공유한 특성입니다. 이 기능은 현재 Beta에 있습니다. | `Custom - Adobe Experience Platform Attribute - [attribute name]` |
| 활동 보고 대상/세그먼트 | &quot;목표 및 지표&quot;에서 설정하는 동안 AP 또는 AT 활동에 정의된 대상입니다. | `Custom - Reporting Segment - [segment name]` |

## FAQ

다음 질문은 **[!UICONTROL Personalization Insights]** 보고서에 모두 적용됩니다.

+++ Personalization 인사이트 보고서를 아직 내 활동에 사용할 수 없는 이유는 무엇입니까?

다음과 같은 여러 가지 이유로 활동에 **[!UICONTROL Personalization 인사이트]** 보고서를 아직 사용하지 못할 수 있습니다.

* 활동을 활성화한 후 15일 미만이 경과되었습니다.
* 사용자의 활동에 지정된 기간에 충분한 트래픽이 없습니다. 15일 이후에는 활동에 개인화 모델을 만들 수 있는 [충분한 개인화된 트래픽](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB)이 있는 경우 보고서를 사용할 수 있습니다.
* 활동에는 수입 최적화 목표가 있습니다. 현재 **[!UICONTROL 개인화 인사이트]**&#x200B;는 변환 최적화 목표 활동에만 사용할 수 있습니다. Adobe은 향후 릴리스에서 수익 최적화 목표 활동에 대한 지원을 추가할 예정입니다.

+++

+++ 속성이란 무엇입니까?

속성은 개인화 알고리즘이 트래픽을 개인화하는 방법을 학습하기 위해 사용하는 방문자 또는 특정 방문에 대한 정보입니다. 예를 들어, 속성은 브라우저 유형, 위치 또는 방문 시간일 수 있습니다.

개인화 모델에서 [!DNL Target]이 사용하는 속성에 대한 자세한 내용은 [Target의 개인화 알고리즘에 대한 데이터 수집](/help/main/c-activities/t-automated-personalization/ap-data.md)을 참조하십시오. 개인화 모델에 사용할 새 특성을 [!DNL Target]에 업로드하는 방법에 대한 자세한 내용은 [데이터를 Target에 가져오는 방법](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=ko){target=_blank}을 참조하십시오.

+++

+++ 보고서의 정보는 CSV 다운로드와 동일합니까?

아니요, UI 보고서에는 선택 정보가 포함되어 있습니다. CSV 다운로드에 추가 세부 사항이 포함되어 있습니다. **[!UICONTROL 자동화된 세그먼트]** 보고서 다운로드에는 해당 세그먼트가 오퍼 또는 경험에 대해 어떻게 수행되었는지와 함께 UI에 포함된 상위 세그먼트 이상의 추가적인 자동화된 세그먼트가 포함됩니다. **[!UICONTROL 중요 특성]** 보고서 다운로드에는 상위 100개의 방문자 특성 및 상대적 중요도가 포함되지만 UI에는 상위 10개의 방문자 특성만 포함됩니다.

+++

+++ 사용자 지정 날짜 범위에 대한 Personalization 인사이트를 볼 수 있습니까?

아니오. **[!UICONTROL Personalization Insights]** 보고(**[!UICONTROL 자동화된 세그먼트]** 및 **[!UICONTROL 중요 특성]** 모두)는 고정된 날짜 범위에서만 사용할 수 있습니다. 이러한 고정 날짜 범위를 사용하면 **[!UICONTROL 개인화 인사이트]**&#x200B;에서 사용자 활동의 단기 패턴에서 인사이트를 파생할 가능성을 줄이기 위해 충분히 큰 데이터 범위를 사용할 수 있습니다. 활동에 데이터를 충분히 입력하여 지속 시간을 충족할 수 있는 모든 종료 날짜에 대해 이러한 지속 시간을 선택할 수 있습니다.

+++

+++ Personalization Insights는 어떻게 생성됩니까?

**[!UICONTROL 개인화 인사이트는 MAGIX(Model Agnostic Globally Interpretable Explanations)라고 하는 Adobe 특허 출원 기술을 사용하여 작성됩니다.]** [arXiv.org 웹 사이트](https://arxiv.org/abs/1706.07160)에 게시된 Adobe 연구 팀의 문서에서 MAGIX에 대해 자세히 알아볼 수 있습니다.

+++

+++ 전환율이 낮은 오퍼 또는 경험이 특정 자동화된 세그먼트에 대해 더 많은 트래픽을 수신하는 이유는 무엇입니까?

자동화된 세그먼트 내에서 전환율이 낮은 오퍼 또는 경험에 대한 더 많은 방문 횟수를 볼 수 있는 몇 가지 잠재적인 이유가 있습니다.

* 특정 자동화된 세그먼트의 일부 또는 전체 오퍼 또는 경험에 대한 보기 횟수가 적습니다.
* 특정 오퍼나 경험에 모델이 구축되지 않은 낮은 볼륨 활동입니다.
* 모델이 일부 오퍼 또는 경험에 대해 더 빨리 구축된 낮은 볼륨 활동입니다. 예를 들어 추가 모델이 22일에 구축되었고, 사용자가 10일에서 24일의 데이터를 보고 있다고 가정해 보겠습니다.
* 방문자가 볼 수 있는 오퍼 또는 경험을 제한하는 특정 오퍼에 대한 타깃팅 규칙입니다.
* 인사이트 보고에는 신뢰 구간이 없습니다. 그러나 전환율이 거의 근접한 경우 모델이 트래픽을 제공하므로 포인트 크기보다 높을 수 있지만 통계적으로 다른 숫자는 아닙니다.

각 개인은 총 프로필을 기반으로 하여 제공됩니다. 그러나 **[!UICONTROL Personalization Insights]** 보고서는 이 동작을 일반화하여 사람이 쉽게 이해할 수 있도록 합니다. 결과적으로 세그먼트는 상호 배타적이지 않으므로 동일한 사람이 여러 세그먼트에 나타날 수 있으므로 개별 세그먼트에 이러한 유형의 동작이 표시될 수 있습니다.

+++

+++ Personalization Insights의 정보를 사용하려면 어떻게 해야 합니까?

* 타깃팅할 새 대상 살펴보기: 성과가 좋은 특정 자동화된 세그먼트가 표시되면 대상을 만들어 다른 보고서에서 해당 세그먼트를 재사용할 수 있도록 고려해볼 수 있습니다.
* 어떤 유형의 방문자가 어떤 경험에 응답하는지에 대한 가설을 테스트합니다.
* insight을 방문자에게 적용된 콘텐츠(오퍼가 방문자에 대한 리프트를 담당함)로 파생시킵니다.
* 성과가 낮은 콘텐츠를 식별합니다.
* 모델 학습 방법에 가장 중요한 속성을 파악합니다.
* 개인화 모델에서 사용되는 속성 및 그러한 속성의 중요도를 확인합니다.
* 개인화를 더 자세히 알리기 위해 [!DNL Target]에 전달할 수 있는 추가 데이터 포인트에 대한 기회를 식별합니다.

+++

+++ Automated Personalization (AP) 및 자동 타겟 모델에 대한 데이터는 얼마나 지속됩니까?

**[!UICONTROL Automated Personalization]**(AP) 및 **[!UICONTROL 자동 타겟]** 모델은 활동에 대한 지난 45일 사용자 동작(사용자 프로필, 노출 이벤트 및 전환 이벤트)에 대해 교육됩니다.

AP 및 AT 모델은 사용자 동작, 교육 레코드 및 모델 결정 데이터를 90일 동안 유지하여 **[!UICONTROL Insights]** 보고서를 생성합니다. 90일 이후에는 교육 기록 및 모델 결정을 삭제합니다. AP 및 AT 모델은 또한 2년 동안 보고 목적으로 집계된 경험 및 오퍼 수준 노출 및 전환 데이터를 유지합니다. 이 데이터는 집계 수준 데이터이며 개별 수준 프로필 데이터를 포함하지 않습니다.

+++

## 교육 비디오: Personalization Insights 보고서 사용 ![튜토리얼 배지](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/30949?captions=kor)

자세한 내용은 [Adobe Target에서 Personalization 통찰력 보고서 사용](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html)을 참조하십시오.

## Adobe 블로그

* 1부: [AI 기반 Personalization의 마법에서 미스터리 제거](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* 2부: [Adobe Target의 Personalization에서 AI의 장막 뒤에서 살펴보기](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* 3부: [MAGIX — AI 기반 Personalization의 블랙박스 문제에 대한 솔루션](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
