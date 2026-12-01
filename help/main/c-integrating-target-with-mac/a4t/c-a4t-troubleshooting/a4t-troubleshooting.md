---
keywords: Analytics 추적 서버;A4T;Analytics 세그먼트;보고서 세트;잘못된 데이터;고립됨;SDID;VisitorAPI.js;mboxMCSDID;가상;지정되지 않음
description: 고객이 Analytics for [!DNL Target] (A4T)을(를) 사용할 때 경험하는 일반적인 문제를 살펴봅니다.
title: Analytics 및 [!DNL Target] 통합 문제 해결(A4T)
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 24%
---
# Analytics 및 [!DNL Target] 통합 문제 해결(A4T) {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Analytics]이(가) [!DNL Adobe Target]의 보고 소스로 사용(A4T)될 때 발생하는 일반적인 문제를 해결하는 방법을 알아보세요.

>[!ENDSHADEBOX]

이 페이지에서는 A4T에서 발생하는 일반적인 문제, 각 문제에 대해 수행할 원인 및 검사에 대해 설명합니다. 아래의 각 문제는 간단한 답변으로 시작됩니다. 세부 정보에 대한 문제를 확장합니다.


+++ 활동은 Analytics에서 &quot;지정되지 않음&quot;으로 나열됩니다

**분류가 완료되지 않았거나 보고서 세트에 아직 히트가 없거나 분류 호출이 실패했습니다.**

다음과 같은 몇 가지 이유로 인해 데이터가 &quot;지정되지 않음&quot;으로 표시될 수 있습니다.

* [!DNL Target]의 분류가 완전히 처리되지 않았습니다. 일반적으로 첫 번째 저장 후 24~72시간이 소요됩니다.
* 보고서 세트에 데이터가 들어 있지 않지만 [!DNL Target]이(가) 히트를 분류하려고 했습니다. 첫 번째 히트가 발생하기 전까지 [!DNL Target]은 데이터를 분류할 수 없습니다. 보고서 세트에 하나 이상의 히트가 있는지 확인하십시오.
* [!DNL Target]에서 [!DNL Analytics]로의 분류 호출이 실패했습니다. 도움이 필요한 경우 [고객 지원 센터](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)에 문의하십시오.

&quot;지정되지 않음&quot; 행이 **[!UICONTROL Analytics for Target]** 차원으로 분류되고 활동 ID가 나열되지 않으면 모든 항목이 올바르게 분류됩니다. 활동 ID가 나열되면 분류 문제가 표시됩니다.

>[!NOTE]
>
>경우에 따라 분류가 완료되지 않은 새 활동이 추가되었기 때문에 데이터가 보고서에 올바로 표시되지만 &quot;지정되지 않음&quot;으로 되돌아갑니다. 일반적으로 첫 번째 저장 후 24~72시간이 소요됩니다.
>
>&quot;지정되지 않음&quot;으로 나열된 경우 데이터는 손실되지 않습니다. 분류가 실행된 후 적절한 활동이나 경험에 적절하게 할당됩니다.

+++

+++ A4T 활동 보고서에 많은 이벤트가 있는 &quot;지정되지 않음&quot; 행

**특정 [!DNL Target]이(가) 아닌 지표에 필요합니다.**

데이터를 표시하는 데 사용된 지표에 따라 보고서에 &quot;[!UICONTROL 지정되지 않음]&quot; 이벤트 행이 표시될 수 있습니다.

일반적으로 이 행은 보고서에서 [!DNL Target]관련 지표가 아닌 일반 지표(예: **[!UICONTROL 페이지 보기 수]**, **[!UICONTROL 방문 수]** 또는 **[!UICONTROL 고유 방문자 수]**)를 선택할 때 표시됩니다. 이 경우 &quot;[!UICONTROL 지정되지 않음]&quot; 행에는 [!DNL Target] 활동과 관련이 없는 모든 페이지 보기 수, 방문 횟수 및 고유 방문자 수가 포함됩니다.

해당 행에는 [!DNL Target] 관련 정보가 없습니다(예: 방문자 수, 방문 횟수 또는 노출 횟수 없음). 자세한 내용은 *Analytics 기술 노트*&#x200B;에서 [보고의 “지정되지 않음”, “없음”, “기타” 및 “알 수 없음”](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=ko)을 참조하십시오.

보고서에서 [!DNL Target]별 지표를 선택하면 &quot;[!UICONTROL 지정되지 않음]&quot; 행이 표시되지 않습니다. 보고서의 행을 완전히 피하는 유일한 방법은 해당 페이지에서 전송된 모든 요청에 대해 [!DNL Target] 호출을 설정하는 것입니다. 이 호출은 일반적이거나 필요하지 않습니다.

+++

+++ 매출액 지표의 예상 상승도에 올바른 데이터가 표시되지 않음

**상승도와 신뢰도는 [!DNL Target] 보고서에서만 사용할 수 있습니다.**

상승도 및 신뢰도 세부 정보는 [!DNL Analytics]에서 사용할 수 없습니다. 그러나 [!DNL Target] 보고서에서는 사용할 수 있습니다.

+++

+++ 활동이 Analytics 보고서에 표시되지 않음

**추적 서버 [!DNL Analytics]을(를) 지정해야 합니다.**

A4T 활동을 사용하려면 [!DNL Analytics] 추적 서버를 지정해야 합니다. [Analytics 추적 서버 사용](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server)을 참조하여 추적 서버가 올바르게 설정되었는지 확인하십시오.

>[!NOTE]
>
>at.js 버전 0.9.1 이상으로 활동을 만드는 동안에는 추적 서버를 지정할 필요가 없습니다. at.js 라이브러리는 추적 서버 값을 [!DNL Target]에 자동으로 보내므로, 활동을 만드는 동안 **[!UICONTROL 목표 및 설정]** 페이지의 **[!UICONTROL 추적 서버]** 필드를 비워 둘 수 있습니다.

+++

+++ Analytics 세그먼트가 Target에 표시되지 않음

**사용 권한 및 [!DNL Analytics] 및 [!DNL Target]에 대한 액세스 권한을 확인하십시오.**

A4T 활동이 만들어지기 전에 다음 권한이 있는지 확인하십시오.

* [!DNL Target]의 보고 소스로 [!DNL Analytics]을(를) 사용할 수 있도록 [!DNL Adobe Analytics]의 웹 서비스 액세스 그룹의 멤버십입니다.
* [!DNL Analytics] 및 [!DNL Target]에 대한 액세스 권한이 있는 하나 이상의 [!DNL Experience Cloud] 그룹의 멤버십.
* 왼쪽 탐색 메뉴의 마케팅 앱 섹션에 [!DNL Analytics] 및 [!DNL Target]이(가) 나타납니다.

자세한 내용은 [A4T에 대한 권한](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)을 참조하세요.

+++

+++ 바운스 비율, 바운스 및 종료 지표는 보고서에서 양수로 표시됩니다

**알려진 문제입니다. 지표가 양수인 것처럼 상승도가 표시됩니다.**

보고서에서 양수로 표시되는 이러한 지표는 알려진 문제입니다.

이러한 지표는 음수이지만 상승도는 [!DNL Target] 보고서에서 양수로 표시된 것처럼 표시됩니다. 예를 들어 낮은 바운스 비율이 목표임에도 불구하고 상승도가 가장 높은 승자로 높은 바운스 비율이 표시됩니다. 이러한 지표와 유사한 지표를 알고, 보고서를 기반으로 결정을 내릴 때 증가 또는 감소가 선호되는지 여부를 알고 있어야 합니다.

+++

+++ 필요한 보고서 세트가 표시되지 않습니다

**A4T에 대해 구성된 보고서 세트만 나열됩니다.**

[!DNL Target Standard/Premium]에 표시되는 보고서 세트 목록은 [!DNL Target]용 보고 소스로서의 [!DNL Analytics] (A4T)에 구성된 보고서 세트 목록입니다. 사용 가능한 모든 보고서 세트가 반드시 나열되는 것은 아닙니다.

여러 보고 소스를 사용하는 경우 보고서 세트는 [!DNL Target]에 설정된 기본 보고 소스에도 있어야 합니다. 보고서 세트가 기본 보고 소스에 없는 경우 보고서 세트가 표시되지 않습니다.

보고서 세트가 여전히 나열되지 않으면 [Client Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)에 문의하여 활성화하십시오.

+++

+++ 보고서의 데이터가 예상보다 적음

**보조 데이터 ID는 [!DNL Target] 및 [!DNL Analytics] 호출에서 일치해야 합니다.**

특히 방문자가 경험을 사용할 자격이 있는 페이지에서 구현을 검토하고, 보조 데이터 ID가 [!DNL Target] 및 [!DNL Analytics] 호출에서 일치하는지 확인하십시오.

* **at.js 1.x**: [!DNL Target] 호출에서는 보조 ID가 `mboxMCSDID` 매개변수에 포함되어 있습니다. [!DNL Analytics] 호출에서는 보조 ID가 `sdid` 매개변수에 포함되어 있습니다.
* **at.js 2.x**: [!DNL Target] 호출에서는 보조 ID가 HTTP 헤더에 `experienceCloud.analytics.supplementalDataId`의 값으로 반환됩니다. [!DNL Analytics] 호출에서는 보조 ID가 `sdid` 매개변수에 포함되어 있습니다.

보조 ID는 [!DNL Adobe Experience Platform Debugger]을(를) 통해 가장 쉽게 검사됩니다. 디버거가 설치되지 않은 경우 [Adobe Experience Platform Debugger 소개](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=ko)를 참조하십시오.

![디버거](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

[!DNL Target] 호출에 보조 데이터 ID가 없습니다. [!DNL at.js] 전에 [!DNL VisitorAPI.js] 파일이 로드되었는지 확인하십시오. [!DNL Analytics] 호출에 보조 데이터 ID가 없다면 [!DNL Target] 호출 전에 [!DNL Analytics] 호출이 발생하는지 확인하십시오.

자세한 내용은 [Analytics for Target 구현](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation)이나 [고객 지원](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)에 문의하십시오.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
