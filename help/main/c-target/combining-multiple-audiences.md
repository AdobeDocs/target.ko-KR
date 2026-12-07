---
keywords: 대상자;대상자 규칙;대상자 결합;제외;제외 추가;제외하기;대상자 결합하기;임시 대상자;애드혹 대상자
description: 즉석으로 여러 대상(Adobe Experience Cloud 대상 및 [!DNL Target]개 대상)을 결합하여 임시 대상을 만드는 방법을 알아봅니다.
title: 여러 대상을 결합하여 새 대상을 만들 수 있습니까?
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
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
source-wordcount: '927'
ht-degree: 11%
---
# 여러 대상자 결합 {#combine-audiences}

>[!BEGINSHADEBOX]

**이 페이지에서:** 즉석으로 여러 대상을 결합하여 임시 대상을 만드는 방법과 활동에서 결합을 시작할 위치를 알아봅니다.

>[!ENDSHADEBOX]

즉석으로 여러 대상([!DNL Adobe Experience Cloud], [!DNL Adobe Experience Platform] 및 [!DNL Target] 대상)을 결합하여 임시 대상을 만듭니다. 제외 규칙을 만들 수도 있고 대상자를 규칙에서 제외할 수 있습니다.

>[!NOTE]
>
>[!DNL Adobe Experience Platform] 소스는 [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=ko){target=_blank}를 사용하는 모든 [!DNL Target] 고객이 사용할 수 있습니다. [!DNL Adobe Experience Platform]에서 사용할 수 있는 대상은 이 페이지에서 설명한 대로 그대로 사용하거나 기존 대상과 결합할 수 있습니다.
>
>자세한 내용은 [Adobe Experience Platform 대상 사용](/help/main/c-target/c-audiences/audiences.md#aep)을 참조하세요.

예를 들어 &quot;새 방문자&quot; 대상과 &quot;Chrome 사용자&quot; 대상을 특정 활동에 대해 결합하여 Chrome 브라우저를 사용하는 새 방문자를 타깃팅할 수 있습니다. 세 번째 대상을 만들어 **[!UICONTROL 대상]** 라이브러리에 저장하는 대신 활동을 만들거나 기존 활동을 편집하는 동안 두 대상을 결합할 수 있습니다.

또 다른 예로, 충성도 상태에 대한 특정 [!DNL Audience Manager] 대상을 포함하여 현재 세션 동안 충성도 프로그램에 등록한 사람들로 구성된 [!DNL Target] 대상과 결합하여 모든 충성도 고객을 타깃팅할 수 있습니다. 이 두 대상을 결합하는 것은 세 번째 영구 대상을 만드는 것보다 쉽습니다.

AND와 OR 연산자를 사용하여 최대 20개의 대상을 결합할 수 있습니다. 결합된 대상은 [!DNL Target] UI의 다양한 위치에서 만들고 사용할 수 있습니다.

## 대상 조합 {#combine}

**[!UICONTROL 대상 추가]** 페이지의 대상을 결합하여 **[!UICONTROL 대상]** 라이브러리에 저장되지 않은 임시 대상을 만듭니다. 이 페이지가 열리는 위치는 [대상 추가 페이지 열기](#open-add-audience)를 참조하십시오.

1. **[!UICONTROL 대상 추가]** 페이지에서 오른쪽 상단의 **[!UICONTROL 여러 대상 결합]**&#x200B;을 클릭합니다.

   ![단계 결과](assets/combine_multiple_audiences2.png)

1. 결합할 **[!UICONTROL 대상]**&#x200B;을(를) 끌어다 놓습니다.

   ![단계 결과](assets/combine_multiple_audiences1.png)

1. 결합된 대상에 대한 수사적 이름을 지정한 다음 **[!UICONTROL 완료]**&#x200B;를 클릭합니다.

### 섹션에 대상자 추가 {#add-to-section}

드래그 앤 드롭 기능을 사용하여 기존 섹션 내에 대상을 레벨 2 빌딩 블록으로 추가할 수 있습니다.

예를 들어 이전 예제의 결합된 대상에 Safari 사용자를 포함하려면 다음 예제와 같이 &quot;Safari 브라우저&quot; 대상을 검색하여 오른쪽의 &quot;Firefox 브라우저&quot; 상자로 드래그합니다.

![combine_multiple_audiences3 이미지](assets/combine_multiple_audiences3.png)

두 브라우저 유형 대상 사이의 연산자는 &quot;AND&quot;입니다. Firefox나 Safari를 사용하여 새로운 방문자를 위한 새로운 결합된 대상을 만들려면 **[!UICONTROL And]** 드롭다운 목록을 선택하여 &quot;OR&quot;로 변경하십시오. 모든 잠재적 대상자 구성원을 제외하는 규칙을 작성하지 않도록 주의하십시오. 예를 들어 고객이 Firefox와 Safari를 동시에 사용하여 페이지를 방문할 수는 없습니다.

>[!NOTE]
>
>연산자(AND 또는 OR)는 대상이 결합될 때 동일하게 유지되어야 합니다. 연산자는 혼합할 수 없습니다.

### 규칙에 제외 추가 {#add-exclusion}

규칙에 제외를 추가하려면 **[!UICONTROL 제외]**&#x200B;를 클릭하십시오.

![combine_multiple_audiences3a 이미지](assets/combine_multiple_audiences3a.png)

대상을 끌어다 놓습니다. 예를 들어 새 방문자에서 미국 방문자를 제외하려면 시장: 미국 대상을 상자로 드래그합니다.

이 결합된 대상은 Safari 또는 Firefox를 사용하여 사이트를 방문하는 모든 신규 방문자(San Francisco의 방문자 제외)를 포함합니다.

### 규칙에서 대상자 제외 {#exclude-audience}

규칙에서 대상을 제외하려면 **[!UICONTROL 제외]** > **[!UICONTROL 이 대상 제외]**&#x200B;를 클릭하십시오.

예를 들어 결합된 대상은 Firefox를 사용하는 사용자를 제외하고 사이트의 모든 새 방문자를 포함할 수 있습니다. Firefox를 사용하는 방문자를 제외하는 것은 여러 브라우저(Safari, Chrome 및 Internet Explorer)를 명시적으로 포함하지만 Firefox는 포함하지 않는 결합된 대상을 만드는 것보다 쉽고 빠릅니다.

## [!UICONTROL 대상자 추가] 페이지 열기 {#open-add-audience}

활동의 여러 위치에서 **[!UICONTROL 대상자 추가]** 페이지가 열립니다. 페이지가 열린 후 [대상자 결합](#combine)을 계속합니다.

### 활동을 만드는 동안 {#open-creating}

결합된 임시 대상은 3단계 안내가 있는 워크플로우 동안 활동의 **[!UICONTROL 타깃팅]** 페이지에서 만들 수 있습니다.

1. [활동](/help/main/c-activities/activities.md)을 만드는 동안 **[!UICONTROL 타깃팅]** 페이지에서 세 개의 세로 줄임표를 클릭한 다음 **[!UICONTROL 대상 바꾸기]**&#x200B;를 클릭합니다.

   ![단계 결과](assets/edit_audience.png)

### 지표 타깃팅에 사용 {#open-metric}

결합된 임시 대상은 활동의 **[!UICONTROL 목표 및 설정]** 페이지에서 만들어 지표 타깃팅에 사용할 수 있습니다. 다음 단계에서는 결합된 대상을 사용한 전환을 기반으로 타깃팅을 만듭니다.

1. [활동](/help/main/c-activities/activities.md)을 편집하거나 만드는 동안 **[!UICONTROL 목표 및 설정]** 페이지에서 성공 지표에 대해 **[!UICONTROL 전환]**&#x200B;을 선택한 다음 **[!UICONTROL Mbox 확인함]**&#x200B;을 작업으로 선택합니다.

1. **[!UICONTROL mbox 검색]** 필드에서 원하는 mbox를 선택합니다.

   ![combine_multiple_audiences4 이미지](assets/combine_multiple_audiences4.png)

1. 톱니바퀴 아이콘을 클릭한 다음, **[!UICONTROL 대상 타깃팅 추가]**&#x200B;를 클릭합니다.

1. **[!UICONTROL 대상/타깃팅 조건 추가]** 링크를 클릭하여 **[!UICONTROL 대상 추가]** 대화 상자를 표시합니다.

   ![combine_multiple_audiences5 이미지](assets/combine_multiple_audiences5.png)

### 보고에 사용 {#open-reporting}

보고에서 사용할 결합된 임시 대상은 활동의 **[!UICONTROL 목표 및 설정]** 페이지에서 만들 수 있습니다.

1. [활동](/help/main/c-activities/activities.md)을 편집하거나 만드는 동안 **[!UICONTROL 목표 및 설정]** 페이지에서 **[!UICONTROL 대상 추가]** 아이콘을 클릭하여 **[!UICONTROL 대상 추가]** 페이지를 표시합니다.

   ![combine_multiple_audiences6 이미지](assets/combine_multiple_audiences6.png)

### 활동 편집 중 {#open-editing}

기존 활동을 편집하는 동안 결합된 임시 대상을 만들 수 있습니다.

1. 다음 방법 중 하나로 편집할 활동을 엽니다.

   * **[!UICONTROL 활동]** 페이지에서 원하는 활동을 마우스로 가리킨 다음 **[!UICONTROL 편집]** 아이콘을 클릭합니다.
   * 원하는 활동을 클릭하여 연 다음, **[!UICONTROL 활동 편집]**&#x200B;을 클릭합니다.

1. **[!UICONTROL 구성]** > **[!UICONTROL 대상]** > **[!UICONTROL 여러 대상]**&#x200B;을 클릭합니다.

   ![구성 > 대상자 > 여러 대상자](assets/combine_multiple_audiences7.png)

1. 활동의 현재 대상 옆에 있는 [더 보기] 선택 사항 아이콘(3개의 수직 줄임표)을 클릭한 다음, **[!UICONTROL 대상 변경을 클릭합니다]**.

   ![대상자 변경](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
