---
keywords: 타깃팅;a4t;지역;지리 기반의 타깃팅;지리 기반의 타깃팅 정확도;국가;주/시/도;도시;우편 번호;dma;이동통신사;도시 코드;지역 코드;국가 코드;대도시 코드;프로필 스크립트;지리 기반의 타깃팅 프로필 스크립트;지리 기반의 타깃팅 모바일
description: 지리적 위치에 따라 사용자를 타깃팅하기 위해 [!DNL Adobe Target]에서 대상을 만드는 방법을 알아봅니다.
title: 위치에 따라 방문자를 타깃팅할 수 있습니까?
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1106'
ht-degree: 21%
---
# 지역 {#geo}

>[!BEGINSHADEBOX]

**이 페이지에서:** 지리적 위치에 따라 대상의 사용자를 타깃팅하는 방법, 정확한 지역 타깃팅의 방법, 프로필 스크립트 및 토큰의 지역 정보를 사용하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

지리적 위치 매개 변수는 방문자의 지리적 위치를 기반으로 하는 활동과 경험을 타깃팅합니다. 방문자는 국가, 시/도, 도시, 우편 번호, 위도, 경도, DMA 또는 이동통신사를 기반으로 포함하거나 제외할 수 있습니다. 이 데이터는 각 [!DNL Target] 요청과 함께 전송되며 방문자의 IP 주소를 기반으로 합니다. 이러한 매개 변수는 다른 타깃팅 값과 마찬가지로 선택됩니다.

## 지리 기반의 타깃팅으로 대상 만들기 {#create}

활동에 액세스하는 위치에 따라 방문자를 포함하거나 제외할 대상을 만듭니다.

1. [!DNL Target] 인터페이스에서 **[!UICONTROL 대상]** > **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.

1. 대상자의 이름을 지정하고 선택적 설명을 추가합니다.

1. **[!UICONTROL 지역]**&#x200B;을(를) 대상 빌더 창으로 끌어다 놓습니다.

1. **[!UICONTROL 선택]**&#x200B;을 클릭한 후, 다음 선택 사항 중 하나를 선택합니다.

   * **[!UICONTROL 국가/지역]**
   * **[!UICONTROL 상태]**
   * **[!UICONTROL 구/군/시]**
   * **[!UICONTROL 우편 번호]**
   * **[!UICONTROL 경도]**
   * **[!UICONTROL 위도]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL 이동통신사]**

1. 연산자와 적절한 값을 지정합니다.

1. (선택 사항) 대상에 대한 추가 규칙을 설정합니다.

1. **[!UICONTROL 완료를 클릭합니다]**.

다음 그림은 44° 이상의 위도와 22° 이하의 경도에서 활동에 액세스하는 사용자를 타깃팅하는 대상을 보여줍니다.

![target_geo 이미지](assets/target_geo.png)

### 지역 정보 결정 방법 {#geo-determined}

방문자의 지역 정보는 [!DNL Target] 위치 요청(mbox 요청)의 원래 IP 주소에서 결정됩니다. IP-to-geo 해결은 새 세션의 첫 번째 호출에 대해 수행됩니다. 즉, 세션 중에 방문자의 IP 주소가 변경되면 지역 정보는 여전히 첫 번째 호출의 IP 주소를 기반으로 합니다.

**[!UICONTROL 이동통신사]**&#x200B;의 경우 [!DNL Target]은(는) IP 주소 등록 데이터(IP 주소 블록을 소유하는 사용자)를 사용하여 [모바일 국가 코드(MCC) 및 모바일 네트워크 코드(MNC)](https://www.mcc-mnc.com)를 사용하는 적절한 이동통신사를 결정합니다.

## 정확도 {#accuracy}

지역 타깃팅의 정확성은 다음 몇 가지 요인에 따라 다릅니다.

* WiFi 연결은 셀룰러 네트워크(무선 통신망)보다 더 정확합니다. 셀 타워 기반 네트워크 연결은 유선 또는 WiFi 연결보다 정확도가 떨어질 수 있습니다.
* 방문자가 셀룰러 데이터 연결을 사용하는 경우 지역 조회의 정확도에는 위치, [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester)를 사용하는 공급자의 데이터 관계 및 기타 요인의 영향을 받을 수 있습니다.
* 방문자의 IP 주소는 방문자의 실제 위치와 동일하지 않을 수 있는 방문자의 ISP 위치에 매핑될 수 있습니다.

일부 모바일 지리적 위치 문제는 [지리적 위치 API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)를 사용하여 해결할 수 있습니다.

다음 표는 유선 또는 WiFi 인터넷 연결을 위한 [DigitalEnvoy](https://www.digitalelement.com/solutions/)의 IP 기반 지리 정보의 정확도를 보여줍니다. 글로벌 정확도는 국가 수준에서 99.9% 이상, 도시 수준에서 최대 97%이다. 정확도 정보는 셀 타워 기반 네트워크에 적용되지 않습니다.

| 국가 | 주/도 | 구/군/시 | 지역 |
|--- |--- |--- |--- |
| 미국 | 99.99% | 96% | 94% |
| 캐나다 | 99.99% | 96% | 94% |
| 유럽 | 99.99% |  |  |
| 영국 | 99.99% |  | 87% |
| 독일 | 99.99% | 95% | 93% |
| 스칸디나비아 | 99% | 90% 초반 | 80% 중반 |
| 스페인 | 99.99% | 90% 내외 | 90% 중반부터 후반 |
| 아시아 | 99% | 90% 중반 | 90% 초반 |
| 일본 | 99.99% | 90% 중반 | 90% 초반 |
| 오스트레일리아 | 99.99% | 94% | 91% |

## 프로필 스크립트 및 토큰의 지역 정보 사용 {#profile-scripts-tokens}

지역 정보는 프로필 스크립트에서 사용할 수 있으며, `profile.geolocation` 값은 오퍼, 플러그인 및 기타 위치에서 토큰으로 바로 사용할 수 있습니다.

| 값 | 프로필 스크립트 | 토큰 |
| --- | --- | --- |
| 국가 | `profile.geolocation.country` | `${profile.geolocation.country}` |
| 주/도 | `profile.geolocation.state` | `${profile.geolocation.state}` |
| 구/군/시 | `profile.geolocation.city` | `${profile.geolocation.city}` |
| 우편번호 | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| DMA | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| 도메인 이름 | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| ISP 이름 | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| 연결 속도 | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| 이동통신사 | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| 위도 | | `${profile.geolocation.latitude}` |
| 경도 | | `${profile.geolocation.longitude}` |

예를 들어 &quot;From North America&quot;라는 대상 표현식은 다음 코드로 작성할 수 있습니다.

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## 지역 타깃팅 FAQ {#faq}

지리 기반의 타깃팅에 대해서는 다음 질문이 자주 표시됩니다.

+++ 위도와 경도를 어떻게 지정합니까?

* 위도 및 경도 값은 도 단위의 숫자 값이어야 합니다.
* 위도 및 경도 값은 소수점 5자리까지 최대 정밀도를 가질 수 있습니다.
* 위도 값은 -90 ~ 90 범위여야 합니다.
* 경도 값은 -180 ~ 180 범위여야 합니다.

+++

+++ 모바일 장치에서 지리 기반의 타깃팅은 어떻게 작동합니까?

대부분의 모바일 장치 사용자는 WiFi를 통해 콘텐츠에 액세스합니다. 즉, [!DNL Target]의 IP 기반 지리 기반의 타깃팅이 데스크톱만큼 정확합니다. 방문자의 IP 주소가 신호가 들어오는 타워를 기반으로 하기 때문에 셀 타워 기반 연결은 정확도가 떨어질 수 있습니다. 일부 모바일 지리적 위치 문제는 [지리적 위치 API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)를 사용하여 해결할 수 있습니다.

+++

+++ 지리 기능은 AOL에서 온 방문자를 어떻게 처리합니까?

AOL이 트래픽을 프록싱하는 방식으로 인해 [!DNL Target]은(는) 국가 수준에서만 이를 타깃팅할 수 있습니다. 예를 들어 프랑스를 대상으로 한 캠페인이 프랑스에서 AOL 사용자를 성공적으로 타겟팅했습니다. 그러나 Paris를 대상으로 한 캠페인이 Paris의 AOL 사용자를 성공적으로 타깃팅하지 못합니다. AOL 사용자를 특별히 타겟팅하려면 지역 필드를 &quot;aol&quot;로 설정합니다. 예를 들어, 두 가지 타겟팅 조건을 지정하여 미국 AOL 사용자를 타겟팅할 수 있습니다. 국가는 &quot;미국&quot;과 정확히 일치하고 지역은 &quot;aol&quot;과 정확히 일치합니다.

+++

+++ 지리 기반의 타깃팅에서 제공하는 위치 단위는 무엇입니까?

* 국가 - 글로벌
* 주/도/지역 - 글로벌
* 구/군/시 - 글로벌
* 우편번호 - 미국, 독일, 캐나다
* DMA/ITV(영국) - 미국, 영국
* 이동통신사 - 글로벌

+++

+++ 방문자가 다른 위치에서 온 것처럼 활동을 테스트할 수 있는 방법은 무엇입니까?

* **at.js 1.*x***: `mboxOverride.browserIp` URL 매개 변수를 사용하여 다른 위치의 IP 주소로 IP 주소를 재정의합니다. 예를 들어 회사가 영국에 있지만 글로벌 캠페인 타겟이 뉴질랜드의 오클랜드에 있는 방문자인 경우, `60.234.0.39`이(가) 오클랜드의 IP 주소라고 가정하고 다음과 같은 스타일의 URL을 사용하십시오.

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  활동을 테스트하기 전에 쿠키를 지웁니다.

  >[!NOTE]
  >
  >`mboxOverride.browserIp`은(는) at.js 1.*x*&#x200B;에서만 지원됩니다. 이 기능은 at.js 2.*x*&#x200B;에서 지원되지 않습니다.

* **at.js 2.*x***: IP 주소를 at.js 2.*x*(으)로 재정의하려면 브라우저 확장/플러그인(예: Chrome 또는 Firefox용 X-Forwarded-For Header)을 설치하십시오. 이 확장은 페이지 요청에 x-forwarded-for 헤더를 전달합니다.

+++

+++ 푸에르토리코와 홍콩과 같은 지역은 지리 기반의 타깃팅 구조에 어떻게 매핑됩니까?

푸에르토리코, 홍콩 및 기타 지역은 &quot;국가&quot; 값으로 취급됩니다.

+++

+++ 활동이 지리적 위치 타기팅 기능으로 타기팅될 때 [!DNL Target]에서 우편번호 등의 정보를 캡처(및 저장)합니까?

아니요. [!DNL Target]은(는) 세션 중에만 지역 데이터를 사용한 다음 데이터를 삭제합니다.

+++

## 교육 비디오 {#training-video}

+++ 대상자 만들기

이 비디오에는 대상 카테고리 사용에 대한 정보가 포함되어 있습니다.

* 대상자 만들기
* 대상 카테고리 정의

>[!VIDEO](https://video.tv.adobe.com/v/3507775?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}
