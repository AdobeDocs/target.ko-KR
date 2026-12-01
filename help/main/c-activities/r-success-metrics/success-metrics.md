---
keywords: 타깃팅;성공;전환 지표;페이지 점수 지표;페이지 보기 지표;매출 지표;사이트에서 보낸 시간 지표;예상값;고급 설정;성공 지표;고급 설정;종속성;종속;증분 카운트 및 사용자를 활동에 유지;증분 카운트, 사용자 해제 및 재입력 허용;증분 카운트, 사용자 해제 및 재입력에서 막대
description: 활동의 성공을 결정하는 데 도움이 되는 성공 지표에 대해 알아봅니다. 성공 지표에는 전환, 매출, 페이지 보기 수, 사용자 지정 점수 및 사이트에서 보낸 시간이 포함됩니다.
title: 성공 지표란 무엇입니까?
feature: Success Metrics
role: User
level: Beginner, Intermediate
exl-id: 38d5314d-4950-4106-a058-0d221faf5a24
TQID: 'https://experienceleague.adobe.com/utsuikYtBrKHv0bbdIu1KmlFyjXMgoC-2yaOP3-QJr8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1507'
ht-degree: 16%
---
# [!UICONTROL 성공 지표] {#success-metrics}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]에서 사용할 수 있는 성공 지표(전환, 매출 및 참여), 사용자 지정 지표를 만드는 방법, 고급 설정이 지표의 계산 방식을 변경하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]의 성공 지표는 활동의 성과를 측정하는 데 도움이 되는 주요 지표입니다. 이러한 지표는 전환, 방문자당 매출 및 고객 참여와 같은 중요한 비즈니스 결과를 캡처하여 특정 경험이나 오퍼의 영향을 평가할 수 있도록 합니다.

예를 들어 새 프로모션이 방문자당 매출을 늘리는지 또는 장바구니에 더 많은 항목을 추가하는지 여부를 추적할 수 있습니다. 또한 성공 지표는 등록, 체크아웃 또는 구매 프로세스와 같은 사용자 흐름의 문제를 식별하는 데 도움이 되는 동시에 전체 방문자 행동에 대한 통찰력을 제공합니다.

* [사용 가능한 성공 지표](#overview): 전환, 매출 및 참여
* [사용자 정의 성공 지표](#custom-metrics)
* [고급 설정](#section_7CE95A2FA8F5438E936C365A6D43BC5B): 종속성, 목표 후 결과 및 카운트가 증가하는 방법

## 사용 가능한 성공 지표 {#overview}

[!DNL Target]에서 성공 지표는 정확한 보고 및 효과적인 추적을 위해 권장 설정으로 사전 구성됩니다.

기본적으로 전환 이벤트는 **[!UICONTROL 증분 카운트 및 사용자를 활동에 유지].** 설정을 사용합니다. 이 설정은 각 방문자가 전환으로 한 번만 계산됨을 의미합니다. 반복 전환은 계산되지 않습니다. 이러한 방문자는 세션 내내 활동 컨텐츠를 계속 볼 수 있습니다.

동일한 설정을 사용하는 매출 지표의 경우, 방문자의 첫 번째 순서만 주문 세부 사항을 기록합니다. 후속 주문은 전환 수를 증가시키지만 **[!UICONTROL 방문자당 매출(RPV)]**, **[!UICONTROL 평균 주문 가격(AOV)]** 또는 [!DNL Total Sales]과 같은 매출 기반 지표에는 기여하지 않습니다. 이러한 추가 주문은 **[!UICONTROL 주문 세부 사항]** 보고서에서도 제외됩니다.

>[!NOTE]
>
>[Analytics를 보고 소스로 사용](/help/main/c-integrating-target-with-mac/a4t/a4t.md)(A4T)하는 활동의 경우 목표 지표는 항상 &quot;**[!UICONTROL 증분 카운트 및 사용자를 활동에 유지]**&quot; 및 &quot;**[!UICONTROL 노출 시마다]**&quot; 설정을 사용합니다. 이러한 설정은 *구성할 수 없습니다*.

다음 성공 지표는 **[!UICONTROL 목표 및 설정]** 단계 아래의 **[!UICONTROL 활동 설정]** 페이지의 **[!UICONTROL 보고 설정]** 섹션에서 구성할 수 있습니다.

| 성공 지표 | 측정 방법 | 정의 |
|--- |--- |--- |
| **[!UICONTROL 전환]** | 전환 기반 | 전환은 방문자가 사용자가 정의한 사이트에서 작업을 수행할 때입니다. 예를 들면 다음과 같습니다 <ul><li>페이지 확인함</li><li>mbox 확인함</li><li>요소를 클릭함</li></ul>전환은 방문자당 한 번 또는 방문자가 전환을 완료할 때마다 계산됩니다. |
| **[!UICONTROL 매출]** | 전환 기반 | 방문에서 생성된 수익입니다. 조회한 mbox를 기준으로 한 개의 매출 지표만 선택할 수 있습니다. 활동 설정 대신 **[!UICONTROL 보고서]** 섹션에서 매출 보기(RPV, AOV, 총 판매 또는 주문)를 선택합니다. [매출 보고 보기 간 전환](#revenue-views)을 참조하세요. |
| **[!UICONTROL 참여]** | 참여 기반 | 방문에서 생성된 참여. 다음 참여 지표 중에서 선택할 수 있습니다.<ul><li>**[!UICONTROL 페이지 보기 수]**: 각 고유 방문은 전환으로 계산됩니다.</li><li>**[!UICONTROL 사용자 지정 점수]**: 방문자가 활동의 첫 번째 디스플레이 [!DNL Target] 요청을 처음 본 시점부터 시작하여 사이트에서 방문한 페이지에 할당된 값에 따라 집계된 점수입니다. [캡처 점수](/help/main/c-activities/r-success-metrics/capture-score.md)를 참조하세요.</li><li>**[!DNL Time on Site]**: 방문자가 활동의 첫 번째 디스플레이 [!DNL Target] 요청을 본 시점부터 세션의 요청이 있는 최종 페이지 로드까지 방문에서 보낸 시간(초)입니다.</li></ul> |

참여 기반 지표(전환 기반 및 매출 기반 지표와 달리)의 경우 방문자는 각 방문에서 활동 자격을 다시 부여하여 해당 세션에 대한 카운트를 늘려야 합니다. 연관된 지표는 적격 재확인 이후 증가하기 시작하고, 각 방문자의 세션 종료 시 중지됩니다. 세션은 활동이 없는 경우 30분 후에 종료됩니다. 따라서 테스트 중에는 결과가 즉시 표시되지 않지만 해당 세션의 모든 결과는 세션이 종료된 후 몇 분 내에 사용할 수 있습니다.

## 사용자 정의 성공 지표 {#custom-metrics}

사용자 지정 성공 지표를 만들 수도 있습니다. 성공 지표를 선택한 후에 방문자가 목표를 달성하기 위해 수행한 작업을 선택합니다. 예를 들어, **[!UICONTROL 전환]** 지표를 선택하고, 이 지표를 방문자당 한 번씩 계산되도록 설정한 다음, 방문자가 특정 페이지(또는 페이지 세트)를 보거나, 특정 [!DNL Target] 요청을 보거나, 특정 링크를 클릭할 때 성공 여부를 설정합니다. 단계는 [지표 설정](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-set-metrics.md)을 참조하세요.

활성화된 경우 **[!UICONTROL 한 전환의 예상 값]** 필드는 목표에 대한 값을 제공하지만 다른 지표에 대한 값은 제공하지 않습니다.

* 이 값을 사용하면 [!DNL Target]에서 예상 매출액 상승도를 계산할 수 있습니다.
* 필드는 선택 사항입니다. 하지만 비수익 지표에 대한 증분 매출은 이 필드 없이 계산할 수 없습니다.
* **[!UICONTROL 페이지 점수]** 지표에 대해 필드를 사용할 수 없습니다.
* 모든 매출 지표(**[!UICONTROL 방문자당 매출]**, **[!UICONTROL 평균 주문 가격]**, **[!UICONTROL 총 매출]** 및 **[!UICONTROL 주문 수]**)에 대해 예상 값은 **[!UICONTROL 방문자당 매출]**&#x200B;을 사용합니다. 데이터 유형은 통화입니다.

자세한 내용은 [매출 상승도 평가](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)를 참조하십시오.

활동에 대해 선택하는 성공 지표는 활동에 대한 보고서를 볼 때 보고서 설정에서 사용할 수 있습니다. **[!UICONTROL 사용자 지정 점수]** 및 **[!UICONTROL 방문자당 매출]**&#x200B;과 같은 일부 지표에는 주문 합계 및 주문 ID와 같은 정보를 전달하는 사용자 지정 구현이 필요합니다.

### 매출 보고 보기 간 전환 {#revenue-views}

매출 보고서는 기본적으로 **[!UICONTROL 방문당 매출(RPV)]** 보기에서 열리므로 활동 설정 중에 선택할 필요가 없습니다. 결과를 검토하는 동안 언제든지 다른 보기로 전환할 수 있습니다.

매출 보고 보기 간에 전환하려면 다음을 수행합니다.

1. **[!UICONTROL 활동]**&#x200B;을 열고 **[!UICONTROL 보고서]** 섹션으로 이동합니다.

1. ![](assets/Smock_Gears_18_N.png)을(를) 클릭하고 필요한 지표 보기를 선택합니다.

   * **[!UICONTROL RPV(방문자당 매출)]**
   * **[!UICONTROL AOV(평균 주문 가격)]**
   * **[!UICONTROL 총 판매]**
   * **[!UICONTROL 주문 속도]**

   ![](assets/change-view.png)

**[!UICONTROL RPV(방문당 매출)]**&#x200B;은(는) 다른 옵션을 선택하지 않는 한 표시된 보기로 유지됩니다. 이 선택 사항은 보고서에 표시된 지표에만 영향을 주고 게재 지표에는 영향을 주지 않습니다.

## 고급 설정 {#section_7CE95A2FA8F5438E936C365A6D43BC5B}

고급 설정을 사용하여 성공을 측정하는 방법을 관리할 수 있습니다. 옵션에는 종속성 추가, 활동에 사용자를 유지할지 또는 제거할지 선택, 참가자 당 한 번 또는 노출 시마다 지표를 계산할지 여부가 포함됩니다.

**[!UICONTROL 고급 설정]** 옵션에 액세스하려면 **[!UICONTROL 추가 작업]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmallListVert.svg))을 클릭한 다음 **[!UICONTROL 고급 설정]**&#x200B;을 클릭합니다.

![고급 설정 메뉴](/help/main/c-activities/r-success-metrics/assets/advanced-settings-refresh.png)

>[!NOTE]
>
>[!DNL Adobe Analytics]를 보고 소스로 사용하는 경우 설정은 [!DNL Analytics] 서버에서 관리됩니다. **[!UICONTROL 고급 설정]** 옵션을 사용할 수 없습니다. 자세한 내용은 [Adobe Target용 보고 소스로서의 Adobe Analytics(A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)을 참조하십시오.

옵션 &quot;**[!UICONTROL 사용자가 이 목표를 접하면 어떻게 됩니까]**&quot; 및 &quot;**[!UICONTROL 카운트가 어떻게 증분됩니까]**&quot;에 대한 자세한 내용은 [사용자가 이 목표 지표를 접하면 어떻게 됩니까?](#what-happens)를 참조하십시오.

### 종속성 추가 {#add-dependency}

고급 설정을 사용하여 종속적 성공 지표를 만들고, 방문자가 먼저 다른 지표에 도달하는 경우에만 지표를 1씩 증분할 수 있습니다. 예를 들어, 방문자가 전환하기 전에 해당 오퍼를 클릭하거나 특정 페이지에 도달한 경우에만 테스트 전환이 유효할 수 있습니다.

종속성 기능은 다음에 대해 *지원되지 않습니다*.

* **[!UICONTROL 권장 사항]** 활동. 이 기능은 다른 모든 활동 유형에 대해 지원됩니다.
* [Analytics를 보고 소스로 사용](/help/main/c-integrating-target-with-mac/a4t/a4t.md)하는 경우(A4T).
* 페이지 확인함 지표 유형.
* VEC(시각적 경험 작성기) 활동에 대한 &quot;요소를 클릭함&quot; 지표 유형입니다.
* 다른 지표가 종속될 때 고급 옵션 **[!UICONTROL 카운트가 어떻게 증분됩니까]**&#x200B;가 &quot;모든 노출&quot; 또는 &quot;모든 노출(새로 고침 제외)&quot;로 설정된 성공 지표입니다.

  성공 지표가 노출 시마다 증가하도록 설정되어 있으면 [!DNL Target]은(는) 방문자가 이 성공 지표를 방문할 때마다 방문자를 다시 계산합니다. 그런 다음 [!DNL Target]은(는) 성공 지표 &quot;멤버십&quot;을 0으로 재설정하여 다음 노출 시 다시 카운트될 수 있도록 합니다. 따라서 이 지표를 먼저 확인해야 하는 다른 지표가 있으면 [!DNL Target]은(는) 사용자가 첫 번째 지표를 보았음을 인식하지 못합니다.

종속 성공 지표는 다음과 같은 경우 전환되지 않습니다.

* metric1이 metric2에 종속되고 metric2가 metric1에 종속되는 순환 종속성을 만드는 경우 두 지표 모두 전환될 수 없습니다.
* **[!UICONTROL Automated Personalization]** 활동은 사용자를 해제하고 전환 지표에 도달하면 활동을 다시 시작하므로 전환 지표에 종속되는 지표는 전환되지 않습니다.

### 사용자가 이 목표 지표에 도달한 후에 어떤 상황이 진행됩니까? {#what-happens}

고급 설정을 사용하여 사용자가 목표 지표에 도달한 후에 발생하는 결과를 결정합니다. 다음 표에는 사용 가능한 옵션이 나와 있습니다.

| 사용자가 이 목표 지표에 접한 이후 | 옵션 |
|--- |--- |
| **[!UICONTROL 증분 카운트 및 사용자를 활동에 유지]** | 카운트가 증분되는 방식 지정:<ul><li>응모자마다 한 번(기본값)</li><li>노출 시마다, 페이지 새로 고침 제외</li><li>노출 시마다</li></ul> |
| **[!UICONTROL 증분 카운트, 사용자 해제 및 재입력 허용]** | 방문자가 활동을 다시 입력하는 경우 방문자에게 표시되는 경험을 선택합니다.<ul><li>동일 경험(기본값)</li><li>임의 경험</li><li>확인되지 않은 경험</li></ul> |
| **[!UICONTROL 증분 카운트, 사용자 해제 및 재입력 금지]** | 활동 콘텐츠 대신 사용자에게 표시되는 콘텐츠를 결정합니다.<ul><li>동일 경험, 추적 없음(기본값)</li><li>기본 콘텐츠 또는 기타 활동 콘텐츠</li></ul> |

>[!NOTE]
>
>지표를 **[!UICONTROL 증분 카운트]** 옵션(위에서 설명) 중 하나로 구성하는 경우 지표 카운트는 방문자 수준에서만 참가자 당 한 번씩 올바르게 증가합니다. 지표 수는 방문 수준에서 모든 새 세션에 대해 방문당 한 번씩 증가합니다.

### 카운트는 어떻게 증가합니까? {#count-increment}

원하는 비헤이비어를 선택합니다.

* 응모자마다 한 번
* 노출 시마다(페이지 새로 고침 제외)
* 노출 시마다

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-r-success-metrics-success-metrics.md}}
