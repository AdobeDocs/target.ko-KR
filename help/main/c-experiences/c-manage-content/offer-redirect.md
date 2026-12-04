---
keywords: 리디렉션 오퍼;리디렉션 오퍼 만들기;html 오퍼 추가;리디렉션에서 모든 URL 매개 변수 전달
description: 방문자를 다른 페이지로 보내는 리디렉션 오퍼를 만드는 방법과 이를 활동에 적용하는 방법을 알아봅니다.
title: 리디렉션 오퍼 만들기
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1076'
ht-degree: 1%
---
# 리디렉션 오퍼 만들기 {#create-redirect-offers}

>[!BEGINSHADEBOX]

**이 페이지에서:** 방문자를 다른 페이지로 보내는 리디렉션 오퍼를 만드는 방법과 이를 활동에 적용하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>리디렉션 오퍼를 사용하는 테스트를 실행하기 전에 구현 컨설턴트에게 문의하십시오.

리디렉션 오퍼는 페이지 내의 콘텐츠를 변경하는 대신 방문자를 다른 페이지로 보냅니다. 이것은 A/B 테스트가 페이지 A와 페이지 B를 비교하는 완전히 다른 두 페이지의 비교에 적합합니다. **[!UICONTROL A/B 테스트]** 활동에는 두 가지 경험이 있습니다. 하나는 기본 페이지 A를 가리키고 다른 하나는 리디렉션 오퍼를 사용하여 방문자를 페이지 B로 보냅니다.

리디렉션 오퍼는 브라우저를 리디렉션하는 JavaScript 코드를 실행합니다. 이 코드는 `window.location.replace();` 메서드를 사용하므로 방문자를 리디렉션하는 페이지는 브라우저 기록에 저장되지 않습니다. 따라서 방문자는 여전히 브라우저의 뒤로 버튼을 사용할 수 있습니다. 랜딩 페이지의 레퍼러 값을 전달하려면 리디렉션 오퍼 대신 HTML 오퍼를 사용하십시오.

>[!NOTE]
>
>* 리디렉션 오퍼는 **[!UICONTROL 오퍼]** > **[!UICONTROL 코드 오퍼]** 페이지 또는 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)에서 만들 수 있습니다. 콘텐츠가 [!DNL Target] 요청 위치에 삽입되기 때문에 **[!UICONTROL VEC(시각적 경험 작성기]**)에서 만들거나 적용할 수 없습니다. 이는 전역 [!DNL Target] 요청에 적합하지 않을 수 있습니다.
>
>* 리디렉션 오퍼는 AJAX mbox(`mboxUpdate`)에서 사용할 수 없습니다.
>
>* [**[!UICONTROL Analytics를 보고 소스로 사용]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md)(A4T)하는 활동의 리디렉션 오퍼에는 최소 요구 사항을 충족하는 구현이 필요하며, 추가 중요 정보가 적용됩니다. [리디렉션 오퍼 - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)를 참조하십시오.
>
>* 리디렉션하는 경험을 설정하려면 [URL로 리디렉션](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url)을 참조하세요.


## 리디렉션 URL 및 옵션 {#redirect-url-and-options}

리디렉션 오퍼의 URL 및 옵션은 방문자를 보내는 위치와 대상 페이지로 전달되는 정보를 정의합니다. 이 페이지의 두 작성 절차에서 모두 사용됩니다.

리디렉션 URL은 절대 URL이어야 합니다.

>[!NOTE]
>
>리디렉션 URL이 방문자에게 동일한 활동의 자격을 부여하는 경우 리디렉션 오퍼는 무한 루프를 유발합니다. 루프를 방지하려면 리디렉션 URL에 쿼리 매개 변수를 추가한 다음(예: `?redirect=true`) 활동 대상자나 템플릿 규칙에서 이 매개 변수가 없는지 확인합니다. 그런 다음 리디렉션 후에 방문자가 활동의 자격을 다시 부여받지 않습니다.

다음 옵션은 리디렉션 오퍼를 사용자 지정합니다.

* **[!UICONTROL 모든 URL 매개 변수 포함]:** 이전 페이지에 있는 모든 URL 매개 변수를 리디렉션된 페이지에 전파합니다.

  예를 들어 남성 페이지에서 남성 셔츠 카테고리 페이지로 리디렉션하면 URL의 동적 매개 변수를 유지할 수 있으며, 이는 방문자가 이메일, 배너 광고, 검색 광고를 통해 사이트에 도달했는지 또는 유기적으로 도달했는지 여부를 추적합니다. 이 옵션을 사용하면 URL 상자에 `https://www.mycompany.com/mensShirts.html`만 입력했을 때 `https://www.mycompany.com/mens.html?emailId=123` 페이지의 리디렉션 오퍼가 자동으로 `https://www.mycompany.com/mensShirts.html?emailId=123`이(가) 됩니다.

* **[!UICONTROL mbox 세션 ID 전달]:**&#x200B;에 리디렉션에서 `sessionId`이(가) 자동으로 포함됩니다. 이 옵션은 다른 도메인으로 리디렉션하는 데 필요하지만, 테스트에서 이메일을 클릭하거나 한 도메인에서 다른 도메인으로 클릭하는 경우에만 필요합니다. `sessionId`이(가) 방문자의 쿠키와 일치하므로 방문자가 계속 추적되고 적절한 콘텐츠가 표시됩니다.

  퍼스트 파티 및 타사 쿠키 설정을 사용하면 도메인을 교차할 때 mbox 세션 ID를 전달할 필요가 없습니다. 이 ID는 타사 쿠키에서 유지되므로 URL에는 필요하지 않습니다.

## [!UICONTROL 코드 오퍼] 페이지에서 리디렉션 오퍼 만들기 {#create-from-code-offers}

**[!UICONTROL 코드 오퍼]** 페이지에서 만든 리디렉션 오퍼는 방문자를 다른 페이지로 보냅니다. 예를 들어 A/B 테스트에서 완전히 다른 두 페이지를 비교합니다.

1. **[!UICONTROL 오퍼]**&#x200B;를 클릭한 다음, **[!UICONTROL 코드 오퍼]** 탭을 선택합니다.

1. **[!UICONTROL 오퍼 만들기]** > **[!UICONTROL 오퍼 리디렉션]**&#x200B;을 클릭합니다.

   ![오퍼 만들기 메뉴를 열고 리디렉션 오퍼가 강조 표시된 오퍼 페이지의 코드 오퍼 탭](assets/offer_redirect_1.png)

1. 오퍼를 설명하는 이름을 입력합니다.

   수사적 이름을 사용하면 사용자가 **[!UICONTROL Assets]** 라이브러리에서 오퍼를 빠르게 찾을 수 있습니다.

1. (조건부) [[!DNL Target Premium] 계정](/help/main/c-intro/intro.md#premium)의 경우 [작업 공간](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)을(를) 선택하십시오.

1. 리디렉션할 콘텐츠 또는 대상의 절대 URL을 입력합니다.

1. 리디렉션 오퍼를 사용자 지정하는 옵션을 선택합니다. [리디렉션 URL 및 옵션](#redirect-url-and-options)을 참조하세요.

   ![이름, Workspace 및 리디렉션 URL 필드가 포함된 리디렉션 오퍼 만들기 대화 상자 및 모든 URL 매개 변수 포함 및 mbox 세션 ID 전달 전환이 강조 표시됨](assets/offer_redirect_2.png)

1. **[!UICONTROL 만들기]**&#x200B;를 클릭합니다.

## [!UICONTROL 양식 기반 경험 작성기]에서 리디렉션 오퍼 만들기 {#create-from-form-composer}

[양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)에서 활동을 빌드하는 동안 리디렉션 오퍼를 만들어 해당 활동의 위치 방문자를 다른 페이지로 보낼 수도 있습니다.

1. 활동을 만드는 동안 **[!UICONTROL 콘텐츠]** 섹션을 표시할 위치를 선택하십시오.

1. **[!UICONTROL 콘텐츠]** 드롭다운 목록을 클릭하고 **[!UICONTROL 추가 작업]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmallList.svg))을 클릭한 다음 **[!UICONTROL 리디렉션 오퍼 변경]**&#x200B;을 클릭합니다.

   ![리디렉션 오퍼 변경이 강조 표시된 양식 기반 경험 작성기의 위치 콘텐츠 메뉴](assets/offer_redirect_3.png)

1. **[!UICONTROL 오퍼 만들기]** > **[!UICONTROL 오퍼 리디렉션]**&#x200B;을 클릭합니다.

   ![오퍼 만들기 메뉴를 열고 리디렉션 오퍼를 강조 표시한 상태로 리디렉션 오퍼 변경 대화 상자](assets/offer_redirect_4.png)

1. 오퍼를 설명하는 이름을 입력합니다.

   수사적 이름을 사용하면 사용자가 **[!UICONTROL Assets]** 라이브러리에서 오퍼를 빠르게 찾을 수 있습니다.

1. 리디렉션할 콘텐츠 또는 대상의 절대 URL을 입력합니다.

1. 리디렉션 오퍼를 사용자 지정하는 옵션을 선택합니다. [리디렉션 URL 및 옵션](#redirect-url-and-options)을 참조하세요.

   ![이름, Workspace 및 리디렉션 URL 필드가 포함된 리디렉션 오퍼 만들기 대화 상자 및 모든 URL 매개 변수 포함 및 mbox 세션 ID 전달 전환이 강조 표시됨](assets/offer_redirect_2.png)

1. **[!UICONTROL 만들기]**&#x200B;를 클릭합니다.

## 활동에서 리디렉션 오퍼 사용 {#use-redirect-offers}

리디렉션 오퍼는 경험 및 오퍼를 만들기 위한 비시각적 인터페이스인 [[!UICONTROL 양식 기반 경험 작성기]](/help/main/c-experiences/form-experience-composer.md)에 적용됩니다. 작성기는 **[!UICONTROL 시각적 경험 작성기]**&#x200B;를 사용할 수 없거나 실용적이지 않은 경우(예: 리디렉션 오퍼를 사용하는 경험을 만들 때) **[!UICONTROL A/B 테스트]**, **[!UICONTROL 경험 타깃팅]**(XT), **[!UICONTROL Automated Personalization]**(AP) 및 **[!UICONTROL 권장 사항]** 활동에 유용합니다. 리디렉션 오퍼는 현재 VEC(**[!UICONTROL 시각적 경험 작성기]**)에서 적용할 수 없습니다.

1. **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;에서 활동을 만들거나 편집합니다.

   자세한 단계별 지침은 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)를 참조하십시오.

1. 위치를 지정하고 필요한 대상 개선을 추가합니다.

1. **[!UICONTROL 콘텐츠]** 드롭다운 목록을 클릭하고 **[!UICONTROL 추가 작업]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmallList.svg))을 클릭한 다음 **[!UICONTROL 리디렉션 오퍼 변경]**&#x200B;을 클릭합니다.

   ![리디렉션 오퍼 변경이 강조 표시된 양식 기반 경험 작성기의 위치 콘텐츠 메뉴](assets/offer_redirect_3.png)

1. **[!UICONTROL 리디렉션 오퍼 변경]** 대화 상자에서 리디렉션 오퍼를 선택한 다음 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.

   ![하나의 리디렉션 오퍼와 [추가] 단추를 사용하여 리디렉션 오퍼 대화 상자 변경](assets/offer_redirect_5.png)

1. 활동 구성을 완료합니다.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
