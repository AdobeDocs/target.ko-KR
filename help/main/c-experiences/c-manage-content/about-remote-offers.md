---
keywords: 원격 오퍼;캐시된 컨텐츠;다이내믹 컨텐츠;url 유형
description: '[!DNL Target] 외부에서 호스팅되는 콘텐츠를 제공하는 원격 오퍼를 만드는 방법과 캐시된 원격 오퍼와 동적 원격 오퍼 중에서 선택하는 방법을 알아봅니다.'
title: 원격 오퍼 만들기
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 6%
---
# 원격 오퍼 만들기 {#create-remote-offers}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Target] 외부에서 호스팅되는 콘텐츠를 제공하는 원격 오퍼를 만드는 방법과 캐시된 원격 오퍼와 동적 원격 오퍼 중에서 선택하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

원격 오퍼에는 [!DNL Adobe Target] 외부에서 호스팅되는 콘텐츠가 있습니다. [!DNL Target]이(가) 이 콘텐츠를 참조하고 웹 사이트에 전달합니다. 컨텐츠는 사용하기 쉽거나 보안상의 이유로 컨텐츠 관리 시스템(CMS) 또는 다른 시스템에 상주할 수 있습니다.

원격 오퍼의 예는 다음과 같습니다.

* 다양한 버전의 교차 판매
* 동적 장바구니 메시지
* 양식
* 계산기
* 이자율 업데이트
* 전자 메일
* 키오스크
* 음성 도우미

>[!NOTE]
>
>원격 오퍼는 **[!UICONTROL 오퍼]** > **[!UICONTROL 코드 오퍼]** 페이지 또는 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)에서 만들 수 있습니다. 콘텐츠가 [!DNL Target] 요청 위치에 삽입되기 때문에 **[!UICONTROL VEC(시각적 경험 작성기]**)에서 만들거나 적용할 수 없습니다. 이는 전역 [!DNL Target] 요청에 적합하지 않을 수 있습니다.

## 원격 오퍼 사용 우수 사례 {#section_7718512D08E14121B6F6B8C38134F4BC}

다음 모범 사례는 활동의 원격 오퍼에 적용됩니다.

* 원격 오퍼는 다음 위치에서 지원됩니다.

  * A/B 활동
  * XT (경험 타기팅) 활동
  * 양식 기반 워크플로

* 원격 오퍼는 다음 위치에서 지원되지 않습니다.

  * [프리미엄 기능](/help/main/c-intro/intro.md#premium): Automated Personalization(AP), 자동 타겟 및 권장 사항
  * VEC에 의존하는 MVT(Multivariate Testing) 및 VEC는 원격 오퍼를 지원하지 않습니다

* 오퍼가 [!DNL Target] 요청과 동일한 도메인에 있는 경우 **[!UICONTROL 온사이트 캐시]** 옵션을 사용하면 오퍼 위치에 대한 상대 URL을 사용할 수 있습니다. 활동이 스테이징 서버에서 프로덕션으로 이동하면 URL을 수동으로 변경하지 않고도 콘텐츠에 계속 액세스할 수 있습니다.

* 서버에서 동적으로 생성된 데이터가 포함된 테스트의 경우 **[!UICONTROL 온사이트 동적]** 옵션이 올바른 선택일 수 있습니다.
* 기존 원격 오퍼 콘텐츠의 모양만 테스트하려면 **[!UICONTROL 시각적 경험 작성기]**&#x200B;를 사용하여 콘텐츠 관리 시스템에서 반환된 콘텐츠의 모양과 느낌을 변경하십시오.
* [원격 오퍼 선택 표](#reference_B23BEDD29DDD47709A7651AFD27E776B)를 사용하면 특정 사례에 가장 적합한 오퍼 유형을 선택할 수 있습니다. 질문이 있는 경우 계정 담당자에게 문의하십시오.

## [!UICONTROL 온사이트 캐시됨] 및 [!UICONTROL 온사이트 동적] URL {#url-type}

원격 오퍼의 URL 유형은 콘텐츠가 [!DNL Target]에서 제공되는지 또는 콘텐츠를 호스팅하는 시스템에서 제공되는지를 결정합니다.

### [!UICONTROL 온사이트 캐시됨] URL {#onsite-cached}

캐시된 원격 오퍼의 콘텐츠가 [!DNL Target]에서 제공됩니다.

[!DNL Target]은(는) 두 시간마다 원격 URL에서 콘텐츠를 가져와서 [!DNL Target] 내부에 저장합니다. 방문자가 원격 오퍼를 포함하는 경험이 있는 사이트를 로드하면 [!DNL Target]에서 오퍼를 제공합니다.

캐시된 원격 오퍼는 향상된 보안을 제공합니다. [!DNL Target]에 로그인한 사용자는 콘텐츠를 변경할 수 없습니다. 콘텐츠를 변경하려면 콘텐츠 관리 시스템 또는 다른 시스템에 로그인하고 변경해야 합니다.

캐시된 원격 오퍼는 절대 또는 상대 URL을 수락합니다.

### [!UICONTROL 온사이트 동적] URL {#onsite-dynamic}

동적 원격 오퍼는 [!DNL Target]이(가) 아닌 콘텐츠 관리 시스템 또는 다른 시스템에서 제공됩니다.

[!DNL Target]에서 주기적으로 캐시하고 방문자가 사이트를 로드할 때마다 전달하는 콘텐츠 대신 동적 원격 오퍼가 콘텐츠를 호스팅하는 시스템을 호출합니다. 해당 호출에서 특정 정보를 전달할 수 있으므로 반환된 오퍼는 각 사용자에 대해 동적이거나 서로 다를 수 있습니다. 예를 들어 사용자가 다이내믹 원격 오퍼가 포함된 경험이 있는 신용 카드 웹 사이트에 로그인하면 사용자의 계정 정보가 있는 매개 변수를 URL에 전달할 수 있습니다. 그러면 웹 사이트에서 계좌 잔고와 같은 사용자별 정보를 제공할 수 있습니다.

하나 이상의 [!DNL Target] 요청 또는 요청 매개 변수를 추가하려면 **[!UICONTROL 매개 변수 추가]**&#x200B;를 클릭하십시오.

### 다이내믹 원격 오퍼 작동 방식 {#concept_CC2A969420B34364A9FA78C1CE251818}

다이내믹 원격 오퍼는 사이트의 다이내믹 페이지 기술을 사용하여 오퍼에 값을 전달합니다.

이 오퍼는 페이지가 렌더링된 후에 실행됩니다. 보이지 않는 iFrame은 데이터를 수집하여 프레임 밖으로 복사한 다음 전달된 값으로 페이지에 삽입합니다.

![방문자의 브라우저, 웹 사이트 및 Target 간의 다이내믹 원격 오퍼의 5단계 다이어그램](assets/remote_offer_howitworks_2.png)

1. 방문자의 브라우저가 서버에서 페이지를 요청합니다.
1. 브라우저는 mbox를 포함한 페이지를 렌더링합니다.
1. `mboxCreate` 호출에는 동적 콘텐츠를 렌더링하는 데 필요한 매개 변수가 포함되어 있습니다.
1. [!DNL Target]은(는) 동적 콘텐츠의 위치와 해당 매개 변수가 있는 URL을 반환하고 mbox 영역에 iFrame을 설정합니다.
1. 브라우저가 URL을 요청하고 페이지의 콘텐츠를 렌더링합니다.

### 원격 오퍼 선택 표 {#reference_B23BEDD29DDD47709A7651AFD27E776B}

원격 오퍼 선택 표는 선택할 원격 오퍼 유형을 결정하는 데 도움이 됩니다. **[!UICONTROL 온사이트 캐시됨]** 또는 **[!UICONTROL 온사이트 동적]**.

| 기능 | 온사이트 캐시 | 온사이트 동적 |
|--- |--- |--- |
| 방문자가 요청할 때마다 업데이트 | 아니오 | 예 |
| 컨텐츠 업데이트 | 2시간마다 캐시됨 | 각 요청 시 즉시 업데이트됨 |
| 로드 시간 | 고속 | 요청 처리로 인해 더 느림 |
| 페이지에서 JavaScript를 볼 수 있음 | 예 | 아니요, 하지만 URL을 통해 전달할 수 있음 |
| 오퍼에 JavaScript가 포함될 수 있음 | 예 | 예 |
| 오퍼 URL | 절대 또는 상대 | 상대 |
| 요청 컴퓨터 | Adobe 서버 | 방문자의 쿠키를 전달하는 방문자의 컴퓨터입니다 |

## [!UICONTROL 코드 오퍼] 페이지에서 원격 오퍼를 만듭니다. {#create-from-code-offers}

**[!UICONTROL 코드 오퍼]** 페이지에서 만든 원격 오퍼가 CMS 또는 다른 시스템에서 호스팅되는 콘텐츠를 참조하므로 [!DNL Target]이(가) 활동에서 이 콘텐츠를 제공할 수 있습니다.

1. **[!UICONTROL 오퍼]**&#x200B;를 클릭한 다음, **[!UICONTROL 코드 오퍼]** 탭을 선택합니다.
1. **[!UICONTROL 오퍼 만들기]** > **[!UICONTROL 원격 오퍼 만들기]**&#x200B;를 클릭합니다.

   ![하나의 리디렉션 오퍼와 [추가] 단추를 사용하여 리디렉션 오퍼 대화 상자 변경](assets/remote_offer_2.png)

1. **[!UICONTROL 원격 오퍼 만들기]** 대화 상자에서 오퍼를 설명하는 이름을 입력합니다.

   수사적 이름을 사용하면 사용자가 **[!UICONTROL 오퍼]** 라이브러리에서 오퍼를 빠르게 찾을 수 있습니다.

1. (조건부) [[!DNL Target Premium] 계정](/help/main/c-intro/intro.md#premium)의 경우 [작업 공간](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)을(를) 선택하십시오.

1. URL 유형, **[!UICONTROL 온사이트 캐시됨]** 또는 **[!UICONTROL 온사이트 동적]**&#x200B;을(를) 선택하십시오. [온사이트 캐시 및 온사이트 동적 URL](#url-type)을(를) 참조하십시오.

   ![하나의 리디렉션 오퍼와 [추가] 단추를 사용하여 리디렉션 오퍼 대화 상자 변경](assets/remote_offer_1.png)

1. 오퍼의 원격 URL을 입력합니다.

1. **[!UICONTROL 만들기]**&#x200B;를 클릭합니다.

## [!UICONTROL 양식 기반 경험 작성기]에서 원격 오퍼 만들기 {#create-from-form-composer}

[양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)에서 활동을 빌드하는 동안 해당 활동의 위치에서 직접 호스팅된 콘텐츠를 사용하기 위해 원격 오퍼를 만들 수도 있습니다.

1. 활동을 만드는 동안 **[!UICONTROL 콘텐츠]** 섹션을 표시할 위치를 선택하십시오.

1. **[!UICONTROL 콘텐츠]** 드롭다운 목록을 클릭하고 **[!UICONTROL 추가 작업]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmallList.svg))을 클릭한 다음 **[!UICONTROL 원격 오퍼 변경]**&#x200B;을 클릭합니다.

   ![하나의 리디렉션 오퍼와 [추가] 단추를 사용하여 리디렉션 오퍼 대화 상자 변경](assets/remote_offer_3.png)

1. **[!UICONTROL 오퍼 만들기]** > **[!UICONTROL 원격 오퍼 만들기]**&#x200B;를 클릭합니다.

   ![하나의 리디렉션 오퍼와 [추가] 단추를 사용하여 리디렉션 오퍼 대화 상자 변경](assets/remote_offer_4.png)

1. 오퍼를 설명하는 이름을 입력합니다.

   수사적 이름을 사용하면 사용자가 **[!UICONTROL Assets]** 라이브러리에서 오퍼를 빠르게 찾을 수 있습니다.

1. (조건부) [[!DNL Target Premium] 계정](/help/main/c-intro/intro.md#premium)의 경우 [작업 공간](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)을(를) 선택하십시오.

1. URL 유형, **[!UICONTROL 온사이트 캐시됨]** 또는 **[!UICONTROL 온사이트 동적]**&#x200B;을(를) 선택하십시오. [온사이트 캐시 및 온사이트 동적 URL](#url-type)을(를) 참조하십시오.

   ![하나의 리디렉션 오퍼와 [추가] 단추를 사용하여 리디렉션 오퍼 대화 상자 변경](assets/remote_offer_1.png)

1. 오퍼의 원격 URL을 입력합니다.

1. **[!UICONTROL 만들기]**&#x200B;를 클릭합니다.

## 활동에서 원격 오퍼 사용 {#use-remote-offers}

원격 오퍼는 경험 및 오퍼를 만들기 위한 비시각적 인터페이스인 [[!UICONTROL 양식 기반 경험 작성기]](/help/main/c-experiences/form-experience-composer.md)에 적용됩니다. 작성기는 **[!UICONTROL 시각적 경험 작성기]**&#x200B;를 사용할 수 없거나 실용적이지 않은 경우(예: 원격 오퍼를 사용하는 경험 만들기) **[!UICONTROL A/B 테스트]**, **[!UICONTROL 경험 타깃팅]**(XT), **[!UICONTROL Automated Personalization]**(AP) 및 **[!UICONTROL 권장 사항]** 활동에 유용합니다. 원격 오퍼는 현재 VEC(**[!UICONTROL 시각적 경험 작성기]**)에서 적용할 수 없습니다.

1. **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;에서 활동을 만들거나 편집합니다.

   자세한 단계별 지침은 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)를 참조하십시오.

1. 위치를 지정하고 필요한 대상 개선을 추가합니다.

1. **[!UICONTROL 콘텐츠]** 드롭다운 목록을 클릭하고 **[!UICONTROL 추가 작업]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmallList.svg))을 클릭한 다음 **[!UICONTROL 원격 오퍼 변경]**&#x200B;을 클릭합니다.

   ![하나의 리디렉션 오퍼와 [추가] 단추를 사용하여 리디렉션 오퍼 대화 상자 변경](assets/remote_offer_3.png)

1. **[!UICONTROL 원격 오퍼 변경]** 대화 상자에서 원격 오퍼를 선택한 다음 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.

1. 활동 구성을 완료합니다.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
