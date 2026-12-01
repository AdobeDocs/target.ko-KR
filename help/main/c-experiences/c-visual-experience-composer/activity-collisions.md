---
keywords: 타깃팅;충돌;충돌
description: Adobe Target에서 활동을 올바르게 구성하여 동일한 페이지에서 컨텐츠 전달 충돌을 방지할 수 있습니다.
title: 활동 충돌을 피하려면 어떻게 해야 합니까?
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 1af90dd1-69c9-41ec-8785-095dcc557b32
TQID: 'https://experienceleague.adobe.com/R6cwp4KnoYPO9Wxr47HswtBX6jKPJ0i-UGdtA1ZHawU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '354'
ht-degree: 18%
---
# 활동 충돌 {#activity-collisions}

>[!BEGINSHADEBOX]

**이 페이지에서:** **[!UICONTROL 충돌]** 탭을 사용하여 같은 페이지에 콘텐츠를 전달할 수 있는 활동을 찾는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

여러 활동이 동일한 페이지로 콘텐츠를 전송하도록 설정되면 활동 충돌이 발생합니다. 활동 충돌이 발생하면 예상 콘텐츠가 페이지에 표시되지 않을 수 있습니다.

[!DNL Adobe Target]의 **[!UICONTROL 활동 개요]** 페이지에 있는 **[!UICONTROL 충돌]** 탭에는 사이트에 있는 활동 충돌이 나열되며 활동에 잠재적인 충돌이 포함되어 있는지 여부가 표시됩니다. **[!UICONTROL 충돌]** 목록은 다음 작업을 수행하는 데 도움이 됩니다.

* 새 활동이 설정되기 전에 페이지에서 이미 테스트가 실행 중인지 여부를 식별합니다
* 예상 컨텐츠가 표시되지 않는 경우 활동 문제 해결

## 충돌 탭에 액세스 {#access-collisions}

**[!UICONTROL 활동]**&#x200B;을 클릭하고 목록에서 원하는 활동을 클릭한 다음 **[!UICONTROL 충돌]** 메뉴에 액세스합니다.

![구성 아이콘](assets/collisions_1.png)

각 활동의 대상 타깃팅에 상관없이 동일한 URL의 모든 활동이 나열됩니다. 탭에는 충돌할 수 있는 활동이 나열됩니다. 충돌로 인해 예상되는 경험이 변경되는 경우 활동을 편집하십시오.

## 충돌 목록 읽기 {#collisions-list}

**[!UICONTROL 충돌]** 목록에는 mbox를 사용하고 동일한 URL을 사용하는 모든 [!DNL Target] 시나리오가 표시됩니다. 각 잠재적 충돌에 대해, 목록에는 활동 URL, 충돌이 발생할 수 있는 mbox 이름 및 이러한 두 기준과 일치하는 활동이 표시됩니다. mbox가 여러 개 있으면 각각 나열됩니다.

이 목록에는 다른 정보와 함께 각 잠재적 충돌의 상태와 우선 순위도 표시됩니다. 상태 및 우선 순위는 충돌 발생 가능성을 판별하는 데 도움이 됩니다. 충돌할 수 있는 두 가지 활동:

* 한 활동이 현재 활성화되어 있지 않으면 충돌이 발생할 수 없습니다. 비활성 활동이 활성화되는 경우에만 충돌이 가능합니다.
* 잠재적 충돌이 우선순위가 동일한 두 라이브 활동과 대상이 동일한 두 활동 간의 충돌인 경우 충돌이 발생합니다. 우선 순위 또는 상태를 변경하여 충돌을 방지할 수 있습니다.
* 대상이 다른 경우 특정 방문자가 여러 대상에 속할 수 있으므로 충돌이 발생할 수 있습니다.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-activity-collisions.md}}
