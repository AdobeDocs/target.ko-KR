---
keywords: 시간대;시작 날짜;종료 날짜;시작/종료 날짜;시간대;타깃팅 일정;주 분할;일 분할;분할
description: 시작 및 종료 날짜 및 시간을 사용하여 특정 시간대 동안 사이트를 방문하는 사용자를 타겟팅하는 방법에 대해 알아봅니다.
title: 특정 시간에 내 사이트를 방문하는 방문자를 타겟팅할 수 있습니까?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '520'
ht-degree: 9%
---
# [!UICONTROL 시간대] {#time-frame}

>[!BEGINSHADEBOX]

**이 페이지에서:** 특정 시간대 동안 사이트에 액세스하는 방문자를 타깃팅하는 방법과 주/요일 분할로 되풀이되는 패턴을 설정하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

대상 빌더의 [!UICONTROL 시간대] 범주는 [!DNL Adobe Target]의 시작 및 종료 날짜와 시간을 특정 시간대 동안 사이트를 방문하는 대상 사용자에게 추가합니다. 주 및 일 분할 옵션은 대상 타깃팅에 대한 반복 패턴을 만듭니다.

## 시간대에 대한 대상자 만들기 {#create}

특정 기간 동안만, 또는 특정 요일 및 시간에만 콘텐츠를 표시할 대상을 만듭니다.

1. [!DNL Target] 인터페이스에서 **[!UICONTROL 대상]** > **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.

1. 대상자의 이름을 지정하고 선택적 설명을 추가합니다.

1. **[!UICONTROL 시간대]**&#x200B;를 대상 빌더 창으로 끌어서 놓습니다.

   ![target_timeframe_dialog 이미지](assets/target_timeframe_dialog.png)

1. 대상의 **[!UICONTROL 시작]** 및 **[!UICONTROL 종료]** 날짜 및 시간을 지정하십시오.

   활동의 일정에 따라 타겟팅을 시작하려면 시작 날짜를 비워 둡니다. 활동의 종료 날짜 및 시간까지 타겟팅을 계속하려면 종료 날짜를 비워 두십시오.

   시작 날짜와 종료 날짜를 모두 비워 둘 수도 있습니다. 이 기능을 사용하면 활동 수준에서 시작 및 종료 날짜를 제어하면서 여러 활동에서 동일한 대상(대상 복사본을 만들지 않고)을 사용할 수 있습니다.

   >[!NOTE]
   >
   >다음 사항을 고려하십시오.
   >
   >* 시작 및 종료 날짜의 시간대는 GMT +/- NN:NN(으)로 표시됩니다. 여기서 NN:NN은(는) GMT로부터의 오프셋으로서, 방문자의 시간대가 아닌 계정 수준 시간대를 반영합니다. 예를 들어, 캘리포니아 시간대는 GMT -08:00로 표시됩니다.
   >
   >* [!DNL Target] 시간 대상은 일광 절약 시간제(DST) 변경을 고려하지 않습니다. 일광 절약 시간 변경 사항을 고려하려면 대상을 수동으로 다시 저장해야 합니다.

1. (조건부) 요일 및 시간을 포함하여 반복 패턴을 설정하려면 **[!UICONTROL 빈도 설정]**&#x200B;을 클릭합니다.

   ![주/요일 분할](assets/week_and_day_parting.png)

   예를 들어, **[!UICONTROL 빈도]** 옵션을 사용하여 콜센터가 근무하는 날 및 시간 동안에만 &quot;채팅 지금&quot; 옵션을 방문자에게 표시할 수 있습니다.

   요일을 하나 이상 선택한 다음, 시작 및 종료 시간을 설정하십시오. 추가 패턴을 지정하려면 **[!UICONTROL 빈도 추가]**&#x200B;를 클릭하십시오.

   >[!NOTE]
   >
   >**[!UICONTROL 주/요일 분할]**&#x200B;에 대한 시간대는 GMT +/- NN:NN(으)로 표시됩니다. 여기서 NN:NN은(는) GMT로부터의 오프셋으로서, 방문자의 시간대가 아닌 계정 수준 시간대를 반영합니다. 예를 들어, 태평양 일광 절약 시간제에 대한 캘리포니아 시간대는 GMT -07:00로 표시됩니다.

1. (선택 사항) 대상에 대한 추가 규칙을 설정합니다.

   각 규칙에 대해 5단계를 반복할 수 있습니다.

1. **[!UICONTROL 완료를 클릭합니다]**.

## 예 {#example}

[결합한 임시 대상 기능](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)을 사용하면 블랙 프라이데이 이전 3일 동안에 특정 콘텐츠에 돈을 덜 쓰는 대상을 타깃팅하고 블랙 프라이데이 이후에 다른 콘텐츠에 돈을 덜 쓰는 대상을 타깃팅할 수 있습니다.

## 교육 비디오 {#training-video}

+++ 대상자 만들기

이 비디오에는 대상 카테고리 사용에 대한 정보가 포함되어 있습니다.

* 대상자 만들기
* 대상 카테고리 정의

>[!VIDEO](https://video.tv.adobe.com/v/3507775?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
