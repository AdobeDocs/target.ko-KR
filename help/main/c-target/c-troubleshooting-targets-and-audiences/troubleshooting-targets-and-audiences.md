---
keywords: 문제 해결;자주 묻는 질문;FAQ;FAQ;타깃;대상자
description: Adobe [!DNL Target] 활동에 사용된 경험 타기팅 및 대상에 대한 FAQ를 봅니다.
title: 타겟 및 대상에 대한 질문과 대답은 어디에서 찾을 수 있습니까?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 20%
---
# Target 및 대상자 FAQ {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]의 경험 타기팅 및 대상에 대한 FAQ에 대한 답변을 찾아보세요.

>[!ENDSHADEBOX]

경험 타기팅 및 대상과 [!DNL Target]이(가) 이들을 타기팅하는 데 사용된 값을 평가하는 방법에 대해 자주 묻는 질문입니다.

## URL 및 값 평가 {#evaluate}

+++ [!DNL Target]은(는) 타깃팅에서 URL을 어떻게 평가합니까?

[!DNL Target]은(는) 활동을 만드는 동안 대상 URL 타깃팅을 사용하는지 아니면 대상을 만드는 동안 URL 타깃팅을 사용하는지에 따라 URL을 다르게 평가합니다.

다음 URL을 고려하십시오.

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

**대상 URL 타깃팅**

활동을 만드는 동안 대상 URL 타깃팅을 적용하려면 **[!UICONTROL 경험]** 페이지(3단계 안내 워크플로의 1단계)에서 **[!UICONTROL 구성]** 아이콘(![구성 아이콘](/help/main/assets/icons/Setting.svg))을 클릭하고 **[!UICONTROL 페이지 전달]**&#x200B;을 클릭한 다음 원하는 URL을 지정하십시오.

![페이지 배달 URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

대상자 URL 타겟팅이 정확한 URL 일치를 찾습니다. URL이 일치하면 [!DNL Target]에서 추가 논리를 고려하지 않습니다. 위의 URL에서 활동이 `www.example.com`에서 실행되도록 설정된 경우 대상 URL 타깃팅이 쿼리에 관계 없이 실행되므로 이 URL은 다음 URL과 일치합니다.

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

URL에 대한 대상 타기팅 외에 쿼리에 있을 수 있는 특정 값도 지정할 수 있습니다.

**[!UICONTROL 템플릿 규칙]**&#x200B;을 통해 추가된 대상자 URL 타겟팅 및 URL 타겟팅은 URL 타겟팅으로 평가됩니다(아래 URL 타겟팅 참조).

**URL 타깃팅**

대상을 만드는 동안 URL 타깃팅을 적용하려면 **[!UICONTROL 사이트 페이지]**&#x200B;를 드래그하여 **[!UICONTROL 대상 만들기]** 창에 놓고 **[!UICONTROL 사이트 페이지]**&#x200B;를 클릭하고 첫 번째 드롭다운 목록(**[!UICONTROL 현재 페이지]**, **[!UICONTROL 이전 페이지]** 또는 **[!UICONTROL 랜딩 페이지]**)에서 옵션을 선택한 다음 두 번째 드롭다운 목록에서 **[!UICONTROL URL]**&#x200B;을 선택하고 평가자를 지정한 다음 원하는 URL을 지정하십시오.

![사이트 페이지 > 현재 페이지 > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

URL 타겟팅은 URL을 규칙 세트로 변환하여 다음을 평가합니다.

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* 도메인 = `example.com`
* 경로 = `path1/path2/path3`
* 쿼리 = `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ 복잡한 URL 문자열을 만들 때 [!DNL Target]에서 전체 URL을 평가합니까?

URL 문자열에서 동일한 매개 변수 이름이 두 번 이상 사용되는 경우 HTTP는 첫 번째 매개 변수 이름을 고려하며 동일한 이름의 후속 매개 변수는 무시합니다.

예를 들어 다음 URL 문자열에서

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

`Category` 매개 변수의 첫 번째 인스턴스가 평가되고 두 번째 `Category` 매개 변수는 무시됩니다.

가장 좋은 방법은 아래와 같이 단일 카테고리와 연결된 여러 값을 갖는 것입니다.

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ [!DNL Target]은(는) 숫자를 나타내는 문자열을 어떻게 비교합니까?

숫자를 나타내는 문자열(부동 소수점 숫자도 지원됨)은 숫자로 비교됩니다. &quot;같음&quot;(equals) 표현식의 왼쪽 부분과 오른쪽 부분을 숫자로 구문 분석할 수 있는 경우 두 부분은 문자열이 아닌 숫자로서 비교됩니다.

예:

| 값 | 타깃팅 기준 | 결과 |
| --- | --- | --- |
| 1.0 | equals 1 | true |
| 1 | equalsIgnoreCase 1.0 | true |
| 1.230 | equals 1 | true |
| 1.500 | equals 1.5 | true |
| 1.200 | is less than 2 | true |
| 2 | is greater than 3.0 | false |
| 045 | equals 45 | true |

과학적 표기법으로 작성된 숫자는 항상 문자열로 비교됩니다. 예를 들어 &quot;4e-2&quot;는 &quot;4e-2&quot;와만 같습니다. *not*&#x200B;이(가) &quot;0.04&quot;와(과) 같습니다.

+++

## 대상자 및 프로필 {#audiences-profiles}

+++ 대상을 작성할 때 [!DNL Target] 라이브러리 아래의 사전 작성 대상이 다른 범주 아래에 표시되는 이유는 무엇입니까?

타깃 라이브러리 카테고리의 사전 빌드된 대상자는 이전 대상자로서, 다른 카테고리에 있습니다. 일례로, 이전 타깃 라이브러리 > 새 방문자 대상자에는 이에 대응하는 업데이트된 상대(방문자 프로필 > 새 방문자)가 있습니다.

가장 좋은 방법은 새 대상을 사용하는 것입니다. 새 대상의 성능이 향상되었기 때문입니다. 일부 고객은 [!DNL Target] 인터페이스에서 제거되지 않았으므로 미리 만들어진 기존 대상자를 사용하고 있을 수 있습니다.

+++

+++ [!DNL Target]의 동일한 대상, Adobe Audience Manager(AAM) 및 핵심 서비스의 대상 라이브러리에 대한 이름이 서로 다른 이유는 무엇입니까?

[!DNL Target]의 대상 이름이 고유합니다. 그러나 [!DNL AAM] 및 [!DNL Audience Library]에서는 여러 대상(서로 다른 폴더에 있는 경우)에 대해 동일한 이름을 사용할 수 있습니다. [!DNL Target]에 [!DNL AAM] 또는 [!DNL Audience Library] 대상에 해당하는 대상 이름이 있으면 [!DNL Target]에서 해당 이름에 &quot;#&lt;number>&quot;를 추가합니다.

예를 들어, &quot;PC 사용자&quot;([!DNL AAM]의) 및 &quot;PC 사용자 #1&quot;([!DNL Target]의) 대상이 표시될 수 있습니다.

+++

+++ 대상의 이름을 바꿀 수 없는 이유는 무엇입니까?

일부 [!DNL Target] 대상은 &quot;새 방문자&quot; 및 &quot;재방문자&quot;와 같이 미리 정의되어 있습니다. 이렇게 사전 정의된 대상은 사용자가 이름을 바꿀 수 없습니다.

+++

+++ 모든 프로필 매개 변수가 [!DNL Target] 사용자 인터페이스에 표시되지 않는 이유는 무엇입니까?

[!DNL Target]의 mbox 호출당 고유한 프로필 속성 제한은 50개입니다. 50개 이상의 프로필 특성을 [!DNL Target]에 전달해야 하는 경우 **[!UICONTROL 프로필 업데이트]** API 메서드를 사용하여 전달하십시오. 자세한 내용은 [프로필 업데이트](https://developers.adobetarget.com/api/#authentication-tokens)를 참조하세요.

+++

+++ API를 통해 만들어진 대상에 대한 변경 사항이 [!DNL Target] UI에 반영되지 않는 이유는 무엇입니까?

오퍼 및 프로필 스크립트와 달리 API에서 [!DNL Target Standard]을(를) 통해 만든 대상에 대한 변경 내용은 현재 [!DNL Target] UI에 다시 동기화되지 않습니다.

+++

## 경험 및 트래픽 {#experiences-traffic}

+++ 트래픽이 대상 간에 분할되는 방식을 어떻게 알 수 있습니까?

기본적으로 트래픽은 경험 간에 균등하게 분할됩니다. 하지만 각 경험에 대해 백분율 타겟을 지정할 수 있습니다. 이런 경우, 무작위 숫자가 생성되고 이 숫자를 사용하여 표시할 경험이 선택됩니다. 결과 백분율이 지정된 목표와 정확히 일치하지 않을 수 있지만, 트래픽이 많으면 경험이 목표 목표에 더 가깝게 분할됨을 의미합니다.

+++

+++ 사용자가 여러 개의 적절한 대상이 있는 여러 경험을 포함하는 활동에 적합한 경우 어느 경험이 표시됩니까?

사용자는 활동의 **[!UICONTROL Target]** 페이지에 표시되는 첫 번째 경험/대상을 사용할 수 있습니다.

예를 들어 경험/대상이 창을 경험 A로, iOS을 경험 B로, 캘리포니아를 경험 C로 나열한다고 가정해 보겠습니다. Windows 장치를 사용하는 캘리포니아 출신의 사용자는 경험 A(Windows 대상자)와 경험 C(캘리포니아 대상자) 모두에 대한 자격이 있습니다. 이 사용자는 **[!UICONTROL Target]** 페이지의 경험 C 위에 있는 목록에 표시되므로 경험 A가 표시됩니다.

+++

+++ 방문자에게 표시되지 않아야 하는 AP 활동에 대한 경험이 방문자에게 표시되는 이유는 무엇입니까?

자동화된 개인화 활동은 세션당 한 번씩 평가됩니다. 특정 경험에 적합한 활성 세션이 있고 그 후에 새 오퍼가 이 경험에 추가된 경우 사용자는 이전에 표시된 오퍼와 함께 새 콘텐츠를 볼 수 있습니다. 이전에 해당 경험에 대한 자격이 있던 사용자는 세션 기간 동안 계속 표시됩니다. 모든 단일 페이지 방문 시 이를 평가하려면 경험 타기팅(XT) 활동 유형으로 변경하십시오.

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
