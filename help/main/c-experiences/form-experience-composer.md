---
keywords: 양식 기반 경험 작성기;양식 기반 작성기;세분화
description: 비시각적 경험 작성에 Adobe [!DNL Target] 양식 기반 경험 작성기를 사용하는 방법을 알아봅니다. VEC를 사용할 수 없거나 실용적이지 않은 경우 이 작성기를 사용하십시오.
title: 양식 기반 경험 작성기를 사용하려면 어떻게 해야 합니까?
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# 양식 기반 경험 작성기 {#form-experience-composer}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target] **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;를 사용하여 활동에 대한 경험 및 오퍼를 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 양식 기반 경험 작성기]**&#x200B;는 활동의 경험과 오퍼를 만들기 위한 비시각적 인터페이스입니다. **[!UICONTROL 시각적 경험 작성기]**(VEC)를 사용할 수 없거나 실용적이지 않은 경우(예: 이메일, 키오스크 및 음성 도우미로 경험과 오퍼를 게재할 때) **[!UICONTROL A/B 테스트]**, **[!UICONTROL 경험 타깃팅]**, **[!UICONTROL Automated Personalization]** 및 **[!UICONTROL 권장 사항]** 활동에 사용하십시오.

**[!UICONTROL 권장 사항]** 활동에 경험이 없습니다. 대신 기준과 디자인을 선택합니다. 여러 기준이나 디자인을 선택하면 [!DNL Target]에서 자동으로 경험을 생성합니다.

## 작성기 열기

활동 만들기 대화 상자에서 시작하여 **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;를 엽니다.

1. **[!UICONTROL 활동 만들기]**&#x200B;를 클릭한 다음 활동 유형: **[!UICONTROL A/B 테스트]**, **[!UICONTROL 경험 타깃팅]**, **[!UICONTROL Automated Personalization]** 또는 **[!UICONTROL 권장 사항]**&#x200B;을 선택합니다.

1. **[!UICONTROL 활동 만들기]** 대화 상자에서 **[!UICONTROL 양식]**&#x200B;을 선택합니다.

   ![](assets/form_1.png)

1. (조건부) [!DNL Target Premium] 고객의 경우 **[!UICONTROL Workspace 선택]** 드롭다운 목록에서 [작업 공간](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)을(를) 선택하십시오.

   **[!UICONTROL Workspace 선택]** 옵션은 [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium) 기능이며 [!DNL Target Standard] 라이선스와 함께 표시되지 않을 수 있습니다.

1. 속성을 선택합니다.

1. **[!UICONTROL 만들기]**&#x200B;를 클릭합니다.

   작성기가 열립니다. **[!UICONTROL 권장 사항]** 활동에 대한 화면이 다릅니다. 해당 활동 유형에는 경험이 없기 때문입니다.

## 활동 구성

각 활동에는 이름, 하나 이상의 위치 및 해당 활동에 적합한 대상이 필요합니다.

1. **[!UICONTROL 이름 바꾸기]** 아이콘( ![이름 바꾸기 아이콘](/help/main/assets/icons/MoreSmallListVert.svg))을 클릭하고 **[!UICONTROL 이름 바꾸기]**&#x200B;를 클릭하고 활동 이름을 입력한 다음 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

   {{activity-name-rules}}

1. **[!UICONTROL 위치 선택]** 드롭다운에서 사용 가능한 위치 목록에서 위치를 선택합니다.

   나열되지 않은 위치(예: mbox를 페이지에서 아직 만들거나 보지 않은 경우)도 입력할 수 있습니다. 위치 이름을 신중하게 입력합니다. 맞춤법 또는 대소문자가 mbox 호출과 다를 경우 활동이 전달되지 않습니다. 수동으로 입력한 위치는 해당 활동의 위치 목록에 저장되므로 **[!UICONTROL 위치 선택]** 드롭다운 목록에서 다시 선택할 수 있습니다.

   >[!NOTE]
   >
   >수동으로 입력한 위치는 활동의 컨텍스트에서만 저장됩니다. 콘텐츠 게재 호출이 수행되면 생성됩니다. 그런 다음 다른 활동, 대상 및 다른 위치 드롭다운 목록에서 사용할 수 있게 됩니다.

   ![](assets/form_2.png)

1. **[!UICONTROL 대상 개선 추가]**&#x200B;를 클릭하고 [대상](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522)을 하나 이상 선택한 다음 **[!UICONTROL 완료]**&#x200B;를 클릭합니다.

   **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;에서 전체 대상 기능이 세분화를 대체했습니다. 기존 활동의 세분화가 [활동 전용 대상](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483)(으)로 마이그레이션되었습니다.

## 위치에 콘텐츠 추가 {#add-content}

**[!UICONTROL 콘텐츠]** 섹션의 고급 메뉴(![고급 메뉴 아이콘](/help/main/assets/icons/MoreSmallList.svg))에서 위치에 전달할 콘텐츠 유형을 선택한 다음 해당 콘텐츠를 지정합니다. 사용 가능한 옵션은 활동 유형에 따라 다릅니다.

![](assets/form_3.png)

### 기존 콘텐츠 선택

[!DNL Target]에 이미 있는 콘텐츠를 전달하려면 다음 옵션을 사용하십시오.

* **[!UICONTROL HTML 오퍼 변경]**: 기존 HTML 오퍼를 선택하십시오.
* **[!UICONTROL JSON 오퍼 변경]**: 기존 JSON 오퍼를 선택합니다.
* **[!UICONTROL 이미지 오퍼 변경]**: [!DNL Target] 콘텐츠 라이브러리에 저장된 이미지를 선택하십시오. 이미지에 링크 추가(클릭스루, 대상, 랜딩 페이지 등):

  1. **[!UICONTROL 이미지 오퍼 변경]**&#x200B;을 클릭합니다.
  1. 이미지를 선택한 다음 **[!UICONTROL 링크 편집]**&#x200B;을 클릭합니다.
  1. URL을 입력하거나 사이트의 페이지를 선택한 다음 **[!UICONTROL 업데이트]**&#x200B;를 클릭합니다.

* **[!UICONTROL 경험 조각 변경]**: 경험 조각을 선택합니다. [경험 조각](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)을 참조하세요.
* **[!UICONTROL 콘텐츠 조각 변경]**: 콘텐츠 조각을 선택합니다. [콘텐츠 조각](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md)을 참조하세요.
* **[!UICONTROL 리디렉션 오퍼 변경]**: 기존 리디렉션 오퍼를 선택하십시오. [리디렉션 오퍼 만들기](/help/main/c-experiences/c-manage-content/offer-redirect.md)를 참조하십시오.
* **[!UICONTROL 원격 오퍼 변경]**: 기존 원격 오퍼를 선택하십시오. [원격 오퍼 만들기](/help/main/c-experiences/c-manage-content/about-remote-offers.md)를 참조하세요.

### 새 콘텐츠 만들기

다음 옵션을 사용하여 위치에 대한 새 코드 오퍼를 만듭니다.

**HTML 오퍼 만들기:**

1. **[!UICONTROL 콘텐츠]** 섹션의 고급 메뉴(![고급 메뉴 아이콘](/help/main/assets/icons/MoreSmallList.svg))에서 **[!UICONTROL HTML 오퍼 만들기]**&#x200B;를 클릭합니다.
1. 오퍼 이름을 입력합니다.
1. **[!UICONTROL 코드]** 상자에 HTML 코드를 입력하거나 붙여 넣습니다.
1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

**JSON 오퍼 만들기:**

1. **[!UICONTROL 콘텐츠]** 섹션의 고급 메뉴(![고급 메뉴 아이콘](/help/main/assets/icons/MoreSmallList.svg))에서 **[!UICONTROL JSON 오퍼 만들기]**&#x200B;를 클릭합니다.

1. 오퍼 이름을 입력합니다.

1. **[!UICONTROL 코드]** 상자에 JSON 코드를 입력하거나 붙여 넣습니다.

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

### 추천 또는 오퍼 결정 추가

* **[!UICONTROL 권장 사항 추가]**: **[!UICONTROL 권장 사항]** 활동에 사용할 수 있습니다. 페이지 유형을 선택한 다음 인터페이스의 단계를 따릅니다. 선택한 기준 카드에는 해당 기준을 편집할 수 있는 직접 링크도 포함되어 있습니다. [권장 사항 활동 만들기](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)를 참조하세요.
* **[!UICONTROL 오퍼 결정 추가]**: 3단계 안내 워크플로의 **[!UICONTROL 타깃팅]** 페이지에서 사용할 수 있습니다. 수동 **[!UICONTROL A/B 테스트]** 및 **[!UICONTROL 경험 타깃팅]**(XT) 활동에만 사용할 수 있습니다. [!DNL Adobe Journey Optimizer]에서 만든 오퍼를 활동에 추가하여 offer decisioning으로 최상의 다이내믹 오퍼와 경험을 제공합니다. [오퍼 결정 사용](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md)을 참조하세요.

## 활동 완료

콘텐츠가 정의된 후 필요한 경우 더 많은 위치를 추가하고 활동 워크플로우를 계속합니다.

1. (선택 사항, **[!UICONTROL A/B 테스트]**, **[!UICONTROL Automated Personalization]** 및 **[!UICONTROL 경험 타깃팅]** 활동의 경우) 추가 위치에 콘텐츠를 전달하려면 **[!UICONTROL 위치 추가]**&#x200B;를 클릭한 다음 위치와 콘텐츠를 구성하십시오.

1. **[!UICONTROL 다음]**&#x200B;을 클릭한 다음 활동 유형에 대한 나머지 단계를 완료합니다.

   * [A/B 테스트 만들기](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [경험 타깃팅 활동 만들기](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [권장 사항 활동 만들기](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## 교육 비디오: 양식 기반 작성기 ![튜토리얼 배지](/help/main/assets/tutorial.png)

이 비디오에서는 다음 주제를 보여 줍니다.

* **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;를 사용하여 활동을 만듭니다.
* **[!UICONTROL 시각적 경험 작성기]** 대신 **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;를 사용하는 시기를 이해합니다.
* 세분화를 사용하여 위치를 타깃팅합니다.

>[!VIDEO](https://video.tv.adobe.com/v/3507885?captions=kor)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}
