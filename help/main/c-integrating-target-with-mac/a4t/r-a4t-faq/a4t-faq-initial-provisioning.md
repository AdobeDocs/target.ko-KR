---
keywords: faq;자주 묻는 질문;analytics for target;a4t;사용 권한 제공;사용 권한 제공;adobe Experience Cloud
description: '[!DNL Target] 활동에 대한 Analytics 보고를 사용할 수 있는 [!DNL Target] (A4T)용 Analytics 프로비저닝에 대해 자주 묻는 질문에 대한 답변을 찾아보십시오.'
title: A4T 초기 프로비저닝에 대한 정보는 어디에서 찾을 수 있습니까?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '479'
ht-degree: 57%
---
# 초기 사용 권한 제공 - A4T FAQ

이 항목에는 [!DNL Adobe Target]&#x200B;(A4T)의 보고 소스로 사용되는 [!DNL Adobe Analytics] 프로비저닝과 관련하여 자주 묻는 질문에 대한 답변이 포함되어 있습니다.

## 다중 페이지 A4T 활동을 설정하려면 어떻게 해야 합니까?

+++답변
기본 다중 페이지 A4T 사용 사례를 구현하려면 다음을 수행합니다.

* 활동 랜딩 URL/페이지에서 Target과 Analytics용 JavaScript 라이브러리를 모두 구현합니다. 두 솔루션을 모두 구현하면 Target 데이터가 각 방문자에 대한 Analytics 데이터와 연결됩니다. 이 데이터는 기본 만료 기간이 90일로 설정된 상태로 만료되기 전까지 Analytics에 유지됩니다.

* Analytics 지표를 추적할 사이트의 나머지 페이지에 대해서는 해당 페이지에서 Analytics를 구현합니다. 그러한 페이지에서 Target을 구현할 필요는 없습니다. 해당 페이지 간에 캡처된 Analytics 지표는 이전 글머리 기호에서 해당 방문자에 첨부된 Target 정보를 기반으로 사용자가 처음에 자격을 부여한 Target 활동에 자동으로 연결됩니다.

+++

## 내 [!DNL Target] 계정에 A4T가 활성화되어 있는지 어떻게 알 수 있습니까? {#section_4437D284448F4313BF953D4B6EDBACA6}

+++답변
Analytics 활동을 정의할 때 보고서 세트를 선택하려면 Analytics 사용자 계정과 Target 사용자 계정 둘 다 필요합니다. 문서에 설명된 대로 사용자 계정을 구성해야 합니다. [사용자 권한 요구 사항](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#concept_4BC06CAB00BF46FF9362AFE98656B083)을 참조하세요.

Analytics 및 Target에 액세스할 수 있는 Experience Cloud 그룹 중 하나에 소속되어 있고 모든 보고서 세트에 대해 액세스 권한이 있는 경우에는 **[!UICONTROL 활동 만들기]**&#x200B;에 Analytics를 사용하여 A/B 테스트를 만드는 옵션이 표시됩니다.

제공 문제가 발생할 경우 A4T가 올바르게 제공되어 있는지 확인하십시오.

+++

## 내 보고서 세트가 로드되지 않는 이유는 무엇입니까? {#section_6CC8B2B3568A46C499895EB9811FDC2E}

+++답변
이러한 문제가 발생하면 다음 사항을 확인하십시오.

* Analytics 및 Target 계정이 Experience Cloud에 연결되어 있는지 확인합니다.
* 일부 고객은 동일한 Experience Cloud 회사에서 여러 Analytics 회사 로그인을 사용합니다. 여러 로그인을 사용하는 경우 로그인한 마지막 Analytics 회사가 통합을 위해 Target 계정에 연결되어 있는지 확인하십시오.
* Experience Cloud에 몇 시간 동안 로그인되어 있는 상태일 경우 Analytics 세션이 만료될 수 있습니다. 로그아웃했다가 로그인한 후 다시 시도하십시오.

+++

## Target에 Analytics 옵션이 표시되지 않는 이유는 무엇입니까? {#section_EDD996AFB08B4DB196DD934BE55BF48D}

+++답변
위의 &quot;내 보고서 세트가 로드되지 않는 이유는 무엇입니까?&quot;를 위. 이 문제의 근본 원인은 같습니다.

+++

## Analytics에 A4T 보고서가 표시되지 않는 이유는 무엇입니까? {#section_FEB41E7B7E4F4F78897E4D9F021DEA59}

+++답변
위의 &quot;내 보고서 세트가 로드되지 않는 이유는 무엇입니까?&quot;를 참조하십시오. 이 문제의 근본 원인은 같습니다.

+++

## [!DNL Target]의 보고서가 비어 있는 이유는 무엇입니까? {#section_3837104757464CB488C5A83014A669A1}

+++답변
위의 &quot;내 보고서 세트가 로드되지 않는 이유는 무엇입니까?&quot;를 참조하십시오. 이 문제의 근본 원인은 같습니다.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
