---
keywords: 대상자;성향;프로필 속성;비교하기;비교;대상자 만들기;대상자 작성
description: 두 프로필 속성을 비교할 대상을 정의하는 방법을 알아봅니다.
title: 대상에서 사용할 두 프로필 속성을 비교할 수 있습니까?
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 25%
---
# 프로필 속성 비교 대상자 만들기 {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**이 페이지에서:** 두 프로필 특성의 값을 동적으로 비교하는 대상을 정의하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]에서 대상을 정의하여 [대상 라이브러리](/help/main/c-target/c-audiences/audiences.md)에 대해 또는 [활동 전용 대상](/help/main/c-target/creating-activity-only-audience.md) 중 하나로 두 프로필 특성을 비교합니다. 보다 큼, 보다 작음 또는 같음 등의 연산자는 두 개의 다른 프로필 속성 값을 동적으로 비교합니다.

>[!NOTE]
>
>이 기능은 [**[!UICONTROL 방문자 프로필]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile) 범주에서만 사용할 수 있습니다.

## 프로필 속성 비교를 사용해야 하는 경우 {#when-to-use}

대상자의 규칙 중 하나가 **[!UICONTROL 방문자 프로필]** 범주를 사용하는 경우, 규칙은 방문자 프로필 특성의 특정 값을 기반으로 하거나 해당 특성의 값을 다른 방문자 프로필 특성과 비교할 수 있습니다.

예를 들어 가구 회사의 [!DNL Target]에 두 개의 고객 성향 점수를 업로드했습니다.

* 향후 90일 이내에 부엌 가구를 구입할 가능성
* 향후 90일 이내에 거실 가구를 구입할 가능성

대상자는 거실 가구를 사는 성향보다 식당 가구를 사는 성향이 더 크다고 정의할 수 있다. 그런 다음 [!DNL Target]은(는) 특정 방문자의 식당 및 거실 성향 점수를 동적으로 비교하여 해당 방문자가 이 대상자에 적합한지 여부를 결정합니다.

자세한 내용은 [데이터를 Target으로 가져오는 방법](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=ko){target=_blank}을 참조하세요.

## 프로필 속성 비교 대상자 만들기 {#create}

방문자가 자신의 값이 서로 관련되는 방식에 따라 자격을 부여하도록 방문자 프로필의 두 속성을 동적으로 비교하는 대상을 만듭니다.

1. **[!UICONTROL 대상]** > **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.
1. 대상자의 이름을 지정하고 선택적 설명을 추가합니다.
1. **[!UICONTROL 방문자 프로필]**&#x200B;을 대상 빌더 창으로 끌어서 놓습니다.
1. **[!UICONTROL 방문자 프로필]** 드롭다운 목록에서 특성을 선택합니다.

   ![성향 점수 1](assets/propensity_score_1.png)

1. 평가기를 선택합니다.

   ![성향 점수 2](assets/propensity_score_2.png)

1. **[!UICONTROL 비교 유형 선택]** 드롭다운 목록에서 **[!UICONTROL 속성]**&#x200B;을 선택합니다.

   &quot;정적 값&quot; 비교 유형은 방문자 프로필 속성을 특정 값과 비교합니다.

   ![성향 점수 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >새 방문자 또는 재방문자와 같은 기본 방문자 프로필 카테고리는 정적 값 옵션만 지원합니다. 동적 비교 옵션은 기본 카테고리에 사용할 수 없습니다. 동적 비교 옵션을 사용할 수 없는 다른 예로는 &quot;세션의 첫 페이지&quot;, &quot;다른 테스트에 없음&quot;, &quot;세션의 첫 페이지 아님&quot;, &quot;카테고리 친화성&quot;이 있습니다.

1. 초기 속성과 비교할 추가 속성을 선택합니다.

   ![propensity_score_4 이미지](assets/propensity_score_4.png)

1. **[!UICONTROL 완료를 클릭합니다]**.

## 교육 비디오 {#training-video}

+++ 프로필 속성 비교

이 기능을 사용할 수 있는 시나리오 및 자세한 내용은 다음 비디오를 시청하십시오.

>[!VIDEO](https://video.tv.adobe.com/v/30947?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}
