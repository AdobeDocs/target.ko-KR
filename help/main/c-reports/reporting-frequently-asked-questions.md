---
keywords: 문제 해결;지표 불일치;FAQ;보고서;새 방문자;새 방문자;재방문자;재방문자;재방문자;새 방문
description: Adobe [!DNL Target] 보고에 대한 FAQ 및 답변 목록을 살펴보십시오.
title: '[!DNL Target] 보고에 대한 질문에 대한 답변은 어디에서 찾을 수 있습니까?'
feature: Reports
role: User
level: Intermediate
exl-id: 1a345a67-5050-4bd3-858d-99731d2c1dd3
TQID: 'https://experienceleague.adobe.com/Gy7-jh5QTTwq8xAkwkQKSkZ0rCnEef92NfnjeAQxnDM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '1392'
ht-degree: 23%
---
# 보고 FAQ

[!DNL Adobe Target]의 보고에 대한 FAQ 목록

## 보고 Q&amp;A의 새 방문자 및 재방문자 지표는 어떻게 계산됩니까? {#methodology}

새 방문자의 첫 번째 방문은 방문자가 사이트에서 활성 상태인 한 지속됩니다.
사용자가 30분 이상 비활성 상태인 경우 세션이 재설정됩니다. 세션을 재설정하면 이 방문자가 다음 방문 시 재방문자가 되거나 30분 동안 활동이 없으면 다시 활성화됩니다.
방문자가 하루 종일 사이트를 29분마다 이동하는 경우 이 방문자는 그 전날 새 방문자로 계산됩니다. 방문자가 30분 임계값을 절대 초과하지 않았으므로 세션이 재설정되지 않았습니다.

다음 정보는 새 방문자 및 재방문자를 계산하는 방법을 자세히 설명합니다. 이 두 세그먼트의 합계가 항상 총 방문자 수에 추가되지 않는 이유를 설명하는 예도 포함되어 있습니다.

### 새 방문자

다음 조건 중 하나가 충족되면 방문자가 새 방문자 세그먼트에 포함됩니다.

* 방문자가 사이트를 처음 방문하는 것입니다.
* 쿠키를 삭제한 이후 방문자가 사이트를 처음 방문하는 것입니다.
* [방문자 프로필 라이프타임](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md)이 만료된 이후 방문자가 사이트를 처음 방문하는 것입니다.

### 재방문자

방문자가 이전에 사이트를 방문하여 최소 30분간 떠났다가 동일한 쿠키로 다시 사이트에 돌아온 경우, 이 방문자는 재방문자 세그먼트에 포함됩니다. 방문자는 프로필 라이프타임 이내에 재방문하는 경우에 한해 재방문자가 됩니다.

프로필 라이프타임이 14일(기본값)로 설정되어 있다고 가정합니다. 다음 조건이 충족되는 경우 방문자가 재방문자 세그먼트에 포함됩니다.

* 방문자가 사이트를 처음 방문하고 새 방문자로 기록됩니다.
* 방문자는 사이트를 떠나지만 6일 후에 반환됩니다.

프로필 라이프타임이 14일로 설정되므로 이 방문자는 재방문자 세그먼트에 포함됩니다. 방문자가 6일 기간 내에 쿠키를 삭제한 경우 해당 방문자는 새 방문자 세그먼트에 포함됩니다.

### 지표 수 간의 불일치를 설명하는 예

**예 1**: 이 두 세그먼트를 활동에 적용하면 새 방문자 세그먼트와 재방문자 세그먼트가 항상 총 방문자 수에 합산되지 않습니다.

새 방문자 및 재방문자에 대해 위에서 언급한 조건을 고려하는 다음 예를 생각해 보십시오.

* 방문자가 처음으로 사이트를 방문하고 새 방문자로 계산됩니다.
* 재방문자에 대해 조건이 충족되면 방문자가 사이트를 재방문하고 재방문자로 계산됩니다.

이 방문자는 새 방문자 및 재방문자 세그먼트에서 모두 계산되지만 활동의 전체 방문자 수에서 단일 방문자로 계산됩니다.

**예 2**: 새 방문자 수와 재방문자 수의 불일치는 활동의 [성공 지표](/help/main/c-activities/r-success-metrics/success-metrics.md)를 구성하는 방법에도 따라 다릅니다.

예:

몇 명의 새로운 방문자가 사이트를 방문하며 활동을 수행할 자격이 있습니다. 이러한 새 방문자는 새 방문자 세그먼트에 계산됩니다. 이러한 모든 방문자는 해당 활동에 대한 방문도 기록했습니다.

일부 방문자가 &quot;증분 카운트 및 사용자를 활동에 유지&quot;로 구성된 전환 지표에 도달했습니다. 이러한 사용자 중 일부가 전환 지표에 여러 번 도달한다고 가정할 때 전환 지표가 증가하지 않습니다. 그러나 이 설정을 지정하면, 일부 사용자가 전환 지표를 히트한 다음 홈 페이지로 다시 이동하여 활동에 다시 자격을 부여하고 새 방문을 기록할 수 있습니다.

## [!UICONTROL 경험 타깃팅]&#x200B;(XT) 보고서에 제어 경험에 대한 지표가 포함되는 이유는 무엇입니까?

XT 활동에는 항상 제어 경험이 있어야 합니다. 매우 일반적인 시나리오인 [!UICONTROL A/B 테스트] 활동과 유사한 방식으로 XT 활동을 사용하는 경우 제어 경험 데이터가 유용합니다. 보고서에서 유용하지 않은 경우 제어 경험 데이터를 무시할 수 있습니다.

## 다른 [!DNL Adobe Experience Cloud] 솔루션보다 [!DNL Target]에서 방문 횟수가 더 적은 이유는 무엇입니까? {#section_7E626FDB417E41B8B58BBF30FB207409}

[!DNL Target]이(가) 보고한 방문 횟수와 같은 지표 수치는 다음과 같은 여러 가지 이유로 다른 [!DNL Experience Cloud] 솔루션에서 보고된 수치보다 항상 낮습니다.

* [!DNL Target]은 활동에 대해 자격이 되는 방문자에 대해서만 방문을 카운트하고, 다른 솔루션에서는 방문자를 페이지로 유도한 활동과 관계없이 페이지를 표시하는 방문자에 대한 방문을 카운트합니다.
* 서로 다른 활동이 한 곳에서 경합하는(함께 수행할 수 없는) 상황이 있을 수 있습니다. 그 결과, 방문자는 웹 페이지에 있는 [!DNL Target]에서 보고하는 지표 수치에 영향을 주는 다른 컨텐츠를 보게 됩니다.

## 내 활동의 보고서에 사용할 수 있는 데이터가 없는 이유는 무엇입니까? {#section_E4722F6445884130951DF79981C8289B}

활동의 콘텐츠가 방문자에게 성공적으로 전달되었지만 해당 보고서에 데이터가 들어 있지 않은 경우 다음과 같은 오류 메시지가 표시될 수 있습니다. &quot;선택한 보고서 설정에 사용할 수 있는 데이터가 없습니다.&quot;

활동 보고서에서 데이터가 누락된 몇 가지 가능한 이유는 다음과 같습니다.

* 보고서 설정에 올바른 환경이 선택되어 있지 않습니다.
* 제어 경험에 할당된 트래픽이 없습니다.

### 보고서 설정에 올바른 환경이 선택되어 있지 않습니다.

활동의 콘텐츠가 사용자에게 전달되었지만 해당 보고서에 데이터가 들어 있지 않은 경우 보고서의 설정에 올바른 환경([호스트 그룹](/help/main/administrating-target/hosts.md))이 선택되어 있는지 확인하십시오.

활동의 보고서에 대한 환경을 변경하려면 다음을 수행하십시오.

1. **[!UICONTROL 활동]**&#x200B;을 클릭하고 목록에서 원하는 활동을 클릭한 다음, **[!UICONTROL 보고서]** 탭을 클릭합니다.
1. 톱니바퀴 아이콘을 클릭하여 보고서 설정을 구성합니다.

   ![A/B 설정 대화 상자](/help/main/c-reports/c-report-settings/assets/ab_settings_dialog.png)

1. **[!UICONTROL 환경]** 드롭다운 목록에서 **[!UICONTROL 프로덕션]**&#x200B;을 선택합니다.

   개발 환경이 선택되어 있지 않은 경우에는 보고서 데이터를 사용하지 못할 수 있습니다.

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

환경에 대한 자세한 내용은 [호출](/help/main/administrating-target/hosts.md#concept_516BB01EBFBD4449AB03940D31AEB66E)를 참조하십시오.

### 제어 경험에 할당된 트래픽이 없습니다.

활동의 콘텐츠가 사용자에게 전달되었지만 해당 보고서에 데이터가 들어 있지 않은 경우 트래픽이 있는 경험을 제어 경험으로 사용하는지 확인하십시오.

1. **[!UICONTROL 활동]**&#x200B;을 클릭하고 목록에서 원하는 활동을 클릭한 다음, **[!UICONTROL 보고서]** 탭을 클릭합니다.
1. 톱니바퀴 아이콘을 클릭하여 보고서 설정을 구성합니다.

1. **[!UICONTROL 컨트롤]** 드롭다운 목록에서 트래픽을 받는 환경을 선택합니다.

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

>[!NOTE]
>
>[!UICONTROL AP(Automated Personalization]) 활동을 업데이트하고 제어 경험을 트래픽을 받는 경험으로 변경하는 방법에 대한 자세한 내용은 [제어 경험 선택](/help/main/c-activities/t-automated-personalization/experience-as-control.md)을 참조하십시오.


## A/B 또는 MVT 활동에서 경험 간의 트래픽 분할이 불균일한 이유는 무엇입니까? {#uneven}

예를 들어 트래픽 분할을 50/50 또는 25/25/25/25로 설정했지만 보고에서 경험 간에 상당히 다른 분포가 보입니다. [!DNL Target] 보고에는 불균형한 방문자 수에 대한 몇 가지 이유가 있습니다.

* [!DNL Target] 활동을 처음 시작하면 [!DNL Target]에서 경험 전달을 최적화하는 데 사용하는 에지 노드 아키텍처로 인해 트래픽 분포가 균일하지 않을 수 있습니다. 가장 좋은 방법은 활동에게 더 많은 데이터를 수집할 시간을 주는 것이며 배포가 정상화됩니다. [!DNL Adobe Target] 아키텍처 및 Edge 노드에 대한 자세한 내용은 [Adobe Target 작동 방식](/help/main/c-intro/how-target-works.md)을 참조하십시오.
* [!DNL Target] 또는 [!DNL Analytics]에 있고 **[!UICONTROL 방문 횟수]** 지표를 사용하는 경우 [!DNL Target]은(는) 방문자 기반 시스템이며 A/B 또는 MVT 테스트에 대한 트래픽 분포가 방문자 수준에서 할당됩니다. 따라서 **[!UICONTROL 방문]** 지표를 사용하여 활동 결과를 검사하는 경우 특정 방문자가 여러 번 방문할 수 있으므로 트래픽 분산이 균일하지 않게 나타날 수 있습니다. 방문자는 활동 성능을 평가할 때 표준화된 지표입니다.
* A/B 및 MVT 테스트의 모범 사례는 트래픽 분할을 균일하게 유지하는 것입니다. 테스트 중에 경험 간의 트래픽 분포(예: 90/10에서 50/50)를 변경하면 경험 간에 방문자가 고르지 않을 수 있습니다. 낮은 트래픽 경험은 &quot;따라잡을 수 없음&quot;일 수 있습니다.
* 위의 모범 사례를 따르고 있고 트래픽 분할이 시간이 지남에 따라 정규화되지 않는 경우 다음을 확인해야 합니다.

  * 최신 at.js 라이브러리를 사용하고 있습니까? 현재 버전 및 관련 릴리스 정보에 대한 자세한 내용은 [at.js 버전 세부 사항](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}을 참조하십시오.

  * 리디렉션 테스트입니까? 페이지에서 태그가 실행되는 타이밍이 올바르지 않으면 트래픽 분할이 균일하지 않을 수 있습니다. 특히 [!DNL Analytics]을(를) [!DNL Target] 활동의 데이터 소스로 사용할 때 그렇습니다. Analytics for Target(A4T)을 사용하는 리디렉션 활동에 대한 트래픽 분포가 불균일한 문제를 해결하기 위한 자세한 내용은 [리디렉션 오퍼 - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)를 참조하십시오.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reporting-frequently-asked-questions.md}}
