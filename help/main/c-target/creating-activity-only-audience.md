---
keywords: 대상자;대상자 규칙;대상자 만들기;대상자 생성;활동 전용;활동전용;임시
description: Adobe Target에서 한 활동에서만 사용되는 활동 전용 대상을 만드는 방법을 알아봅니다.
title: 활동 전용 대상 만들기
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 15%
---
# 활동 전용 대상 만들기 {#activity-only-audience}

>[!BEGINSHADEBOX]

**이 페이지에서:** 한 활동에서만 사용되는 대상을 만드는 방법과 활동 전용 대상으로 작업할 때 고려할 사항에 대해 알아봅니다.

>[!ENDSHADEBOX]

활동 전용 대상은 활동을 만드는 동안 안내가 있는 [!DNL Adobe Target]개의 3단계 워크플로우에서 만들어집니다. 이러한 애드혹 대상은 동일한 활동 내에서 재사용할 수 있지만 **[!UICONTROL 대상 라이브러리]**&#x200B;에 저장되지 않아 다른 활동에서 사용할 수 없습니다.

활동 전용 대상자는 다음과 같은 이점을 제공합니다.

* 대상자가 한 번만 필요한 경우 유용합니다. **[!UICONTROL 대상 라이브러리]**&#x200B;가 다시 사용되지 않는 대상으로 인해 복잡해지지 않도록 합니다.
* **[!UICONTROL 대상 라이브러리]**&#x200B;에 표시되지 않으므로 조직의 다른 사용자가 원치 않는 변경을 하지 않도록 방지됩니다.

## 활동 전용 대상자 만들기 {#create}

한 활동에서만 대상이 필요하므로 **[!UICONTROL 대상 라이브러리]**&#x200B;에 저장되지 않고 조직의 다른 사용자가 변경할 수 없는 경우 활동 전용 대상을 만드십시오.

1. [활동](/help/main/c-activities/activities.md)을 만드는 동안 **[!UICONTROL 타깃팅]** 페이지에서 대상을 선택하고 오른쪽 창 메뉴에서 **[!UICONTROL 대상 바꾸기]**&#x200B;를 클릭하십시오.

   ![대상자 바꾸기 선택 사항](assets/edit_audience.png)

1. **[!UICONTROL 대상자 만들기]**&#x200B;를 클릭합니다.

1. **[!UICONTROL 이 활동만]**&#x200B;을 클릭합니다.

   ![이 활동 전용 옵션](assets/activity-only-aud.png)

1. 특성을 설명하는 대상자 이름을 입력합니다.

1. 원하는 속성을 대상 빌더로 드래그하여 놓습니다.

   규칙을 사용하면 대상을 사이트 방문자의 하위 집합으로 제한할 수 있습니다. 각 규칙 유형에는 고유한 매개 변수가 있습니다. 자세한 내용은 [대상의 범주](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories)를 참조하십시오.

1. **[!UICONTROL 완료를 클릭합니다]**.

## 고려 사항 {#considerations}

활동 전용 대상으로 작업할 때는 다음 정보를 염두에 두십시오.

### 활동 전용 대상을 만들 위치 {#where-created}

* 활동 전용 대상은 **[!UICONTROL 시각적 경험 작성기]**(VEC) 또는 **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;에서 만들 수 있습니다. 이 기능은 이전 버전의 [!DNL Target]에서 세분화 규칙을 대체합니다.
* 기존 활동에 대한 구체화 내용은 활동 전용 대상으로 마이그레이션됩니다.
* 대상을 저장한 후에는 대상 유형(라이브러리 또는 활동 전용)을 변경할 수 없습니다.

### 상태 및 가시성 {#status}

* 활동 전용 대상의 상태는 **[!UICONTROL 사용됨]** 또는 **[!UICONTROL 사용되지 않음]**&#x200B;입니다. 사용되지 않음 활동 전용 대상은 활동을 저장할 때까지 표시됩니다. 활동을 저장할 때 대상을 사용하지 않은 상태로 두면 사용하지 않은 활동 전용 대상이 삭제된다는 경고 메시지가 표시됩니다.
* 대상자 정의 세부 사항은 대상자를 열지 않고도 대상자 선택기에서 액세스할 수 있는 팝업 카드에서 볼 수 있습니다.

### 대상자 결합 및 제외 규칙 {#combine-exclude}

* 여러 대상을 [결합](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)하여 활동 전용 대상을 만들 수 있습니다.
* 활동 전용 대상은 제외 규칙을 지원하지 않습니다. 다음 대체 방법에서는 제외 규칙을 사용할 수 있습니다.

  * [활동 전용 대상 대신 라이브러리 대상을 만들어 사용](/help/main/c-target/c-audiences/create-audience.md)합니다.
  * [여러 &#x200B;](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)(최대 20개) 라이브러리 대상을 활동 전용 대상으로 결합합니다. 대상을 조합할 때, 조합된 대상을 활동 전용 대상으로 저장하는 경우에도 개별 라이브러리 대상의 포함 및 제외 규칙을 사용할 수 있습니다.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
