---
keywords: 친화성;카테고리 친화성
description: '[!DNL Adobe Target]에서 사용자가 방문하는 카테고리를 자동으로 캡처한 다음 카테고리에 대한 사용자의 친화성을 계산하여 카테고리를 타깃팅하고 세그먼트화할 수 있는 카테고리 친화성에 대해 알아봅니다.'
title: 카테고리 친화성이란?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 9478a7fb-e4b5-46d9-be73-b72cb99c3e5e
TQID: https://experienceleague.adobe.com/B5H-MhD005gmDbRErDOmfifwk-WIsOubWUYpQagRKgU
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
source-wordcount: '961'
ht-degree: 16%
---
# 범주 친화성 {#category-affinity}

>[!BEGINSHADEBOX]

**이 페이지에서:** 카테고리 관심도가 방문자가 보는 카테고리를 캡처하는 방법, 관심도 점수를 계산하는 방법 및 이를 기반으로 방문자를 타깃팅하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]의 카테고리 친화성 기능을 사용하여 사용자가 방문하는 사이트의 카테고리를 자동으로 캡처한 다음 각 카테고리에 대한 사용자의 친화성을 계산하여 카테고리를 타깃팅하고 세그먼트화할 수 있습니다. 카테고리 관심도는 해당 정보에 대해 행동할 가능성이 가장 높은 방문자를 대상으로 콘텐츠를 지정합니다.

## 카테고리 친화성을 사용해야 하는 경우 {#when-to-use}

가장 자주 보는 카테고리와 같은 한 세션의 방문자 활동은 후속 방문에서 타깃팅에 사용할 수 있습니다. 세션 중에 방문자가 보는 각 카테고리 페이지가 캡처되고, 방문자의 &quot;즐겨찾기&quot; 카테고리는 최신성 및 빈도 모델을 기반으로 계산됩니다. 그런 다음 방문자가 홈 페이지로 돌아올 때마다 해당 사용자의 즐겨찾기 카테고리와 관련된 콘텐츠를 표시하도록 주인공 이미지 영역을 타깃팅할 수 있습니다.

예를 들어, 악기 온라인 판매업체는 과거에 이미 기타에 관심을 표명한 방문자에게 베이스 기타에 대한 판매 프로모션을 타겟팅하고 싶어 합니다. 카테고리 친화성을 사용하여 이 카테고리 친화성을 가진 방문자에게만 표시되는 오퍼를 만들 수 있습니다.

## [!DNL Target]에 카테고리 선호도 정보 전달 {#pass-category-information}

사용자가 사이트를 방문할 때마다 방문자와 관련된 프로필 매개 변수가 [!DNL Target] 데이터베이스에 기록됩니다. 이 데이터는 사용자의 쿠키에 연결되어 있습니다. 한 가지 유용한 매개 변수는 `user.categoryId`(제품 페이지에서 할당된 mbox 매개 변수)입니다. 방문자가 계속 탐색하거나 다른 세션을 위해 재방문할 때 특정 사용자가 보는 제품 카테고리를 기록할 수 있습니다. 범주 정보는 다음 방법 중 하나로 전달하여 기록할 수도 있습니다.

* 중첩된 mbox를 포함하는 모든 mbox에서 mbox 매개 변수 `user.categoryId`(으)로.
* URL 매개 변수 `user.categoryId`.
* [!DNL Target] 페이지 매개 변수에 글로벌 mbox가 있습니다.

자세한 내용은 계정 담당자에게 문의하십시오.

여러 카테고리의 항목을 포함하려면 쉼표로 카테고리를 구분합니다. 예:

* `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`

제품 카테고리에 대한 방문 빈도 및 최근성에 따라 사용자의 카테고리 친화성(있는 경우)이 기록됩니다. 카테고리 친화성을 사용하여 활동을 위한 모집단을 타깃팅할 수 있습니다.

프로필 스크립트에서 `user.categoryAffinities[]`을(를) 사용하여 방문자가 채운 다수의 관심 사항을 반환합니다. 자세한 내용은 프로필 특성의 개체 및 메서드에서 [user.categoryAffinities](/help/main/c-target/c-visitor-profile/profile-parameters.md#objects)를 참조하십시오.

>[!IMPORTANT]
>
>카테고리 관심도 알고리즘에 사용되는 `user.categoryId` 특성은 [!DNL Adobe Target Recommendations]의 제품 및 콘텐츠 권장 사항에 사용되는 `entity.categoryId` 특성과 다릅니다. `user.categoryId`은(는) 사용자의 즐겨찾는 범주를 추적하는 데 필요합니다. `entity.categoryId`은(는) 현재 페이지 또는 현재 항목의 범주를 기반으로 권장 사항을 만드는 데 필요합니다. 두 기능을 모두 사용하려면 두 값을 [!DNL Target]에 전달하십시오.

## 카테고리 친화성 알고리즘 {#algorithm}

카테고리 친화성 알고리즘은 다음과 같이 작동합니다.

* 첫 번째로 본 카테고리에 대해 10포인트
* 첫 번째 클릭 후 클릭한 각 카테고리에 대해 5포인트
* 새 카테고리를 클릭하면 이전에 클릭한 모든 카테고리에서 1을 빼게 됩니다.
* 카테고리를 이미 클릭한 경우(표시됨)에는 다시 클릭해도 다른 모든 카테고리에서 1을 빼지 않습니다
* 여섯 번째 새 카테고리를 클릭하면, 처음 5개 카테고리 중 점수가 가장 낮은 카테고리가 계산에서 삭제됩니다.
* 세션이 끝나면 모든 값이 2로 나눠집니다

>[!NOTE]
>
>단일 mbox 호출 내에서 여러 범주가 전달되면 `categoryAffinities`에 있는 범주의 순서가 보장되지 않습니다. 임의의 범주를 먼저 기록하고 10점을 받게 된다.

### 예: 카테고리 친화성 알고리즘 {#algorithm-example}

첫 번째 세션에서 사용자가 `mens-clothing` 범주를 본 후 `accessories`, `jewelry`, `accessories`을(를) 다시 봅니다. 세션이 끝나고 사용자가 나중에 사이트로 돌아오면 점수가 절반으로 줄어듭니다.

| 카테고리 | 세션 종료 시 점수 | 계산 | 반감된 후의 점수 |
| --- | --- | --- | --- |
| `accessories` | 9 | +5 - 1 + 5 | 4.5 (9/2) |
| `mens-clothing` | 8 | +10 - 1 - 1 | 4 (8/2) |
| `jewelry` | 5 | +5 | 2.5 (5/2) |

그런 다음 사용자는 다음 세션에서 `jewelry`, `accessories`, `beauty`, `shoes` 및 `womens-clothing` 순서로 봅니다. 세션이 끝나고 사용자가 나중에 사이트로 돌아오면 점수가 다시 절반으로 줄어듭니다.

| 카테고리 | 세션 종료 시 점수 | 계산 | 반감된 후의 점수 |
| --- | --- | --- | --- |
| `accessories` | 6.5 | 4.5 + 5 - 1 - 1 - 1 | 3.3 (6.5/2) |
| `womens-clothing` | 5 | +5 | 2.5 (5/2) |
| `jewelry` | 4.5 | 2.5 + 5 - 1 - 1 - 1 | 2.3 (4.5/2) |
| `shoes` | 4 | +5 - 1 | 2 (4/2) |
| `beauty` | 3 | +5 - 1 - 1 | 1.5 (3/2) |

`mens-clothing` 범주는 `womens-clothing`을(를) 마지막으로 클릭한 후 점수가 1인 최저 점수의 범주로 삭제됩니다(4 - 1 - 1 - 1).

## 타깃팅에 카테고리 친화성 사용 {#targeting}

활동에서 타깃팅에 카테고리 친화성 대상을 사용합니다.

### 카테고리 친화성을 사용할 대상 만들기 {#create-audience}

방문자가 가장 자주 보는 카테고리를 기반으로 방문자를 타깃팅할 대상을 만듭니다.

1. 다음 옵션 중 하나를 선택합니다.

   * **새 대상 만들기:** **[!UICONTROL 대상]** 목록에서 **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.
   * **기존 대상 복사:** **[!UICONTROL 대상]** 목록에서 원하는 대상 위로 마우스를 가져간 다음 **[!UICONTROL 복사]** 아이콘을 클릭합니다. 그런 다음 복사본을 편집하여 유사한 대상을 만들 수 있습니다.

1. 수사적 대상 이름을 입력합니다.

1. **[!UICONTROL + 규칙 추가]** > **[!UICONTROL 방문자 프로필]**&#x200B;을 클릭합니다.

1. **[!UICONTROL 방문자 프로필]** 드롭다운 목록에서 **[!UICONTROL 카테고리 관심도]**&#x200B;를 선택합니다.

   ![방문자 프로필 > 카테고리 친화성](assets/affinity.png)

1. 원하는 범주: 즐겨찾기 범주, 첫 번째 범주, 두 번째 범주, 세 번째 범주, 네 번째 범주 또는 다섯 번째 범주를 선택합니다. &quot;즐겨찾는 카테고리&quot; 및 &quot;첫 번째 카테고리&quot; 옵션은 동일합니다.

   ![카테고리 친화성 > 카테고리](assets/affinity-category.png)

1. 평가자를 선택합니다. Contains (대/소문자 구분 안 함), Does Not Contain (대/소문자 구분 안 함) 또는 Equals (같음).

1. 각 새 값을 별도의 줄에 지정합니다(예: &quot;shoes&quot;).

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

### 활동에서 카테고리 친화성 대상 사용 {#use-in-activity}

카테고리 친화성 대상은 모든 활동에서 사용할 수 있습니다. 안내가 있는 3단계 워크플로우 동안 **[!UICONTROL Target]** 단계에서 원하는 대상을 선택합니다.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-category-affinity.md}}
