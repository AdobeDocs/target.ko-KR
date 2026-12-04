---
keywords: 템플릿 테스트;템플릿;유사한 페이지의 동일한 경험;템플릿 테스트
description: Adobe [!DNL Target] VEC(시각적 경험 작성기)를 사용하여 구조가 유사하거나 동일한 템플릿 요소를 포함하는 여러 페이지에 동일한 경험을 포함하는 방법에 대해 알아봅니다.
title: 유사한 페이지에 동일한 경험을 포함할 수 있습니까?
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: 4ea95794-496c-4eff-96ec-8a9d1f732c4a
TQID: 'https://experienceleague.adobe.com/zk7U6g7gk7XkpWsEFQbwuCm7xbpIb1lCaZefxjn-39g'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '569'
ht-degree: 17%
---
# 유사한 페이지에 동일한 경험 포함 {#similar-pages}

>[!BEGINSHADEBOX]

**이 페이지에서:** **[!UICONTROL 시각적 경험 작성기]**(VEC)에서 페이지 전달 규칙을 사용하여 구조가 유사한 페이지에 동일한 경험을 포함하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]의 페이지 템플릿은 페이지에 구조를 제공합니다. 페이지에 유사한 요소가 포함되어 있는 경우, 구조가 유사한 페이지 요소의 변형을 여러 페이지에서 또는 전체 도메인에서 테스트할 수 있습니다.

이 기능이 제대로 작동하려면 구조가 유사하거나 모든 페이지에서 동일하게 구성된 템플릿 요소를 포함하는 페이지에서 이 기능을 사용해야 합니다.

>[!IMPORTANT]
>
>이 기능을 사용하여 서로 다른 페이지에서 요소를 변경하면 예기치 않은 결과가 발생할 수 있습니다.

이 기능은 예를 들어 다음 중 하나를 수행하는 데 사용할 수 있습니다.

* 요소를 재정렬하거나 제거하여 글로벌 탐색 막대 테스트
* 특정 페이지 템플릿을 사용하는 모든 제품 페이지에서 항목 제거
* 모든 제품 페이지에 배너 추가
* 문서 템플릿의 레이아웃 변경

## 경험을 위한 페이지 지정 {#specify-pages}

경험이 표시되는 페이지는 페이지 전달 규칙으로 지정됩니다. 규칙은 특정 페이지를 포함하거나 사이트 또는 도메인에 변경 사항을 적용할 수 있습니다.

1. [활동](/help/main/c-activities/activities.md)에 설명된 대로 활동을 만들거나 편집합니다.

1. **[!UICONTROL 시각적 경험 작성기]**(VEC)에서 **[!UICONTROL 구성]** 아이콘(![구성 아이콘](/help/main/assets/icons/Setting.svg))을 클릭한 다음 **[!UICONTROL 페이지 전달]**&#x200B;을 선택합니다.

   ![활동](assets/vec_edit_1.png)

1. **[!UICONTROL 규칙 추가]**&#x200B;를 클릭한 다음 경험을 추가할 페이지에 대한 조건을 지정하십시오.

1. 페이지 범위를 지정하십시오. **[!UICONTROL URL]**, **[!UICONTROL 도메인]**, **[!UICONTROL 경로]**, **[!UICONTROL 해시(#) 조각]**(# 기호 뒤에 오는 URL 부분), **[!UICONTROL 쿼리]** 또는 **[!UICONTROL 사용자 지정]**.

   [!DNL Target]이(가) URL을 평가하는 방법에 대한 자세한 내용은 [타겟 및 대상 FAQ](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md)를 참조하십시오.

   ![활동](assets/vec_edit_2.png)

1. 연산자를 선택합니다. 연산자는 연산자 뒤에 나오는 항목이 페이지 범위와 어떻게 관련되는지를 지정합니다.

1. 페이지 이름에 포함된 도메인 또는 문자열과 같이 경험이 추가되는 위치를 정의하는 문자열을 입력합니다.

   예를 들어 **[!UICONTROL 도메인]** 및 **[!UICONTROL Is(대/소문자 구분)]**&#x200B;을(를) 선택한 경우 경험이 모든 페이지에 추가되는 도메인을 입력하십시오.

   여러 항목을 포함할 수 있습니다. 여러 항목은 OR 논리를 사용합니다. 즉, 목록의 항목 하나만 있으면 조건이 true가 됩니다.

1. (선택 사항) **[!UICONTROL 규칙 추가]**&#x200B;를 클릭하고 3~6단계를 반복하여 추가 기준을 입력합니다.

   여러 기준이 AND 논리를 사용하여 결합됩니다. [!DNL Target]이(가) 지정한 조건과 일치하는 모든 페이지에 환경을 추가합니다.

>[!IMPORTANT]
>
>[!DNL Target]은(는) 페이지가 예상대로 표시되는지 확인할 수 없으므로 이 기능을 사용하여 영향을 받는 페이지를 공개하기 전에 테스트하는 것이 중요합니다.

## 사용 사례 {#use-cases}

다음 사용 사례에서 보듯이 템플릿 규칙을 사이트에서 다양한 방식으로 사용할 수 있습니다.

### 전체 도메인에서 동일한 활동 렌더링 {#entire-domain}

템플릿 규칙은 전체 도메인에서 동일한 활동을 렌더링할 수 있습니다. 예:

* 글로벌 머리글 또는 바닥글을 포함하려면
* 글로벌 배너를 포함하려면(예: COVID-19 공지)
* 글로벌 무료 배송 프로모션을 포함하려면

1. [활동](/help/main/c-activities/activities.md)에 설명된 대로 활동을 만들거나 편집합니다.

1. 경험이 표시되는 도메인을 지정하려면 **[!UICONTROL 시각적 경험 작성기]**&#x200B;에서 **[!UICONTROL 구성]** 아이콘(![구성 아이콘](/help/main/assets/icons/Setting.svg))을 클릭한 다음 **[!UICONTROL 페이지 전달]**&#x200B;을 선택합니다.

1. **[!UICONTROL 규칙 추가]** > **[!UICONTROL 도메인]**&#x200B;을 클릭합니다.

1. **[!UICONTROL 평가기 선택]** 드롭다운에서 **[!UICONTROL 포함]**&#x200B;을 선택한 다음 도메인을 지정합니다.

   ![활동](assets/vec_edit_3.png)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-temtest.md}}
