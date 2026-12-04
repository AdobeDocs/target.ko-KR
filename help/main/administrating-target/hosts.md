---
keywords: 호스트;호스트 그룹;문제 해결;우수 사례;ubox;리디렉션;리디렉션;목록;허용 목록;차단 목록;차단 목록;허용 목록
description: Adobe [!DNL Target]에서 간편한 관리 및 개별 보고를 위해 웹 사이트 및 사전 프로덕션 환경을 구성하는 방법에 대해 알아봅니다.
title: 호스트
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 31c661c0-686d-440e-ad58-864fb853b1c4
TQID: 'https://experienceleague.adobe.com/xgqNVseu3l-0JjsJuUp74zkyYDAs3klz1YllL64vHWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 6%
---
# 호스트 {#hosts}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Target]이(가) 호스트를 인식하는 방법, 정렬, 검색, 허용 목록 및 삭제를 통해 호스트를 관리하는 방법, 일반적인 호스트 문제를 해결하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]에서 쉽게 관리하고 개별적으로 보고하도록 사이트 및 사전 프로덕션 환경을 구성하십시오. 호스트 관리의 기본 목적은 비활성화 상태 컨텐츠가 실수로 웹 사이트에 나타나지 않도록 하는 것입니다. 또한 호스트 관리에서는 보고서 데이터를 [환경](/help/main/administrating-target/environments.md)별로 구분합니다.

호스트는 [!DNL Target] 요청이 수행된 모든 도메인입니다. 웹 사이트에서는 일반적으로 [!DNL Target]을(를) 요청하는 URL의 `location.hostname` 속성입니다.

기본적으로 [!DNL Target]은(는) [!DNL Target]개의 요청을 하고 [!DNL Target]개의 응답을 받을 수 있는 호스트를 제한하지 않습니다. 새 호스트가 요청을 수행하면 자동으로 작동합니다. 이 프로세스를 통해 알 수 없거나 예측할 수 없는 다양한 도메인에서 테스트할 수도 있습니다. 이 기본 동작을 무시하려면 호스트를 [!DNL Target]에서 사용할 수 있도록 제한하기 위해 허용 목록에 추가하다 또는 차단 목록에 추가하다를 설정하십시오.

{{permissions-update}}

호스트를 관리하려면 **[!UICONTROL 관리]** > **[!UICONTROL 호스트]**&#x200B;를 클릭하십시오.

## 호스트 인식 {#recognizing-hosts}

>[!NOTE]
>
>**[!UICONTROL 프로덕션]** 환경은 이름을 바꾸더라도 삭제할 수 없습니다. 이 환경은 마지막, 활성 활동 및 테스트가 제공되는 환경이라고 가정합니다. 기본 환경은 비활성 상태 캠페인을 보도록 허용하지 않습니다.

호스트를 인식하고 **[!UICONTROL 호스트]** 목록에 추가하려면 다음 조건을 충족해야 합니다.

* 호스트에 하나 이상의 [!DNL Target] 요청이 있어야 합니다.
* 호스트의 페이지에는 정확한 at.js 참조와 [!DNL Target] 요청 또는 자동 생성된 전역 [!DNL Target] 요청이 있어야 합니다.
* [!DNL Target] 요청이 있는 페이지는 브라우저에서 봐야 합니다.

페이지를 보면 호스트가 **[!UICONTROL 호스트]** 목록에 나열됩니다. 이렇게 하면 환경에서 호스트를 관리하고 미리 보고 시작할 활동 및 테스트를 수행할 수 있습니다. 여기에는 개인 개발 서버가 모두 포함됩니다.

호스트가 **[!UICONTROL 호스트]** 목록에 추가된 후에 인식되는지 확인하려면:

1. **[!UICONTROL 관리]** > **[!UICONTROL 호스트]**&#x200B;를 클릭합니다.

   ![호스트 메뉴](assets/hosts.png)

1. 호스트가 나열되지 않으면 브라우저를 새로 고치십시오.

   기본적으로 새로 인식된 호스트는 **[!UICONTROL 프로덕션]** 환경에 배치됩니다. **[!UICONTROL 프로덕션]** 환경은 이러한 호스트에서 비활성 활동을 볼 수 없기 때문에 가장 안전한 환경입니다.

1. 필요한 경우 **[!UICONTROL 이동]** 아이콘( ![이동 아이콘](/help/main/assets/icons/MoveTo.svg) )을 클릭하여 호스트를 **[!UICONTROL 개발]**, **[!UICONTROL 스테이징]** 또는 기타 환경으로 이동합니다.

1. **[!UICONTROL 호스트]** 목록을 정렬하려면 원하는 열 헤더(**[!UICONTROL 이름]**, **[!UICONTROL 환경]** 또는 **[!UICONTROL 마지막으로 요청한]**)를 클릭하여 목록을 오름차순 또는 내림차순으로 정렬하십시오.

1. **[!UICONTROL 호스트]** 목록을 검색하려면 **[!UICONTROL 호스트 검색]** 상자에 검색어를 입력하십시오.

1. **[!UICONTROL 호스트]** 목록에서 **[!UICONTROL 삭제]** 아이콘(![삭제 아이콘](/help/main/assets/icons/DeleteOutline.svg))을 클릭합니다.

1. **[!UICONTROL 삭제]**&#x200B;를 클릭하여 삭제를 확인합니다.

   >[!NOTE]
   >
   >호스트에서 [!DNL Target] 요청이 포함된 페이지로 이동하면 호스트가 다시 나열됩니다.

## 허용 목록 만들기 {#allowlist}

[!DNL Target]&#x200B;(으)로 요청을 보낼 권한이 있는 호스트(도메인)를 지정하는 허용 목록에 추가하다 0 [!DNL Target]요청을 생성하는 다른 모든 호스트는 주석 처리된 인증 오류 응답을 받게 됩니다.

기본적으로 [!DNL Target] 요청이 포함된 모든 호스트는 **[!UICONTROL 프로덕션]** 환경에서 [!DNL Target]에 등록되며 모든 활성 상태의 승인된 활동에 액세스할 수 있습니다. 이 방법을 원하지 않는 경우 허용 목록에 추가하다를 사용하여 [!DNL Target]을(를) 만들고 [!DNL Target] 콘텐츠를 수신할 수 있는 특정 호스트를 기록합니다. 모든 호스트는 **[!UICONTROL 호스트]** 목록에 계속 표시되며, 환경은 여전히 이러한 호스트를 그룹화하고 호스트에 활성 및 비활성 활동을 볼 수 있는지 여부와 같이 각 호스트에 다른 수준을 할당할 수 있습니다.

>[!IMPORTANT]
>
>**보안 모범 사례:** [!DNL Target]의 ubox 기능을 사용하면 이 허용 목록은 [리디렉터](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=ko){target=_blank}가 탐색할 수 있는 도메인 목록도 제어합니다. ubox가 구현의 일부인 경우 리디렉션이 필요한 도메인을 추가합니다. 허용 목록에 추가하다를 지정하지 않고 [!DNL Adobe]을(를) 지정하지 않으면 리디렉션 URL을 확인할 수 없습니다.
>
>허용 목록이 환경보다 우선합니다. 허용 목록에 추가하다 기능을 사용하기 전에 모든 호스트를 지우면 허용 목록에 추가하다에서 허용하는 호스트만 호스트 목록에 표시됩니다. 그런 다음 호스트를 원하는 환경으로 이동할 수 있습니다.

허용 목록에 추가하다를 만들려면:

1. **[!UICONTROL 호스트]** 목록에서 **[!UICONTROL 호스트 승인]**&#x200B;을 클릭합니다.

   ![호스트 메뉴](assets/host_create.png)

1. **[!UICONTROL 콘텐츠 게재에 대해 인증된 호스트 활성화]** 전환을 사용합니다.

1. **[!UICONTROL 호스트에 다음이 포함됨]** 상자에서 원하는 호스트를 추가합니다.

   여러 호스트가 각각 고유한 행에 나열될 수 있습니다.

   ![호스트 메뉴](assets/host_create_2.png)

1. [!DNL Target]개의 요청을 보낼 수 없는 {호스트(도메인)에 대한 차단 목록에 추가하다를 만들려면&#x200B;**[!UICONTROL 호스트에 3}개가 포함되지 않음 상자에서 원하는 호스트를 추가하십시오.[!DNL Target]]**

   여러 호스트가 각각 고유한 행에 나열될 수 있습니다.

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

승인되지 않은 호스트에서 [!DNL Target] 요청이 수행된 경우 호출이 `/* no display - unauthorized mbox host */`(으)로 응답합니다.

API 호출에서 `mboxHost`이(가) 전달되면 전달된 환경에 대해 전환이 기록됩니다. 환경이 전달되지 않으면 호출에 있는 호스트의 기본값이 **[!UICONTROL Production]**(으)로 설정됩니다.

>[!NOTE]
>
>**[!UICONTROL 인증된 호스트]** 목록은 [!DNL Target] 호스트와 기본 리디렉션 호스트 모두에 사용됩니다. [!DNL Adobe Target] JavaScript SDK(at.js) *및* ubox 기본 리디렉션 URL에 사용된 모든 도메인을 사용하도록 승인된 기존 도메인을 모두 추가합니다. 향후 새로운 유사한 도메인을 허용 목록에 추가하다에 추가합니다.


## 호스트 문제 해결 {#troubleshooting-hosts}

호스트에 문제가 발생하면 다음 문제 해결 팁을 시도하십시오.

* **호스트가 계정 목록에 표시되지 않습니다.**

  * 브라우저에서 **[!UICONTROL 호스트]** 페이지를 새로 고칩니다.
  * at.js 참조를 포함한 [!DNL Target] 요청이 올바른지 확인하십시오.
  * 호스트에서 [!DNL Target]개 요청 중 하나를 검색해 보십시오. 브라우저에서 호스트의 [!DNL Target] 요청이 렌더링되지 않았을 수 있습니다.

* **무작위 또는 알 수 없는 도메인이 호스트 목록에 나타납니다.**

  도메인에서 [!DNL Target]에 대한 요청이 있을 때, 즉 도메인이 at.js를 호출할 때 목록에 표시됩니다. 예를 들어, 누군가가 웹 페이지를 다른 서버에 복사하면 해당 도메인이 목록에 나타납니다. 스파이더 엔진, 언어 번역기 사이트 또는 로컬 디스크 드라이브의 도메인도 나타날 수 있습니다. 나열된 도메인이 팀에서 사용하는 도메인이 아니면 **[!UICONTROL 삭제]**&#x200B;를 클릭하여 제거하십시오.

* **[!DNL Target] 요청이 `/* no display - unauthorized mbox host */`을(를) 반환합니다.**

  이 응답은 권한이 없는 호스트에서 요청을 수행했음을 의미합니다. [허용 목록 만들기](#allowlist)를 참조하십시오.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
