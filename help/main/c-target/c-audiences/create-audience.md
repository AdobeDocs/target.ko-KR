---
keywords: 대상자;대상자 규칙;대상자 만들기;대상자 생성
description: 사용자 지정된 대상을 만들고 활동에서 사용할 수 있도록 [!DNL Adobe Target] [!UICONTROL 대상] 라이브러리에 저장하는 방법에 대해 알아봅니다.
title: 대상을 만들려면 어떻게 합니까?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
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
source-wordcount: '544'
ht-degree: 18%
---
# [!DNL Target]에서 대상 작성 {#create-audience}

>[!BEGINSHADEBOX]

**이 페이지에서:** 대상 규칙의 작동 방식과 대상을 만들거나 기존 대상을 복사한 후 **[!UICONTROL 대상]** 라이브러리에 저장하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target] **[!UICONTROL 대상]** 라이브러리에 저장된 사용자 지정 대상은 모든 활동에서 재사용할 수 있습니다. 기존 대상을 복사하고 편집하여 유사한 대상을 만들 수도 있으며, 여러 대상을 [결합](/help/main/c-target/combining-multiple-audiences.md)할 수도 있습니다.

## 대상 규칙 작동 방식 {#audience-rules}

대상자는 [!DNL Target] 활동에서 포함되거나 제외되는 사용자를 결정하는 규칙으로 정의됩니다. 대상 정의에는 여러 규칙이 포함될 수 있으며 각 규칙에는 여러 매개 변수가 포함될 수 있습니다. 복잡한 대상 정의는 부울 연산자 AND 및 OR를 사용하여 규칙과 매개 변수를 결합합니다. 이를 통해 활동 참여자로 카운트되는 사이트 방문자에 대한 세부 제어 권한을 얻을 수 있습니다.

| 연산자 | 잠재적 대상 구성원은 다음과 같은 경우 참여자로 포함됩니다 | 예 |
| --- | --- | --- |
| AND | 방문자가 *모두* 정의된 조건을 충족합니다. | OS 규칙 및 브라우저 규칙을 사용하면 정의된 OS *및*&#x200B;을(를) 모두 사용하는 방문자만 활동에 포함됩니다. |
| 또는 | 방문자가 *모든* 단일 정의 조건을 충족합니다. | OR로 연결된 여러 모바일 규칙을 사용하면 정의된 기준의 *any*&#x200B;을(를) 충족하는 방문자가 활동에 포함됩니다. |

두 부울 연산자를 혼합하여 복잡한 규칙을 만들 수 있지만 동일한 규칙 수준의 연산자는 일치해야 합니다. 사용자 인터페이스는 올바른 연산자를 자동으로 적용합니다.

예를 들어, 다음 규칙은 [!DNL Windows] 컴퓨터에서 [!DNL Chrome] *또는* [!DNL Firefox]을(를) 사용하는 방문자를 타깃팅합니다.

![대상자 만들기](assets/audience_create.png)

>[!NOTE]
>
>모든 잠재적 대상자 구성원을 제외하는 규칙을 작성하지 않도록 주의하십시오. 예를 들어 [!DNL Chrome] *및* [!DNL Firefox]을(를) 동시에 사용하여 다른 사용자가 페이지를 방문할 수는 없습니다.

## 대상자 만들기 {#create}

경험을 보게 되는 사용자를 한 번 정의하고 **[!UICONTROL 대상]** 라이브러리의 다른 활동에서 해당 정의를 다시 사용할 대상을 만듭니다.

1. 상단 메뉴 모음에서 **[!UICONTROL 대상]**&#x200B;을 클릭합니다.

   ![audiences_list 이미지](assets/audiences_list.png)

1. **[!UICONTROL 대상]** 목록에서 다음 옵션 중 하나를 선택하십시오.

   * **새 대상 만들기:** **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.
   * **기존 대상 복사:** 복사할 대상에 대해 **[!UICONTROL 추가 작업]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmallListVert.svg))을 클릭한 다음 **[!UICONTROL 복제]**&#x200B;를 클릭합니다. 그런 다음 복사본을 편집하여 유사한 대상을 만들 수 있습니다.

1. 고유한 설명 대상 이름과 설명(선택 사항)을 입력합니다. 대상 이름은 다음 규칙을 따라야 합니다.

   | 규칙 | 문자 |
   | --- | --- |
   | 이름은 다음으로 시작할 수 없음 | `=  +  -  !  @` |
   | 이름에는 다음 문자 시퀀스를 사용할 수 없습니다. | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. 왼쪽의 **[!UICONTROL 특성]** 목록에서 원하는 특성을 대상 빌더 창으로 끌어다 놓습니다.

   ![특성 드래그 앤 드롭](assets/drag-attribute.png)

   각 규칙 유형에는 고유한 매개 변수가 있습니다. 자세한 내용은 [대상의 범주](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories)를 참조하십시오.

1. 규칙 매개 변수를 정의합니다.

   예를 들어 다음 대상은 [!DNL Macintosh] 운영 체제를 사용하는 유타 지역 방문자를 타깃팅합니다.

   ![유타/Macintosh 대상](assets/adience-builder.png)

1. (선택 사항) 원하는 속성을 계속 추가하고 정의합니다.

   다른 컨테이너를 만들려면 **[!UICONTROL 컨테이너 추가]**&#x200B;를 클릭하거나 다른 특성을 대상 빌더 창으로 끌어옵니다. 그런 다음 드롭다운 목록에서 연산자(AND 또는 OR)를 조정합니다.

1. **[!UICONTROL 완료를 클릭합니다]**.

   새로 만든 대상이 몇 초 동안 처리가 지연된 후에 목록에 표시됩니다. 대상자가 즉시 표시되지 않으면 대상자를 검색하거나 목록을 새로 고치십시오.

## 교육 비디오 {#training-video}

+++ 대상자 만들기

이 비디오에는 대상자 만들기에 대한 정보가 포함되어 있습니다.

* 대상자 만들기
* 대상 카테고리 정의

>[!VIDEO](https://video.tv.adobe.com/v/3507775?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}
