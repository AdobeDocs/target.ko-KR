---
keywords: 변수;프로필;매개 변수;내장 프로필;메서드;URL 변수;지역 프로필;타사 프로필;mbox 변수;캠페인 변수;고객 속성
description: Adobe Target의 프로필 스크립트에 유용한 다양한 프로필, 변수 및 매개 변수 목록을 봅니다.
title: '[!DNL Target]에서 사용할 프로필, 변수 및 매개 변수는 무엇입니까?'
feature: Audiences
role: User, Developer
level: Experienced
exl-id: 96ef9a56-fe76-428e-a164-c01829fdf45d
TQID: https://experienceleague.adobe.com/YMF4eXnu758kloK--c2mBzP-rwLBNRO2jLoV6s-P5JM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 42%
---
# 프로필 및 변수 용어집 {#profile-variable-glossary}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]의 프로필 스크립트에 유용한 기본 제공 프로필, 변수 및 매개 변수를 찾으십시오.

>[!ENDSHADEBOX]

이 페이지에는 프로필 스크립트에 유용한 프로필, 변수 및 매개 변수가 나열됩니다.

## 내장 프로필 {#built-in-profiles}

### 사용자 프로필 {#user-profiles}

| 프로필 | 참고 |
|--- |--- |
| user.activeActivities<br>user.activeCampaigns | 사용자가 현재 세션에서 캠페인/활동과 상호 작용하지 않더라도 사용자가 참여하는 모든 캠페인/활동에 대한 캠페인 ID를 반환합니다. |
| user.pcId |  |
| user.sessionId |  |
| user.categoryAffinity |  |
| user.categoryAffinities | 방문자가 채운 관심 사항의 배열을 반환합니다. |
| user.isFirstSession |  |
| user.isNewSession |  |
| user.daysSinceLastVisit |  |
| user.browser | 사용자 에이전트 |
| user.browserType | 브라우저 유형(예: safari, chrome 등)을 반환합니다. |
| user.parameter | 프로필 스크립트에서 만든 지속적 프로필 속성입니다. 또한 지리적 위치, 방문 수 등과 같은 &quot;시스템&quot; 프로필을 참조합니다. |

### 요청 헤더 프로필 {#header-profiles}

| 프로필 | 참고 |
|--- |--- |
| user.header | mbox 요청 헤더 데이터의 모든 `user.header` 프로필이 기본 제공됩니다. |
| user.header(&#39;x-forwarded-for&#39;) | 방문자가 켜져 있는 네트워크 연결의 공개 IP 주소입니다.<br>이 주소는 여러 가지 방법으로 가져올 수 있습니다(예: [whatismyip.com](https://www.whatismyip.com/)). IP 주소가 NAT 주소(내부 주소)가 아닙니다(10., 192.168. 또는 172.<br>참고: user.header(&#39;x-cluster-client-ip&#39;)는 사용되지 않습니다. |
| user.header(&#39;host&#39;) | 웹 사이트 호스트 이름 |
| user.header(&#39;cookie&#39;) | 방문자 쿠키 데이터 |
| user.header(&#39;user-agent&#39;) | 방문자 브라우저 사용자-에이전트 |
| user.header(&#39;accept-language&#39;) | 방문자 언어 |
| user.header(&#39;accept-encoding&#39;) | 방문자 문자 인코딩 |
| user.header(&#39;accept&#39;) | 방문자 언어 및 문자 인코딩 |
| user.header(&#39;connection&#39;) | 서버 연결. 예: keep-live |
| user.header(&#39;referrer&#39;) | 방문자 현재 페이지의 웹 사이트 URL. Internet Explorer에 대해 작동하지 않습니다. |

### 메서드 {#methods}

| 메서드 | 참고 |
|--- |--- |
| user.getLocal(&#39;param_name&#39;); | `user.setLocal`을(를) 사용하여 설정된 값을 검색합니다. |
| user.setLocal(&#39;param_name&#39;,&#39;value&#39;) | 프로필 스크립트 내에 지속 프로필 값을 만듭니다. 이러한 값은 프로필 스크립트처럼 유지되지만 설정된 스크립트 내에서만 액세스할 수 있습니다. |
| user.get(&#39;param_name&#39;) |  |
| profile.get(&#39;param_name&#39;) | 프로필 스크립트에 사용할 프로필 매개 변수를 가져오는 올바른 방법은 profile.get(&#39;param_name&#39;) 메서드입니다. |
| profile.param(&#39;param_name&#39;); |  |
| profile.parameter(&#39;parameter_name&#39;); | profile.  prefix로 인해 영구적으로 지정되는 Mbox 매개 변수입니다. |

### 기타 프로필 {#other-profiles}

| 프로필 | 참고 |
|--- |--- |
| profile.browserTime | 방문자의 로컬 브라우저 시간. 시스템 시간의 경우 프로필 스크립트에서 새로운 날짜 개체를 만듭니다. |
| profile.averageDaysBetweenVisits |  |
| profile.sessionCount |  |
| profile.mobile.isTablet | 방문자 장치는 태블릿입니다.<P>**참고**: 이 프로필은 더 이상 사용되지 않는 레거시 브라우저인 iPad 대상 범주를 대체합니다. 자세한 내용은 [브라우저](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts)를 참조하십시오. |
| profile.mobile.isMobilePhone | 방문자 장치는 휴대폰입니다.<P>**참고**: 이 프로필은 더 이상 사용되지 않는 레거시 브라우저인 iPhone 대상 범주를 대체합니다. 자세한 내용은 [브라우저](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts)를 참조하십시오. |
| parameter= | mbox와 함께 제공되는 (일반적으로 이름/값 쌍으로) 추가 값에 대한 일반 용어입니다. `profile.parameter`나 `user.parameter`로 설정되지 않는 한, 지속적이지 않습니다. |

## URL 변수 {#url-variables}

| `landing` | `referrer` | `page` |
|---|---|---|
| `landing.url` | `referrer.url` | `page.url` |
| `landing.domain` | `referrer.domain` | `page.domain` |
| `landing.protocol` | `referrer.protocol` | `page.protocol` |
| `landing.param` | `referrer.param` | `page.param` |
| `landing.query` | `referrer.query` | `page.query` |

## 지역 및 모바일 통신사 프로필 {#geo-profiles}

다음 프로필을 사용할 수 있습니다. 자세한 내용은 [지역](/help/main/c-target/c-audiences/c-target-rules/geo.md#profile-scripts-tokens)을 참조하십시오.

* `profile.geolocation.country`
* `profile.geolocation.state`
* `profile.geolocation.city`
* `profile.geolocation.zip`
* `profile.geolocation.dma`
* `profile.geolocation.domainName`
* `profile.geolocation.ispName`
* `profile.geolocation.connectionSpeed`
* `profile.geolocation.mobileCarrier`
* `profile.geolocation.latitude`
* `profile.geolocation.longitude`

## Mbox 변수 {#mbox-variables}

| 변수 | 참고 |
|--- |--- |
| `mbox.name` |  |
| mbox.param(&#39;param_name&#39;) |  |
| 모든 요청을 통해 자동 전달된 매개 변수:<ul><li>mbox.param(&#39;browserHeight&#39;)</li><li>mbox.param(&#39;browserTimeOffset&#39;)</li><li>mbox.param(&#39;browserWidth&#39;)</li><li>mbox.param(&#39;colorDepth&#39;)</li><li>mbox.param(&#39;mboxXDomain&#39;)</li><li>mbox.param(&#39;mboxTime&#39;)</li><li>mbox.param(&#39;screenHeight&#39;)</li><li>mbox.param(&#39;screenWidth&#39;)</li></ul> |  |
| 주문 mbox를 통해 전달된 매개 변수:<ul><li>mbox.param(&#39;orderId&#39;)</li><li>mbox.param(&#39;orderTotal&#39;)</li><li>mbox.param(&#39;productPurchasedId&#39;)</li></ul> |  |
| mbox3rdPartyId | 고객 ID를 Target의 mboxPCID와 동기화하는 mbox 매개 변수입니다. 고객 ID는 CRM ID, 멤버십 ID 등과 같이 회사에서 방문자를 추적하는 데 사용하는 ID입니다. 그런 다음 이 ID를 사용하여 프로필 API 및 [고객 특성](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=ko){target=_blank}을 통해 정보를 추가할 수 있습니다. |
| mboxPageValue | 각 mbox 호출에서 페이지는 값을 지정받습니다. |
| mboxDebug | 디버그 정보로만 사용됩니다. at.js가 이 정보를 찾는 페이지 URL에 추가됩니다. |
| mboxOverride.browserIp | 다른 위치에서 어떻게 보이는지 테스트하기 위해 실제 위치가 아닌 다른 지역을 설정합니다. 아래 참고 사항을 참조하십시오. |

>[!NOTE]
>
>`mboxOverride` 매개 변수는 프로덕션 환경이 아닌 활동을 테스트할 때만 사용해야 합니다. `mboxOverride` 매개 변수를 사용하면 [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md)(A4T)을 사용할 때 불일치가 보고될 수 있습니다. 활동을 라이브 환경에 푸시하기 전에 활동이 예상대로 작동하는지 확인하려면 테스트할 때 [활동 QA 모드](/help/main/c-activities/c-activity-qa/activity-qa.md)를 사용하십시오.

## 고객 속성 {#customer-attributes}

고객 속성이 `crs.get('<Datasource Name>.<Attribute name>')`.

이러한 속성이 프로필 스크립트에서 토큰으로 사용되거나 프로필 스크립트가 없어도 오퍼에서 직접 토큰으로 사용될 수도 있습니다. 토큰은 `${crs.datasourceName.attributeName}` 형식이어야 합니다. `datasourceName`의 공백은 API 호출에서 제거됩니다.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-variables-profiles-parameters-methods.md}}
