---
keywords: a4t;A4T;Analytics를 Target의 보고 소스로 사용
description: Adobe Analytics을 보고 소스로 사용(A4T)하는 Adobe [!DNL Target]의 활동을 구성하는 방법에 대해 알아봅니다.
title: Analytics를 보고 소스로 사용하는 활동 만들기
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 11%
---
# Analytics를 보고 소스로 사용하는 활동 만들기 {#create-a4t-activity}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Analytics]을(를) 보고 원본(A4T)으로 사용하는 [!DNL Adobe Target]에서 활동을 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]의 활동은 [!DNL Adobe Analytics]을(를) 보고 소스로 사용(A4T)할 수 있습니다. 이러한 활동을 만드는 것은 몇 가지 중요한 차이점이 있지만 일반 [!DNL Target] 활동을 설정하는 것과 비슷합니다. 예를 들어 보고서를 볼 때 [!DNL Analytics]에서 사용할 수 있는 모든 세그먼트를 적용할 수 있으므로 활동이 만들어지는 동안에는 보고할 세그먼트를 선택할 수 없습니다.

## 시작하기 전에 {#before-you-begin}

[!DNL Analytics]을(를) 보고 소스로 사용하는 활동을 설정하기 전에 방문자당 매출(RPV) 향상 또는 장바구니 클릭 수 증가와 같은 활동의 목표를 설정하십시오. 활동의 최종 성공 지표를 선택합니다. [!DNL Analytics]에서 언제든지 더 많은 지표를 선택할 수 있지만 테스트에 영향을 줄 것으로 예상되는 특정 지표는 계속 지정해야 합니다.

## 고려 사항 {#a4t-activity-considerations}

다음 사항에서는 A4T 활동이 일반 활동과 어떻게 다른지 설명합니다.

### 활동 이름

* [!DNL Analytics]을(를) 보고 소스로 사용하는 경우 활동 이름에 &quot;%&quot; 문자를 포함할 수 없습니다.
* A4T 보고를 사용하는 별도의 [작업 영역](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)의 두 활동에는 동일한 활동 이름을 사용할 수 없습니다.

### 활동 목표 {#activity-goal}

각 활동의 목표에는 성공 지표가 필요합니다. 목표는 성공적인 활동을 알리는 전환 활동입니다. 가장 좋은 방법은 특정 방식으로 개선하려는 목표 없이 테스트를 실행하지 않는 것입니다. 목표를 설정해도 테스트 결과가 평가될 때 다른 지표를 사용하는 것은 금지되지 않습니다. 그러나 목표는 활동을 통해 개선할 한 가지 사항을 상기시키는 것입니다.

사용자 지정 [!DNL Target] 기반 지표는 [!DNL Analytics] 데이터에만 의존하는 대신 [!DNL Analytics]&#x200B;(으)로 보낼 수 있습니다. 예를 들어 [!DNL Analytics]이(가) 일반적으로 추적하지 않는 페이지를 클릭하면 모니터링할 수 있습니다. 이 사용자 지정 지표는 [!DNL Target] 서버에서 자동으로 [!DNL Analytics]&#x200B;(으)로 전송되며 [!DNL Analytics]의 지표 선택기에서 &quot;[!DNL Target] 전환&quot; 지표로 표시됩니다. [!DNL Analytics] 지표를 사용하면 [!DNL Target] 전환 지표가 비어 있습니다.

### 목표 이후 방문자 수

방문자는 목표에 도달한 후에도 활동에 남아 있습니다. 방문자에게 활동 콘텐츠가 계속 표시되지만 새 활동 시작으로 카운트되지는 않습니다.

### 보고 대상

[!DNL Analytics]이(가) 보고 소스로 설정된 후 활동을 설정하면 보고 대상을 설정할 수 있는 옵션이 없습니다. [!DNL Target] 활동 보고서에서 [!DNL Analytics]개의 세그먼트를 사용할 수 있습니다.

## 활동 만들기 {#create-activity}

다음 단계에서는 [!DNL Analytics] 데이터를 기반으로 하는 보고를 사용하는 활동을 만듭니다. A4T 명명 규칙에 대해서는 [고려 사항](#a4t-activity-considerations)을 참조하십시오.

1. **[!UICONTROL 활동 만들기]**&#x200B;를 클릭합니다.

1. 활동 유형을 선택하고 활동 설정을 시작합니다.

   **[!UICONTROL 자동 할당]** 또는 **[!UICONTROL 자동 타겟]** 활동을 만들려면 자동 할당 및 자동 타겟 활동에 대한 [A4T 지원](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)을 참조하세요.

1. 활동 만들기 흐름의 **[!UICONTROL 설정]** 단계에서 **[!UICONTROL Adobe Analytics]**&#x200B;을(를) 선택하고 회사를 지정하십시오.
   ![](assets/campaign_creation_1.png)

1. 보고서 세트를 선택합니다.

   [!DNL Analytics]에서 사용할 수 있는 모든 보고서 세트를 선택할 수 있습니다. 보고서 세트는 수집된 데이터를 사용할 수 있는 위치를 정의합니다. 가상 보고서 세트는 보고서 세트 목록에 포함되지 않습니다.

   +++ 보고서 세트 선택 문제 해결

   **계정이 제대로 설정되어 있지만 사용할 수 있는 보고서 세트가 없습니다.** [!DNL Analytics] 회사를 확인합니다. [!DNL Adobe Experience Cloud] 계정이 둘 이상의 [!DNL Analytics] 회사에 연결되어 있는 경우 [!DNL Target]에서 로그아웃한 다음 올바른 회사의 [!DNL Analytics]에 로그인하십시오. [!DNL Target]&#x200B;(으)로 돌아오면 보고서 세트가 로드됩니다.

   **필요한 보고서 세트가 나열되지 않았습니다.** [!DNL Target]에 연결하기 위해 제공된 보고서 세트만 선택할 수 있습니다. 먼저 로그아웃한 후 [!DNL Adobe Experience Cloud]에 다시 로그인한 다음 다시 시도하십시오. 하나 이상의 보고서 세트가 여전히 목록에서 누락된 경우 [고객 지원 센터에 문의](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)하십시오.

   +++

1. 추적 서버를 지정합니다. [Analytics 추적 서버 사용](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server)을 참조하세요.

1. 경험을 정의합니다.

1. 활동 목표를 지정합니다. [!DNL Analytics] 지표 선택기에서 사용할 수 있는 모든 [!DNL Analytics] 지표를 선택할 수 있습니다. 자세한 내용은 [활동 목표](#activity-goal)를 참조하세요.

1. **[!UICONTROL [저장]]**&#x200B;을 클릭합니다.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
