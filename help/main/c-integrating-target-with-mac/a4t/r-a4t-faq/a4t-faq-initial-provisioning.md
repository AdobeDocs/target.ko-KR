---
keywords: faq;자주 묻는 질문;analytics for target;a4t;사용 권한 제공;사용 권한 제공;adobe Experience Cloud
description: '[!DNL Target] 활동에 대해 Analytics 보고를 활성화하는 Analytics for [!DNL Target] (A4T)을(를) 프로비저닝하는 것과 관련하여 자주 묻는 질문에 대한 답변을 찾아보십시오.'
title: 초기 사용 권한 제공 - A4T FAQ
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '410'
ht-degree: 9%
---
# 초기 사용 권한 제공 - A4T FAQ {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**이 페이지에서:** 다중 페이지 A4T 활동을 설정하는 방법, A4T가 사용되는지 확인하는 방법 및 프로비저닝 문제를 해결하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

이 페이지에서는 [!DNL Adobe Target]&#x200B;(A4T)의 보고 소스로 [!DNL Adobe Analytics]을(를) 프로비저닝하는 것과 관련하여 자주 묻는 질문에 대한 답변을 제공합니다.

+++ 다중 페이지 A4T 활동 설정

기본 다중 페이지 A4T 사용 사례는 다음과 같이 구현됩니다.

* 활동 랜딩 URL 또는 페이지에서 [!DNL Target]과(와) [!DNL Analytics] 모두에 대한 JavaScript 라이브러리를 구현합니다. 두 솔루션을 모두 구현하면 [!DNL Target] 데이터가 각 방문자에 대한 [!DNL Analytics] 데이터와 결합됩니다. 이 데이터는 만료되기 전까지 [!DNL Analytics]에 유지되며 기본 만료일은 90일로 설정됩니다.

* [!DNL Analytics] 지표만 추적할 사이트의 나머지 페이지에 대해 [!DNL Analytics]을(를) 구현합니다. 해당 페이지에서 [!DNL Target]을(를) 구현할 필요는 없습니다. 해당 페이지 간에 캡처된 [!DNL Analytics] 지표는 랜딩 페이지에서 해당 방문자에 첨부된 [!DNL Target] 정보를 기반으로 방문자가 처음에 자격을 부여한 [!DNL Target] 활동에 자동으로 연결됩니다.

+++

+++ Target 계정 {#section_4437D284448F4313BF953D4B6EDBACA6}에서 A4T가 활성화되었는지 확인

[!DNL Analytics] 활동이 정의된 경우 보고서 세트를 선택하려면 [!DNL Analytics] 사용자 계정과 [!DNL Target] 사용자 계정이 모두 필요합니다. [A4T에 대한 권한](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions)에 설명된 대로 사용자 계정을 구성해야 합니다.

사용자가 [!DNL Analytics] 및 [!DNL Target]에 액세스할 수 있는 하나 이상의 [!DNL Experience Cloud] 그룹의 구성원이고 모든 보고서 세트에 액세스할 수 있는 경우 [!DNL Analytics]을(를) 사용하는 A/B 테스트를 만드는 옵션이 **[!UICONTROL 활동 만들기]**&#x200B;에 표시됩니다.

제공 문제가 발생할 경우 A4T가 올바르게 제공되어 있는지 확인하십시오.

+++

+++ 보고서 세트가 로드되지 않거나 Analytics 옵션 또는 A4T 보고서가 없거나 Target 보고서가 비어 있습니다

다음 문제의 근본 원인은 동일합니다.

* 보고서 세트가 로드되지 않습니다.
* [!DNL Analytics] 옵션이 [!DNL Target]에 나타나지 않습니다.
* A4T 보고서가 [!DNL Analytics]에 표시되지 않습니다.
* [!DNL Target]의 보고서가 비어 있습니다.

이러한 문제가 발생하면 다음을 확인하십시오.

* [!DNL Analytics] 및 [!DNL Target] 계정이 [!DNL Experience Cloud]에 연결되어 있는지 확인하십시오.
* 일부 고객은 동일한 [!DNL Experience Cloud] 회사에서 여러 [!DNL Analytics] 회사 로그인을 사용합니다. 여러 번 로그인하는 경우 로그인한 마지막 [!DNL Analytics] 회사가 통합을 위해 [!DNL Target] 계정에 연결된 회사인지 확인하십시오.
* [!DNL Experience Cloud]에 로그인한 후 몇 시간이 지나면 [!DNL Analytics] 세션이 만료될 수 있습니다. 로그아웃했다가 로그인한 후 다시 시도하십시오.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
