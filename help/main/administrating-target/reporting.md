---
keywords: 보고서;보고서;보고;experience cloud 솔루션;시간대;시간대;통화;IP 제외;매출액에서 예상되는 향상도;매출;매출액에서 상승도;세분화된 우선순위;세분화된 우선순위
description: '[!DNL Target], [!DNL Adobe Analytics] 또는 [!DNL Adobe Customer Journey Analytics]을(를) 보고 소스로 사용하고, 기본 표준 시간대 및 통화 형식을 지정하고, 보고에서 제외할 IP 주소를 추가하는 등의 작업을 수행합니다.'
title: '[!DNL Target]에서 보고 구성'
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 6%
---
# [!DNL Target]에서 보고 구성 {#reporting}

>[!BEGINSHADEBOX]

**이 페이지에서:** 보고 솔루션, 표준 시간대 및 통화, 제외할 IP 주소, 예상 매출 상승도 및 세분화된 우선 순위 등 계정 전체의 보고 설정을 구성하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target] 보고에 사용되는 일반 설정을 구성하십시오. 이러한 설정은 전체 [!DNL Target] 계정에 적용됩니다.

{{permissions-update}}

**[!UICONTROL 보고]** 구성 페이지에 액세스하려면 **[!UICONTROL 관리]** > **[!UICONTROL 보고].**&#x200B;를 클릭하십시오.

>[!NOTE]
>
>[!DNL Target] 보고를 사용하는 활동에는 설정을 제외할 시간대, 통화 및 IP 주소가 적용됩니다. 이 설정은 [Analytics for Target(A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) 또는 [!DNL Customer Journey Analytics]을(를) 보고 소스로 사용하는 활동에는 적용되지 않습니다.

![보고 페이지](/help/main/administrating-target/assets/reporting.png)

이 페이지에서는 [보고 솔루션](#solution) 외에 다음 설정을 사용할 수 있습니다.

* **보고에 사용할 표준 시간대:** 보고에 사용할 표준 시간대를 지정합니다.
* **보고할 통화:** 보고에 사용할 통화를 지정합니다.
* **보고 데이터에서 제외할 IP [!DNL Target]:** 보고 데이터에서 제외할 IP 주소를 지정하고 새 줄에 각 IP 주소를 입력합니다. 예를 들어 내부 회사 주소를 제외하는 것은 보고 데이터가 웹 사이트에서의 고객 상호 작용을 반영하도록 하는 데 도움이 됩니다.
* **매출액에서 예상되는 향상도 표시:** 목표에 대한 통화 값을 입력할 때 매출액에서 예상되는 향상도를 표시할 수 있습니다. [!DNL Target]은(는) 모든 사용자가 우승을 경험하는 경우 달성되는 매출 상승도를 예측할 수 있습니다. 예상되는 상승도 기능은 기본적으로 비활성화됩니다.

  [!DNL Experience Cloud]명의 관리 사용자만 이 기능을 활성화하거나 비활성화할 수 있습니다. 예상 상승도가 비활성화되면 해당 필드가 인터페이스에 표시되지 않습니다. 기능을 비활성화하면 기능이 활성화되었는지 여부에 관계없이 수집된 데이터를 기반으로 예상이 수행되므로 예상에 사용된 데이터를 포함한 데이터가 손실되지 않습니다. 자세한 내용은 [매출 상승도 예상](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)을 참조하십시오.

* **세분화된 우선 순위 사용:** 숫자 우선 순위 항목을 0에서 999까지 허용합니다. 설정에 따라 **[!UICONTROL 우선 순위]**&#x200B;의 UI 및 옵션이 달라집니다. 낮음, Medium 또는 높음의 레거시 설정을 사용하거나 0에서 999까지 세분화된 우선 순위를 사용할 수 있습니다.

  대상자가 같은 동일한 위치에 여러 개의 활동이 지정되는 경우 우선순위가 사용됩니다. 위치에 둘 이상의 활동이 지정되는 경우 우선순위가 가장 높은 활동이 표시됩니다.

## 보고 솔루션 {#solution}

결과 및 보고서에 사용할 데이터를 결정하는 옵션을 설정합니다.

[!DNL Target], [!DNL Adobe Analytics] 또는 [!DNL Adobe Customer Journey Analytics] 활동에 대한 보고 원본을 선택하십시오. 활동을 만드는 동안 안내가 있는 3가지 부분 워크플로우에서 활동별로 보고 소스를 선택할 수도 있습니다.

계정 수준 설정은 만들고 활성화할 수 있는 활동을 결정합니다.

| 계정 수준 설정 | 만들고 활성화할 수 있는 활동 |
|---|---|
| **[!DNL Adobe Target]** | [!DNL Target] 보고를 사용하는 활동 |
| **[!DNL Adobe Analytics]** | [!DNL Analytics]&#x200B;(A4T) 보고를 사용하는 활동 |
| **[!DNL Adobe Customer Journey Analytics]** | [!DNL Customer Journey Analytics] 보고를 사용하는 활동 |
| **[!UICONTROL 활동당 선택]** | 선택한 보고 소스에서 지원하는 모든 활동 |

계정 수준 설정이 아닌 다른 보고 원본의 활동을 사용하려면 설정을 **[!UICONTROL 활동당 선택]**(으)로 변경하십시오.

일부 활동 유형에는 예외가 있습니다.

* **[!UICONTROL Automated Personalization]**(AP): 선택한 보고 소스와 관계없이 만들기 및 활성화가 허용됩니다. 활동에 대해 [!DNL Analytics]&#x200B;([Adobe Target용 보고 소스로서의 Adobe Analytics(A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)) 또는 [!DNL Customer Journey Analytics]&#x200B;([보고 소스로서의 Adobe Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md))을(를) 선택한 경우 AP 활동이 지원되지 않습니다. 둘 중 하나가 보고 소스로 지정된 경우에도 [!DNL Target]이(가) AP 활동의 보고 소스로 사용됩니다.
* **[!UICONTROL 자동 타겟]**: 계정 수준에서 선택한 보고 원본과 관계없이 만들고 활성화할 수 있습니다. [!DNL Customer Journey Analytics]이(가) 활동의 보고 소스로 선택된 경우에는 자동 타겟 활동이 지원되지 않습니다. [!DNL Customer Journey Analytics]이(가) 자동 타겟 활동에 대한 보고 소스로 지정되면 [!DNL Target] 또는 [!DNL Analytics]을(를) 보고 소스로 사용할 수 있습니다.
* **[!UICONTROL 자동 할당]**: 이러한 활동은 [!DNL Customer Journey Analytics]을(를) 보고 소스로 사용할 수 있습니다. [보고 소스로  [!DNL Customer Journey Analytics] 을(를) 사용하는 활동 만들기](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source)를 참조하십시오.

지원되는 활동의 매트릭스는 [!DNL Analytics]&#x200B;(A4T)의 경우 [지원되는 활동 유형](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA), [!DNL Customer Journey Analytics]의 경우 [지원되는 활동 유형](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities)을 참조하십시오.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
