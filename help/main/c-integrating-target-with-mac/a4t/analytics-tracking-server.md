---
keywords: analytics 추적 서버;A4T;Adobe Experience Cloud Debugger;Adobe Experience Platform debugger;보고 소스;개발자 도구
description: 이전 버전의 at.js에서 Analytics for [!DNL Target] (A4T)을(를) 사용하는 활동에 대한 Analytics 추적 서버를 지정하는 방법을 알아봅니다.
title: Analytics 추적 서버 사용을 참조하십시오
feature: Analytics for Target (A4T)
role: User, Developer
level: Intermediate
exl-id: 8066d6a6-661e-428b-9d5c-18537a80fb43
TQID: 'https://experienceleague.adobe.com/mJM5kZPQfnWodzwQ3qDKxu1e1Oq2Y53fA2LpSB4SVSc'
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 8%
---
# [!DNL Analytics] 추적 서버 사용 {#analytics-tracking-server}

>[!BEGINSHADEBOX]

**이 페이지에서:** A4T 활동에 대해 [!DNL Analytics] 추적 서버를 지정해야 하는 시기와 이를 식별하는 방법 및 입력할 위치를 알아봅니다.

>[!ENDSHADEBOX]

이전 버전의 at.js와 함께 [!DNL Adobe Target]&#x200B;(A4T)에 [!DNL Adobe Analytics]을(를) 사용하는 활동에는 [!DNL Analytics] 추적 서버가 필요합니다. [!DNL Target]의 데이터가 [!DNL Analytics]의 올바른 위치로 이동하도록 하려면 A4T에서는 [!DNL Target]의 모든 Modstats 호출에서 [!DNL Analytics] 추적 서버를 보내야 합니다. 여러 추적 서버를 사용하는 구현의 경우 [!DNL Adobe Experience Platform Debugger] 또는 브라우저의 개발자 도구를 사용하여 활동에 대한 올바른 추적 서버를 결정하십시오.

>[!NOTE]
>
>at.js 버전 0.9.1 이상으로 활동을 만드는 동안에는 추적 서버를 지정할 필요가 없습니다. at.js 라이브러리는 추적 서버 값을 [!DNL Target]에 자동으로 보내므로, 활동을 만드는 동안 **[!UICONTROL 목표 및 설정]** 페이지의 **[!UICONTROL 추적 서버]** 필드를 비워 둘 수 있습니다.

[!DNL Target] 팀은 at.js 1.*x*&#x200B;와(과) at.js 2.*x*&#x200B;를 모두 지원합니다. 지원되는 버전이 실행 중인지 확인하려면 at.js의 주요 버전 중 가장 최근의 업데이트로 업그레이드하십시오. 자세한 내용은 [at.js 버전 세부 사항](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}을 참조하십시오.

## 추적 서버 유형 {#tracking-server-types}

요청의 호스트 이름은 추적 서버를 식별합니다. 다음 표에서는 추적 서버의 유형을 설명합니다.

| 유형 | 인식 방법 | 예 |
|---|---|---|
| 자사 추적 서버 | 요청의 호스트 이름은 페이지의 도메인과 일치합니다. | `adobe.com`에서 `adobe.com`은(는) 자사 추적 서버입니다. |
| 서드파티 추적 서버 | 호스트 이름은 일반적으로 `[company].sc.omtrdc.net`입니다. 여기서 company는 회사 이름이며 항상 `sc.omtrdc.net`로 끝납니다. | `[company].sc.omtrdc.net` |
| CNAME 구현 | CNAME 자사 추적 서버. | https(보안) 요청에 대한 `sstats.adobe.com`. http(비보안) 페이지의 `stats.adobe.com`. |

## 추적 서버 찾기 {#find-tracking-server}

활동이 전달된 페이지에서 추적 서버를 확인하여 올바른 추적 서버가 선택되어 있는지 확인합니다. 각 계정에 대해 기본 추적 서버를 지정할 수도 있습니다. 고객 지원 센터에 문의하여 기본값을 지정하거나 수정하십시오.

### 디버거 사용 {#use-debugger}

1. 활동을 만든 페이지에서 [!DNL Adobe Experience Platform Debugger]을(를) 엽니다.

   디버거가 설치되지 않은 경우 [Adobe Experience Platform Debugger 개요](https://experienceleague.adobe.com/docs/platform-learn/data-collection/debugger/overview.html?lang=ko)를 참조하십시오.

1. 왼쪽 탐색 메뉴에서 **[!UICONTROL 분석]**&#x200B;을 클릭합니다. 디버거의 **[!UICONTROL 호스트 이름]** 섹션에 [!DNL Analytics] 추적 서버가 있습니다.

   ![Screen_DebuggerTrackServ 이미지](assets/Screen_DebuggerTrackServ.png)

### 브라우저 개발자 도구 사용 {#use-developer-tools}

1. 활동을 만든 페이지에서 브라우저의 개발자 도구를 엽니다. Google Chrome에서 오른쪽 상단의 세 개의 수직 줄임표를 클릭합니다. > **추가 도구** > **개발자 도구**.

   ![Chrome 개발자 도구](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-dev-tools.png)

1. **[!UICONTROL 네트워크]** 탭을 클릭합니다.

1. `/ss,`을(를) 필터링하여 [!DNL Analytics] 요청을 표시합니다. 추적 서버는 요청의 호스트 이름입니다.

   ![/ss search가 있는 Chrome 개발자 도구](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-search.png)

## 추적 서버 입력 {#enter-tracking-server}

추적 서버가 식별되면 활동의 설정에 입력합니다.

1. 필드의 전체 컨텐츠를 복사합니다.

1. 활동의 **[!UICONTROL 목표 및 설정]** 페이지에 있는 **[!UICONTROL 보고 설정]** 섹션에서 **[!UICONTROL 추적 서버]** 필드에 추적 서버 정보를 붙여 넣으십시오.

   >[!NOTE]
   >
   >**[!UICONTROL 추적 서버]** 필드를 사용할 수 있도록 **[!UICONTROL Analytics]**&#x200B;을(를) 활동의 **[!UICONTROL 보고 Source]**(으)로 선택합니다.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-analytics-tracking-server.md}}
