---
keywords: 원격 오퍼;캐시된 컨텐츠;다이내믹 컨텐츠;url 유형
description: '[!DNL Target]에서 원격 오퍼를 활용하여 CMS 또는 다른 시스템에서 외부 콘텐츠를 호스팅하는 방법에 대해 알아봅니다.'
title: 원격 오퍼를 만드는 방법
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
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '1148'
ht-degree: 24%
---
# 원격 오퍼 만들기

원격 오퍼를 사용하여 [!DNL Adobe Target]의 외부에 있는 콘텐츠를 호스팅하면 [!DNL Target]이(가) 이 콘텐츠를 참조하고 사용자 웹 사이트로 전달할 수 있습니다. 이 콘텐츠는 간편한 사용 또는 보안상의 이유로 콘텐츠 관리 시스템(CMS) 또는 다른 시스템에 상주할 수 있습니다.

원격 오퍼는 [!UICONTROL 오퍼] > [!UICONTROL 코드 오퍼] 페이지 또는 [Forms 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)에서 만들 수 있습니다. [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC)에서 원격 오퍼를 만들거나 적용할 수 없습니다. [!DNL Target] 요청 위치에 콘텐츠가 삽입되므로 이러한 위치는 전역 [!DNL Target] 요청에 적합하지 않을 수 있습니다.

원격 오퍼의 예는 다음과 같습니다.

* 크로스셀의 여러 버전
* 동적 장바구니 메시지
* 양식
* 계산기
* 이자율 업데이트
* 전자 메일
* 키오스크
* 음성 도우미

## 원격 오퍼 사용 우수 사례 {#section_7718512D08E14121B6F6B8C38134F4BC}

활동에서 원격 오퍼를 사용하는 우수 사례:

* 원격 오퍼는 다음 위치에서 지원됩니다.

  * A/B 활동
  * XT (경험 타기팅) 활동
  * 양식 기반 워크플로

* 원격 오퍼는 다음 위치에서 지원되지 않습니다.

  * [프리미엄 기능](/help/main/c-intro/intro.md#premium)(Automated Personalization(AP), 자동 타겟 및 권장 사항)
  * Multivariate Testing(MVT)는 원격 오퍼를 지원하지 않는 VEC에 의존하기 때문에

* 오퍼가 [!DNL Target] 요청과 동일한 도메인에 있는 경우 [!UICONTROL 캐시됨] 옵션을 사용하면 오퍼 위치를 설명하는 데 상대 URL을 사용할 수 있습니다.

  즉, 활동을 스테이징 서버에서 프로덕션으로 이동할 때 URL을 수동으로 변경하지 않고도 콘텐츠에 자동으로 액세스할 수 있습니다.

* 서버에서 동적으로 생성된 데이터가 테스트에 포함되는 경우 [!UICONTROL 동적] 선택 사항을 선택하는 것이 좋습니다.
* 기존 원격 오퍼 컨텐츠의 모양만 테스트하려는 경우, [!UICONTROL 시각적 경험 작성기]를 사용하여 컨텐츠 관리 시스템에서 반환되는 컨텐츠의 모양과 느낌을 변경하십시오.
* 특정 사례에 가장 적합한 오퍼를 선택하려면 [원격 오퍼 선택 표](#reference_B23BEDD29DDD47709A7651AFD27E776B)(아래)를 사용하십시오. 의문 사항이 있는 경우 계정 담당자에게 문의하십시오.

## [!UICONTROL 코드 오퍼] 페이지에서 원격 오퍼를 만듭니다.

1. **[!UICONTROL 오퍼]**&#x200B;를 클릭한 다음, **[!UICONTROL 코드 오퍼]** 탭을 선택합니다.

1. **[!UICONTROL 오퍼 만들기]** > **[!UICONTROL 원격 오퍼 만들기]**&#x200B;를 클릭합니다.

1. [!UICONTROL 원격 오퍼 만들기] 대화 상자에서 오퍼를 설명하는 이름을 입력합니다.

   수사적 이름을 사용하면 회원님과 다른 사용자가 [!UICONTROL 오퍼] 라이브러리에서 오퍼를 빠르게 찾을 수 있습니다.

1. (조건부) [Target Premium 계정](/help/main/c-intro/intro.md#premium)이 있는 경우 원하는 [작업 공간](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC)을(를) 선택하십시오.

1. 리디렉션 URL 유형을 지정합니다.

   자세한 내용은 아래 [리디렉션 URL 유형: [!UICONTROL 온사이트 캐시됨] 또는 [!UICONTROL 온사이트 동적]](#url-type)을 참조하십시오.

1. 원격 오퍼에 대한 절대 원격 URL을 지정합니다.

1. **[!UICONTROL 만들기]**&#x200B;를 클릭합니다.

## [!UICONTROL 양식 기반 경험 작성기]를 사용하여 원격 오퍼 만들기

1. [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)를 사용하여 활동을 만드는 동안 **[!UICONTROL 콘텐츠]** 섹션을 표시할 위치를 선택하십시오.
1. **[!UICONTROL 콘텐츠]** 드롭다운 목록을 클릭하고 **[!UICONTROL 목록]** 아이콘(![목록](/help/main/assets/icons/MoreSmallList.svg))을 클릭한 다음 **[!UICONTROL 원격 오퍼 변경]**&#x200B;을 클릭합니다.

1. **[!UICONTROL 오퍼 만들기]** > **[!UICONTROL 원격 오퍼 만들기]**&#x200B;를 클릭합니다.

1. 오퍼에 대해 수사적 이름을 지정합니다.

   수사적 이름을 사용하면 사용자와 다른 사람이 [!UICONTROL 자산] 라이브러리에서 오퍼를 빨리 찾을 수 있습니다.

1. (조건부) [Target Premium 계정](/help/main/c-intro/intro.md#premium)이 있는 경우 원하는 [작업 공간](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC)을(를) 선택하십시오.

1. 리디렉션 URL 유형을 지정합니다.

   자세한 내용은 아래 [리디렉션 URL 유형: [!UICONTROL 온사이트 캐시됨] 또는 [!UICONTROL 온사이트 동적]](#url-type)을 참조하십시오.

1. 원격 오퍼에 대한 원격 URL을 지정하십시오.

1. **[!UICONTROL 만들기]**&#x200B;를 클릭합니다.

## 리디렉션 URL 유형: [!UICONTROL 온사이트 캐시됨] 또는 [!UICONTROL 온사이트 동적] {#url-type}

다음 정보는 두 옵션 간의 차이점을 이해하는 데 도움이 됩니다.

### [!UICONTROL 온사이트 캐시됨] URL

캐시된 원격 오퍼에 대한 콘텐츠가 [!DNL Target]에서 제공됩니다.

[!DNL Target]은(는) 두 시간마다 원격 URL에서 콘텐츠를 가져온 다음 [!DNL Target] 내부에 콘텐츠를 저장합니다. 방문자가 원격 오퍼가 포함된 경험이 있는 사이트를 로드하면 [!DNL Target]에서 오퍼를 제공합니다.

[!DNL Target]에 로그인한 사용자는 콘텐츠를 변경할 수 없으므로 캐시된 원격 오퍼는 향상된 보안을 제공합니다. 콘텐츠를 변경하려면 누군가가 콘텐츠 관리 시스템이나 다른 시스템에 로그인하여 콘텐츠를 변경해야 합니다.

캐시된 원격 오퍼에 대한 절대 또는 상대 URL을 지정할 수 있습니다.

### [!UICONTROL 온사이트 동적] URL

동적 원격 오퍼는 [!DNL Target]이(가) 아닌 콘텐츠 관리 또는 다른 시스템에서 제공됩니다.

방문자가 원격 오퍼를 포함하는 경험이 있는 사이트를 로드할 때마다 [!DNL Target]에서 컨텐츠를 주기적으로 캐시한 다음 전달하는 것을 원치 않을 수 있습니다. 대신 컨텐츠를 호스팅하는 시스템을 호출하고 반환된 오퍼가 각 사용자에 대해 동적이거나 서로 다를 수 있도록 특정 정보를 전달할 수 있습니다. 예를 들어, 사용자가 다이내믹 원격 오퍼가 있는 경험이 포함된 신용 카드 웹 사이트에 로그인하는 경우, 사용자 계정 정보를 얻기 위해 URL에 매개 변수를 전달할 수 있습니다. 그러면 웹 사이트에서는 계좌 잔고와 같은 사용자별 정보를 제공할 수 있습니다.

**[!UICONTROL 매개 변수 추가]**&#x200B;를 클릭하여 하나 이상의 [!DNL Target] 요청 또는 요청 매개 변수를 추가할 수 있습니다.

## 활동에서 원격 오퍼 사용

[!UICONTROL 양식 기반 경험 작성기]를 사용하여 원격 오퍼를 적용합니다. 현재 [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC)를 사용하여 원격 오퍼를 적용할 수 없습니다.

[!DNL Adobe Target] [!UICONTROL 양식 기반 경험 작성기]는 [!UICONTROL 시각적 경험 작성기]를 사용할 수 없거나 실용적이지 않을 때 [!UICONTROL A/B 테스트], [!UICONTROL 경험 타깃팅]&#x200B;(XT), [!UICONTROL Automated Personalization]&#x200B;(AP) 및 [!UICONTROL 권장 사항] 활동에 사용할 경험을 만드는 데 유용한 시각적이지 않은 경험 및 오퍼 만들기 인터페이스입니다. 예를 들어 [!UICONTROL 양식 기반 경험 작성기]를 사용하여 원격 오퍼를 사용하는 경험을 만들 수 있습니다.

1. [!UICONTROL 양식 기반 경험 작성기]에서 활동을 만들거나 편집합니다.

   자세한 단계별 지침은 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)를 참조하십시오.

1. 원하는 위치를 지정하고 필요에 따라 대상 세분화를 추가합니다.

1. **[!UICONTROL 콘텐츠]** 드롭다운 목록을 클릭하고 **[!UICONTROL 목록]** 아이콘(![목록](/help/main/assets/icons/MoreSmallList.svg))을 클릭한 다음 **[!UICONTROL 원격 오퍼 변경]**&#x200B;을 클릭합니다.

1. [!UICONTROL 원격 오퍼 변경] 대화 상자에서 원하는 원격 오퍼를 선택한 다음 **[!UICONTROL 오퍼 만들기]** > **[!UICONTROL 원격 오퍼]**&#x200B;를 클릭합니다.

1. 활동 구성을 완료합니다.

## 다이내믹 원격 오퍼 작동 방식 {#concept_CC2A969420B34364A9FA78C1CE251818}

다이내믹 원격 오퍼에서는 다이내믹 페이지 기술을 사용하여 값을 오퍼에 전달합니다.

페이지를 렌더링한 후 오퍼가 실행됩니다. 보이지 않는 iFrame은 데이터를 수집하여 프레임에서 복사하고 페이지에 를 삽입하여 전달된 값을 로드합니다.

![remote_offer_howitworks_2 이미지](assets/remote_offer_howitworks_2.jpeg)

1. 방문자의 브라우저가 서버에서 페이지를 요청합니다.

2. 브라우저는 mbox를 포함하여 페이지를 렌더링합니다.

3. `mboxCreate` 호출에 동적 콘텐츠를 렌더링하는 데 필요한 매개 변수가 포함되어 있습니다.

4. [!DNL Target]이(가) 동적 콘텐츠의 위치와 매개 변수가 있는 URL을 반환합니다. mbox 영역에 iFrame을 설정합니다.

5. 브라우저가 URL을 요청하고 페이지에서 렌더링합니다.

## 원격 오퍼 선택 표 {#reference_B23BEDD29DDD47709A7651AFD27E776B}

원격 오퍼 선택 표를 사용하면 선택할 원격 오퍼 유형을 결정할 수 있습니다. [!UICONTROL 온사이트 캐시됨] 또는 [!UICONTROL 온사이트 동적].

| 기능 | 온사이트 캐시 | 온사이트 동적 |
|--- |--- |--- |
| 방문자가 요청할 때마다 업데이트 | 아니오 | 예 |
| 컨텐츠 업데이트 | 2시간마다 캐시됨 | 각 요청 시 즉시 업데이트됨 |
| 로드 시간 | 고속 | 요청 처리로 인해 더 느림 |
| 페이지에서 JavaScript를 볼 수 있음 | 예 | 아니요, 하지만 URL을 통해 전달할 수 있음 |
| 오퍼에 JavaScript가 포함될 수 있음 | 예 | 예 |
| 오퍼 URL | 절대 또는 상대 | 상대 |
| 요청 컴퓨터 | Adobe 서버 | 방문자 쿠키가 저장되어 있는 방문자 컴퓨터 |

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
