---
keywords: Real-Time Customer Data Platform;rtcdp;개인화;aep 대상자;adobe experience platform 대상자;프로필 속성
description: '[!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP) 통합을 사용하여 더 풍부한 고객 데이터와 보다 효과적인 개인화를 제공하는 방법에 대해 알아봅니다.'
title: '[!DNL Target]을(를) [!DNL Real-Time Customer Data Platform]과(와) 통합하려면 어떻게 해야 합니까?'
feature: Integrations
role: User, Admin, Developer
level: Intermediate
exl-id: 1c066b62-91a2-4b8c-807a-3cc56fca7778
TQID: https://experienceleague.adobe.com/0Zw98ulFxHFH-PdV8tmocpOXYCKR2ciKtqFKwD44iiM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1240'
ht-degree: 65%
---
# [!DNL Real-Time Customer Data Platform]과 통합

[!DNL Adobe Experience Platform] 플랫폼을 기반으로 구축된 [!DNL Real-Time Customer Data Platform] (RTCDP)은 기업이 여러 엔터프라이즈 소스의 알려진 데이터와 익명 데이터를 통합할 수 있도록 지원합니다. RTCDP를 통해 모든 채널 및 디바이스에서 실시간으로 개인화된 고객 경험을 제공하는 데 사용할 수 있는 고객 프로필을 만들 수 있습니다.

RTCDP에 대한 자세한 내용은 [Real-Time Customer Data Platform 개요](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=ko){target=_blank}를 참조하십시오.

>[!NOTE]
>
>이 문서에서는 [!DNL Target]/RTCDP 통합에 중점을 둡니다. 2026년 8월부터 Experience Platform 대상 카탈로그의 기본 **[!UICONTROL Adobe Target]** 대상은 Real-Time CDP이 없는 [!DNL Adobe Journey Optimizer]을(를) 가진 조직에서도 사용할 수 있습니다. 각 권한 유형에 사용할 수 있는 기능에 대한 자세한 내용은 *Adobe Target 연결* 안내서의 [권한](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=ko#entitlement){target=_blank}을 참조하십시오.

## 주요 기능

주요 기능은 다음과 같습니다.

* 에지에서 Real-Time CDP/[!DNL Adobe Experience Platform]과 직접 [!DNL Target] 통합 ([!DNL Audience Core services] - AAM에 대한 종속성 제거)
* 거버넌스 및 정책 시행이 포함된 [!UICONTROL Target Edge 대상 카드]
* Real-time CDP 세그먼트 및 공유 프로필 속성

## 구현 시나리오

다음 섹션에서는 다양한 구현 방법을 사용할 때 사용할 수 있는 개인화 사용 사례 유형(다음 세션 또는 동일 페이지)이 표시됩니다.

### at.js 구현

| 솔루션 | 사용 사례 활성화 |
| --- | --- |
| <ul><li>[!DNL Adobe Audience Manager] (AAM) 및 [!DNL Target]</li><li>[!DNL RTCDP] (Premium 또는 Ultimate) 및 [!DNL Target]</li><li>[!DNL RTCDP] (모든 SKU), [!DNL AAM] 및 [!DNL Target]</li></ul> | 다음 세션 개인화 |

### [!DNL Adobe Experience Platform Web SDK] 또는 [!DNL Experience Platform Server-Side API] 구현

| 솔루션 | 사용 사례 활성화 |
| --- | --- |
| <ul><li>[!DNL RTCDP] (모든 SKU) 및 [!DNL Target]</li></ul> | <ul><li>다음 세션 개인화</li><li>에지를 통한 동일 페이지 개인화</li><li>세그먼트 공유 시 적용되는 거버넌스</li></ul> |
| <ul><li>[!DNL RTCDP] (모든 SKU), [!DNL AAM] 및 [!DNL Target]</li></ul> | <ul><li>다음 세션 개인화</li><ul><li>[!DNL AAM] 세그먼트</li><li>[!DNL AAM]을 통한 서드파티 세그먼트</li></ul><li>에지를 통한 동일 페이지 개인화</li><ul><li>[!DNL RTCDP] 세그먼트</li><li>세그먼트 공유 시 적용되는 거버넌스</li></ul> |

### [!UICONTROL at.js]와(과) [!DNL Platform Web SDK] 구현의 혼합

| 솔루션 | 사용 사례 활성화 |
| --- | --- |
| <ul><li>[!DNL RTCDP] (모든 SKU) 및 [!DNL Target]</li></ul> | <ul><li>다음 세션 개인화<ul><li>[!UICONTROL at.js]가 있는 모든 페이지의 경우</li></ul></li><li>동일 페이지 개인화<ul><li>[!DNL Platform Web SDK]가 포함된 모든 페이지의 경우</li></ul></li></ul> |
| <ul><li>[!DNL RTCDP] (모든 SKU), [!DNL AAM] 및 [!DNL Target]</li></ul> | <ul><li>다음 세션 개인화</li><ul><li>[!UICONTROL at.js]가 있는 모든 페이지의 경우</li><li>[!DNL AAM] 세그먼트</li><li>[!DNL AAM]을 통한 서드파티 세그먼트</li></ul> |

## 세그먼트 평가 시간

다음 테이블에서는 다양한 구현 시나리오에서 발생하는 이벤트에 대한 세그먼트 평가 시간이 표시됩니다.

| 시나리오 | 에지 세그먼트 (밀리초 평가) | 스트리밍 세그먼트 (분 평가) | 배치 세그먼트 평가 |
| --- | --- | --- | --- |
| DNL [!DNL Adobe Experience Platform] SDK의 이벤트/데이터 | 예 | 예 | 해당 사항 없음 |
| [!UICONTROL at.js]의 이벤트 | 아니오 | 예 | 해당 사항 없음 |
| [!DNL Target Mobile] SDK 이벤트 | 아니오 | 예 | 해당 사항 없음 |
| 배치 업로드 이벤트 | 아니요 | 아니오 | 예 |
| 오프라인 데이터 이벤트 (스트림) | 아니오 | 예 | 예 |

## [!DNL Adobe Experience Platform]의 대상자 사용 {#aep}

[!DNL Adobe Experience Platform]에서 생성된 [대상자](/help/main/c-target/c-audiences/audiences.md)를 사용하면 더 풍부한 고객 데이터를 제공하여 보다 효과적인 개인화를 실현할 수 있습니다. [!DNL Adobe Experience Platform]을(를) 기반으로 구축된 [Real-Time Customer Data Platform](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=ko){target=_blank}(RTCDP)은 기업이 여러 엔터프라이즈 소스에서 알려진 데이터와 익명의 데이터를 통합하는 데 도움이 됩니다. 이 프로세스를 통해 모든 채널 및 디바이스에서 실시간으로 개인화된 고객 경험을 제공하는 데 사용할 수 있는 고객 프로필을 만들 수 있습니다.

[!DNL Target]을 [!DNL Real-Time Customer Data Platform]에 연결하면 고객은 웹 개인화를 강화할 수 있습니다. 이 통합을 통해 이전에는 [!DNL Target]에서 액세스할 수 없었던 새로운 세그먼트의 잠금을 해제하여 고객의 웹 방문 첫 페이지에서 실시간 밀리초 개인화를 활성화할 수 있습니다. [!DNL Adobe Experience Platform]에서 생성된 대상자 및 프로필 속성을 사용하면 사용 가능한 데이터 포인트를 확장하여 보다 풍부한 개인화를 수행할 수 있습니다.

이 통합을 통해 Real-Time CDP의 주요 사용 사례를 활용할 수 있습니다.

* 동일 페이지 / 다음 히트 개인화
* 최초 / 알 수 없는 사용자 개인화

## [!DNL Target]과 Real-Time CDP 프로필 속성 공유 {#rtcdp-profile-attributes}

Real-Time CDP 프로필 속성을 [!DNL Target]과 공유하여 HTML 오퍼 및 [JSON 오퍼](/help/main/c-experiences/c-manage-content/create-json-offer.md)에 사용할 수 있습니다.

### Real-Time CDP 프로필 속성 기능의 제한 사항 및 고려 사항 {#limitations}

다음 사항을 고려하십시오.

* 주어진 오퍼 내의 특성은 동일한 [!UICONTROL Experience Platform] 샌드박스의 특성이어야 합니다. 즉, 오퍼에는 다른 [!UICONTROL Experience Platform] 샌드박스의 특성을 포함할 수 없습니다.
* 지정된 오퍼 내의 특성은 다른 소스, 즉 [!DNL Target] 프로필 및 [!UICONTROL Experience Platform] 프로필에서 가져올 수 있습니다. 즉, [!DNL Target] 또는 [!UICONTROL Experience Platform] 프로필에서 가져온 특성을 결합할 수 있습니다.
* 오퍼를 정의할 때 [!UICONTROL Real-Time CDP 프로필 특성] 특성에 명시적 값이 없는 경우 기본값을 할당할 수 있습니다. 예를 들어 개인화 서비스에서 사용 중인 속성을 동의 또는 거버넌스 정책이 차단하는 경우 기본값을 대신 사용할 수 있습니다.
* [!DNL Target]은(는) 오퍼에 사용할 [!DNL Adobe Experience Platform] 프로필 특성에 대해 &quot;문자열&quot; 데이터 형식만 지원합니다. &quot;Map&quot; 및 &quot;Array&quot; 유형 속성은 아직 지원되지 않습니다.

### JSON 샘플 사용 사례

온라인 마케터라면 AEP/통합 프로필이 [!DNL Target]과 속성 값을 공유하여 실시간 개인화를 제공하기를 원할 수 있습니다. [!UICONTROL Real-Time CDP 프로필 특성]을(를) 사용하면 토큰 바꾸기를 사용하여 [!DNL Target] 오퍼에 [!UICONTROL Experience Platform] 특성 값을 표시할 수 있습니다. 예를 들어 `${aep.profile.favoriteColor}`을(를) 사용하여 고객이 선호하는 색상에 따라 개인화하거나 `${aep.loyalty.tier}` 및 `${aep.loyalty.points}` 토큰을 사용하여 고객의 로열티 등급 및 로열티 포인트 값에 따라 개인화할 수 있습니다.

AEP/통합 프로필 속성을 [!DNL Target]과 공유하기 위한 JSON 오퍼를 만들려면 다음 작업을 수행하십시오.

1. [JSON 오퍼를 만드는 중](/help/main/c-experiences/c-manage-content/create-json-offer.md), **[!UICONTROL 소스 선택]** 목록에서 **[!UICONTROL Adobe Experience Platform]**&#x200B;을(를) 선택하십시오.
1. **[!UICONTROL 프로필 샌드박스 이름 선택]** 목록에서 원하는 샌드박스를 선택합니다.
1. **[!UICONTROL 프로필 특성 선택]** 목록에서 원하는 특성을 선택합니다.
1. (선택 사항) **[!UICONTROL 기본 값 삽입]** 목록에서 원하는 값을 선택합니다.
1. **[!UICONTROL 추가]**&#x200B;를 클릭합니다.

다음 그림은 두 개의 프로필 속성(`loyalty.tier` 및 `loyalty.points`)이 JSON 오퍼에 추가되었음을 보여 줍니다.

![offer-json-aep-shared-attribute image](/help/main/c-experiences/c-manage-content/assets/offer-json-aep-shared-attribute.png)

## 추가 정보 링크

자세한 내용은 다음 주제를 참조하십시오.

* *Adobe Experience Platform 릴리스 노트*&#x200B;의 [대상 릴리스 노트](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=ko#destinations){target=_blank}
* *대상 개요* 안내서에서 [동일 페이지 및 다음 페이지 개인화에 대한 개인화 대상을 구성](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=ko){target=_blank}합니다.
* *대상 개요* 안내서의 [Adobe Target 연결](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=ko){target=_blank}
* *대상 개요* 안내서의 [특성 매핑](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-profile-request-destinations.html?lang=ko#map-attributes){target=_blank}.
* *대상 개요* 안내서의 [Edge 개인화 대상에 대해 대상을 활성화](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-edge-personalization-destinations.html?lang=ko){target=_blank}.
* *대상 개요* 안내서의 &quot;자주 묻는 질문&quot;에서  [!DNL Adobe Target] 및 사용자 지정 Personalization 대상[&#128279;](https://experienceleague.adobe.com/docs/experience-platform/destinations/destinations-faq.html?lang=ko#same-next-page-personalization){target=_blank}을(를) 통한 같은 페이지 및 다음 페이지 개인화

## 비디오 및 블로그 게시물 {#videos-blogs}

Target 및 RTCDP를 통한 향상된 개인화에 대한 자세한 내용은 다음 비디오 및 블로그 게시물을 참조하십시오.

### 비디오: Real-Time CDP 및 [!DNL Adobe Target]을 사용하여 다음 히트 개인화{#RTCDP}

[!DNL Real-Time Customer Data Platform] 및 [!DNL Adobe Target]을 사용하여 다음 히트를 개인화하는 방법을 알아보십시오. [!DNL Real-Time CDP]의 [!DNL Adobe Target] 대상을 통해 [!DNL Adobe Target]의 [!DNL Experience Platform] 세그먼트를 사용하여 거버넌스 및 개인정보 보호 지원 기능을 제공받으며 동일 페이지 개인화 및 다음 페이지 개인화를 수행할 수 있습니다.

자세한 내용은 *Platform 튜토리얼* 안내서에서 [Real-Time CDP 및 Adobe Target을 사용한 다음 히트 개인화](https://experienceleague.adobe.com/docs/platform-learn/tutorials/experience-cloud/next-hit-personalization.html?lang=ko){target=_blank}를 참조하십시오.

>[!VIDEO](https://video.tv.adobe.com/v/342980?captions=kor&quality=12&learn=on)

### 비디오: [!DNL Real-Time Customer Data Platform]에서 [!DNL Adobe Target] 대상 구성하기

[!DNL Real-Time CDP]에서 [!DNL Target]으로 세그먼트 및 프로필 속성 전송을 시작하기 위해 [!DNL Real-Time Customer Data Platform]에서 [!DNL Adobe Target] 대상을 구성하는 방법에 대해 알아봅니다.

>[!VIDEO](https://video.tv.adobe.com/v/3449800/?captions=kor&learn=on)

### 비디오: 세그먼트 및 프로필 속성 활성화

실시간 개인화된 웹 사이트의 콘텐츠, 모바일 앱 및 기타 디지털 속성을 표시하기 위해 [!DNL Adobe Real-Time Customer Data Platform]에서 [!DNL Adobe Target]으로 세그먼트 및 프로필 속성을 활성화하는 방법에 대해 알아봅니다.

>[!VIDEO](https://video.tv.adobe.com/v/3447362/?captions=kor&learn=on)

### 비디오: [!DNL Target]에서 [!DNL Real-Time CDP] 세그먼트 사용하기

[!DNL Real-Time Customer Data Platform]세그먼트[!DNL Adobe Target]를 사용하여 웹 사이트 및 모바일 앱에서 개인화된 경험을 제공하는 방법에 대해 알아봅니다.

>[!VIDEO](https://video.tv.adobe.com/v/3446834/?captions=kor&learn=on)

### 비디오: [!DNL Adobe Target]에서 [!DNL Real-Time CDP] 프로필 속성 사용하기

[!DNL Adobe Target]에서 [!DNL Adobe Real-Time Customer Data Platform] 프로필 속성을 사용하여 웹 사이트 및 모바일 앱에서 개인화된 경험을 제공하는 방법에 대해 알아봅니다.

>[!VIDEO](https://video.tv.adobe.com/v/3451900/?captions=kor&learn=on)

### [!DNL Adobe Target] 블로그 및 비디오: 동일 페이지의 향상된 개인화

[[!DNL Adobe]이(가)  [!DNL Adobe Target] 및 [!DNL Real-time Customer Data Platform]과(와) 함께 동일한 페이지로 향상된 Personalization을 발표합니다.](https://blog.adobe.com/en/publish/2021/10/05/adobe-announces-same-page-enhanced-personalization-with-adobe-target-real-time-customer-data-platform){target=_blank}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-integrating-with-rtcdp.md}}
