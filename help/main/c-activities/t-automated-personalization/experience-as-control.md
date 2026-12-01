---
keywords: 경험;제어;자동화된 개인화;자동 타겟
description: '[!DNL Adobe Target]에서 [!UICONTROL Automated Personalization] (AP) 또는 [!UICONTROL 자동 타겟] 활동을 만드는 동안 컨트롤로 사용할 환경을 선택하는 방법을 알아봅니다.'
title: '[!UICONTROL Automated Personalization] 활동에서 특정 환경을 제어로 사용하려면 어떻게 해야 합니까?'
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Automated Personalization, Auto-Target
role: User
level: Intermediate, Experienced
solution: Target,Analytics
exl-id: a0a36ace-3cba-4d8d-9bbd-e35204ff6453
TQID: 'https://experienceleague.adobe.com/a-lIVDWxeAi-VCp7-lLD-zaClCDCKJGfa25XMKF0vZA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 3%
---
# 제어 경험 선택 {#experience-as-control}

>[!BEGINSHADEBOX]

**이 페이지에서:** **[!UICONTROL Automated Personalization]** 또는 **[!UICONTROL 자동 타겟]** 활동의 컨트롤을 선택하는 방법과 특정 환경을 제어로 사용할 때 고려할 사항에 대해 알아봅니다.

>[!ENDSHADEBOX]

AP([**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview)) 또는 AT([**[!UICONTROL 자동 타겟]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md)) 활동을 만드는 동안 제어로 사용할 특정 경험이나 임의로 제공된 경험을 선택할 수 있습니다. 활동에 구성된 트래픽 할당 비율에 따라 제어 트래픽이 관련 경험으로 라우팅되므로 제어 트래픽에 대해 개인화된 트래픽의 성능 보고서를 평가할 수 있습니다.

수동 **[!UICONTROL A/B 테스트]**&#x200B;에서는 제어로 표시되는 보고를 변경할 수 있으며, 해당 제어의 모든 경험에 트래픽이 임의로 제공되므로 해당 경험에서 상승도가 계산됩니다. **[!UICONTROL Automated Personalization]** 및 **[!UICONTROL 자동 타겟]** 활동에서 컨트롤은 방문자 트래픽이 제공되는 방식에 영향을 미치므로 신중하게 선택하십시오.

컨트롤에는 두 가지 옵션을 사용할 수 있습니다.

* **임의로 제공되는 경험:** 트래픽의 제어 비율은 방문자의 프로필을 고려하지 않고 활동의 모든 경험을 임의로 제공합니다. 활동 내에서 **[!UICONTROL A/B 테스트]**&#x200B;처럼 작동하며 결과를 분석하는 데 도움이 되는 각 경험 또는 오퍼의 개인화되지 않은 전환율을 표시합니다.

* **특정 경험:** 트래픽의 제어 비율은 해당 경험만 임의로 처리합니다. 이 옵션을 사용하면 [!DNL Target] 개인화 모델에서 제공하는 트래픽을 기본 홈 페이지와 같이 정의한 특정 경험과 비교할 수 있습니다.

## 고려 사항 {#considerations}

특정 경험을 제어로 사용할 때는 다음 사항을 염두에 두십시오.

* 이미 라이브 활동에서 제어 경험을 변경하는 것은 권장되지 않습니다. 선택한 최신 제어 경험은 이전 보고서가 다른 경험을 기반으로 하는 경우에도 보고에서 이름이 지정됩니다.

* 제어 경험은 삭제하지 않는 것이 좋습니다.

* 특정 경험이 있는 라이브 활동에 제어로 많은 새 오퍼 또는 경험을 추가하는 것은 권장되지 않습니다.

* **[!UICONTROL Automated Personalization]** 활동에서는 해당 경험을 볼 수 있는 사람을 추가로 제한할 수 있는 제어 경험에 타깃팅을 포함하는 것은 권장되지 않습니다.

* **[!UICONTROL Automated Personalization]** 활동에서 특정 경험을 선택한 경우 상승도 및 신뢰도 정보는 오퍼 수준 보고서에서 *사용할 수 없음*&#x200B;입니다. 특정 경험의 전환율과 오퍼의 전환율을 비교하는 것은 단위의 차이로 인해 논리적이지 않기 때문이다. 상승도 및 신뢰도 정보는 활동에 대한 전체 &quot;타깃팅된&quot; 트래픽 수준과 &quot;제어&quot; 트래픽 수준에서 사용할 수 있으며, &quot;무작위&quot;가 제어로 선택된 경우 모든 수준에서 사용할 수 있습니다. **[!UICONTROL 자동 타겟]** 활동에서 사용할 수 있는 정보는 선택한 제어 유형에 관계없이 동일합니다.

* 특정 경험을 제어로 선택하면 모든 제어 트래픽이 단일 경험 또는 오퍼 세트로 이동합니다. 무작위 제어를 사용하면 제어 트래픽이 활동의 경험 또는 오퍼 수로 분할됩니다. 따라서 일반적으로 특정 경험이 있는 컨트롤로 유입되는 트래픽이 많이 필요하지 않습니다. 10%는 시작하기에 좋은 장소입니다.

* 특정 경험이 있는 라이브 활동에 다음 중 하나를 제어로 수행하면 제어가 이전에 선택한 특정 경험 대신 임의로 제공된 경험으로 자동 재설정됩니다.

  * 경험을 삭제합니다.
  * 위치 또는 오퍼를 제거합니다(**[!UICONTROL Automated Personalization]**&#x200B;만 해당).
  * 중복 오퍼를 제거하거나 제외 그룹을 통해 수동으로 경험을 제외합니다(**[!UICONTROL Automated Personalization]**&#x200B;만 해당).


## 특정 경험을 제어로 지정 {#specify-control}

특정 경험을 제어로 지정하면 개인화된 트래픽에 현재 기본 경험과 같이 활동의 보고서에서 비교할 알려진 경험을 제공합니다.

1. [**[!UICONTROL Automated Personalization &#x200B;]**&#x200B;활동](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) 또는 [**[!UICONTROL 자동 타겟]** 활동](/help/main/c-activities/auto-target/create-auto-target.md#create-auto-target-activity)을 만들거나 편집하는 동안 필요에 따라 경험을 구성하십시오.

1. **[!UICONTROL 타깃팅]** 페이지(3단계 안내 워크플로의 2단계)에서 제어 환경을 클릭하여 오른쪽 창에 **[!UICONTROL 제어]** 옵션을 표시합니다.

   ![컨트롤 창](/help/main/c-activities/t-automated-personalization/assets/control.png)

1. **[!UICONTROL 제어]** 드롭다운 목록에서 **[!UICONTROL 임의 경험]**&#x200B;을 선택하거나 제어로 사용할 경험을 선택합니다.

1. **[!UICONTROL 트래픽 할당]** 컨트롤을 클릭한 다음 제어 경험과 다른 경험에 대한 트래픽 할당을 지정합니다.

   ![트래픽 할당 레일](/help/main/c-activities/t-automated-personalization/assets/traffic-allocation.png)

   특정 경험 컨트롤의 경우 10%~30%가 권장됩니다.

1. **[!UICONTROL 목표 및 설정]** 페이지를 계속 진행합니다.

활동이 활성 상태가 되면 해당 보고서는 개인화된 트래픽을 사용자가 선택한 제어 경험과 비교합니다. 일부 변경 사항은 제어가 임의로 제공된 경험으로 자동 재설정되므로 라이브 활동을 변경하기 전에 [고려 사항](#considerations)을 검토하십시오.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-experience-as-control.md}}
