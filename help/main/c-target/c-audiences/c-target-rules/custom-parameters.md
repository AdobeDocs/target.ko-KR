---
keywords: 사용자 지정 매개 변수;타겟 사용자 지정 매개 변수;targetpageparams;타깃팅 mbox 매개 변수
description: 대상자에서 사용할 수 있도록 사용자 지정 매개 변수를 [!DNL Adobe Target]에 전달하는 방법을 알아봅니다.
title: 사용자 지정 매개 변수를 기반으로 하여 방문자를 타깃팅할 수 있습니까?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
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
source-wordcount: '572'
ht-degree: 11%
---
# 사용자 지정 매개 변수 {#custom-parameters}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]에 전달된 사용자 지정 매개 변수를 기반으로 대상자를 만드는 방법과 대상자를 타깃팅할 때 고려할 사항에 대해 알아봅니다.

>[!ENDSHADEBOX]

사용자 지정 매개 변수는 [!DNL Adobe Target]의 mbox 매개 변수입니다. mbox로 전달되거나 `targetPageParams` 함수와 함께 전달된 모든 mbox 매개 변수가 대상에 사용할 수 있도록 **[!UICONTROL Custom]** 범주에 나타납니다. 자세한 내용은 [글로벌 mbox에 매개 변수 전달](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=ko){target=_blank}을 참조하세요.

mbox 매개 변수를 기반으로 하여 사용자 지정 대상을 만들 때 `mboxParameter`이(가) 더 이상 `mboxName`을(를) 묻는 메시지를 표시하지 않습니다. 이제 mbox 이름은 선택 사항입니다. 이 변경 사항으로 여러 mbox의 매개 변수를 사용하거나 아직 에지에 기록되지 않은 매개 변수를 참조할 수 있습니다.

## 사용자 지정 매개 변수를 기반으로 대상 만들기 {#create}

어떤 mbox가 전달하는지에 관계없이 mbox 매개 변수의 값에 따라 방문자를 타깃팅할 대상을 만듭니다.

1. [!DNL Target] 인터페이스에서 **[!UICONTROL 대상]** > **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.

1. 대상자의 이름을 지정하고 선택적 설명을 추가합니다.

1. **[!UICONTROL Custom]**&#x200B;을(를) 대상 빌더 창으로 끌어다 놓은 후 다음 방법 중 하나로 원하는 매개 변수를 선택하십시오.

   * 목록에서 매개 변수 이름을 선택하고, 매개 변수 이름의 첫 번째 문자를 입력하거나 전체 매개 변수 이름을 입력합니다.
   * mbox 이름은 알 수 있지만 매개 변수 이름은 알 수 없는 경우 **[!UICONTROL 필터링 기준]** 드롭다운 목록을 사용하여 원하는 매개 변수를 전달하는 알려진 mbox를 필터링합니다.

   두 선택 방법 중 하나를 사용하면 mbox와 매개 변수 간에 링크가 없습니다. 대상자는 해당 매개 변수를 전달하는 모든 mbox에서 매개 변수를 기반으로 작동합니다. 기존 대상자를 편집하면 필터링 기준이 작성 중에 제공된 mbox 이름과 함께 표시됩니다.

   >[!NOTE]
   >
   >**[!UICONTROL 필터링 기준]** 드롭다운 목록에서 선택한 mbox는 활동 생성 시 저장되지 않습니다. 이 옵션은 선택한 mbox를 기반으로 매개 변수만 필터링합니다.

1. 평가자를 선택합니다:

   * 값 비교: 포함(대/소문자 구분 안 함), 포함하지 않음(대/소문자 구분 안 함), 같음, 같지 않음, 보다 큼, 크거나 같음, 보다 작음, 작거나 같음, 다음으로 시작, 다음으로 끝남.
   * 매개 변수 또는 해당 값이 있는지 확인하기 위해: 매개 변수가 있는지, 매개 변수가 없는지, 매개 변수 값이 있는지, 매개 변수 값이 있는지, 매개 변수 값이 없는지, 매개 변수 또는 값이 없는지 확인합니다.

   ![사용자 지정 매개 변수 대상자](assets/custom.png)

1. 새 라인에 각 값을 입력합니다.

1. (선택 사항) 대상에 대한 추가 규칙을 설정합니다.

1. **[!UICONTROL 완료를 클릭합니다]**.

## 대상 정의 카드 {#definition-card}

대상자의 [정의 세부 정보 팝업 카드](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780)에 **[!UICONTROL 규칙]** 섹션에 매개 변수 이름이 표시됩니다. 필터링에 사용된 mbox에 대한 참조가 없습니다.

>[!NOTE]
>
>[!DNL Target] 18.5.1 릴리스(2018년 5월 22일) 이전에 만들어진 사용자 지정 대상의 경우 mbox 이름이 대상의 정의 팝업 카드에 표시되지 않습니다. 사용자 지정 대상을 다시 저장하여 카드에 mbox 이름을 표시합니다.

## 고려 사항 {#considerations}

* 대상자 및 활동은 특정 mbox에 대해 평가됩니다. 예를 들어 글로벌 mbox가 특정 매개 변수를 전달하지만 지역 mbox가 전달하지 않으면 해당 매개 변수를 타깃팅하는 활동 또는 대상은 지역 mbox에서 사용할 수 없습니다.
* 타깃팅은 mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId 및 mboxVersion과 같은 내부 mbox 매개 변수에서 평가되지 않습니다.

## 교육 비디오 {#training-video}

+++ 대상자 만들기

이 비디오에는 대상 카테고리 사용에 대한 정보가 포함되어 있습니다.

* 대상자 만들기
* 대상 카테고리 정의

>[!VIDEO](https://video.tv.adobe.com/v/3507775?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
