---
keywords: 방문자 프로필;대상 방문자 프로필
description: 새 방문자 또는 재방문자, 카테고리 관심도 등과 같은 특정 프로필 매개 변수를 충족하는 방문자를 타깃팅하기 위해 [!DNL Adobe Target]에서 대상을 만드는 방법을 알아봅니다.
title: 방문자 프로필
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '285'
ht-degree: 16%
---
# 방문자 프로필 {#visitor-profile}

>[!BEGINSHADEBOX]

**이 페이지에서:** 특정 프로필 매개 변수를 충족하는 방문자를 타깃팅하는 대상을 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]에 있는 대상 빌더의 [!UICONTROL 방문자 프로필] 카테고리는 새 방문자 또는 재방문자, 카테고리 관심도 등과 같은 특정 프로필 매개 변수를 충족하는 방문자를 타깃팅합니다. 방문자 프로필 매개 변수는 mbox(프로필)를 통해 전달됩니다.

1. [!DNL Target] 인터페이스에서 **[!UICONTROL 대상]** > **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.

1. 대상자의 이름을 지정하고 선택적 설명을 추가합니다.

1. **[!UICONTROL 방문자 프로필]**&#x200B;을 대상 빌더 창으로 끌어서 놓습니다.

   대상 빌더의 ![방문자 프로필 범주](assets/target_visitor_profile.png)

1. **[!UICONTROL 선택]**&#x200B;을 클릭하고 다음 옵션 중 하나를 선택합니다. 신규 또는 재방문자를 타겟팅하거나 모든 사용자를 포함할 수 있습니다.

   * **[!UICONTROL 새 방문자]**
   * **[!UICONTROL 재방문자]**
   * **[!UICONTROL 다른 테스트에서]**
   * **[!UICONTROL 다른 테스트에 없음]**
   * **[!UICONTROL 세션의 첫 페이지]**
   * **[!UICONTROL 세션의 첫 번째 페이지가 아님]**
   * **[!UICONTROL 카테고리 선호도]**

   방문자 프로필은 새로운 `mboxPC`가 있는 각 mbox 호출의 로컬 엣지 메모리에 생성됩니다. 30분 동안 활동이 없으면 프로필이 [!DNL Target] 데이터베이스에 저장되고 다른 엣지에서 액세스할 수 있습니다.

   사이트 방문자가 세션 중간에 로그인하고 `3rdpartyId`을(를) 얻으면 `3rdPartyId`에 연결된 이전에 로드된 모든 프로필 특성을 즉시 사용할 수 있습니다.

   사용자 지정 프로필 매개 변수와 `user.` 매개 변수도 타깃팅할 수 있습니다. 활동을 타깃팅하는 데 사용할 매개 변수를 선택하십시오. 원하는 매개 변수가 표시되지 않으면 mbox에서 매개 변수를 실행하지 않은 것입니다.

   대상 빌더의 ![방문자 프로필 범주](assets/target_visitor_profile_2.png)

1. (선택 사항) 대상에 대한 추가 규칙을 설정합니다.
1. **[!UICONTROL 완료를 클릭합니다]**.

## 교육 비디오 {#training-video}

+++ 대상자 만들기

이 비디오에는 대상 카테고리 사용에 대한 정보가 포함되어 있습니다.

* 대상자 만들기
* 대상 카테고리 정의

>[!VIDEO](https://video.tv.adobe.com/v/3507775?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}
