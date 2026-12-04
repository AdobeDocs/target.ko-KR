---
keywords: 개요 및 참조, 활동 유형, 소개
description: Adobe Target의 기본 사항에 대해 알아보십시오. 이 문서에서는 Target, 활동 유형 및 다른 기능을 소개합니다.
title: Target 주요 개념
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 20%
---

# Target 주요 개념 {#target-key-concepts}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]의 주요 개념(활동, 위치, 경험, 오퍼 및 대상)을 알아봅니다.

>[!ENDSHADEBOX]

이러한 개념은 [!DNL Adobe Target]의 모든 테스트 및 개인화의 기본 구성단위입니다. 각 사용자가 설명하는 내용을 이해하면 활동을 보다 쉽게 계획하고 함께 작동하는 방식을 확인할 수 있습니다.

## 활동 및 테스트 {#activities-and-tests}

활동은 사이트 방문자가 접할 수 있는 경험을 결정합니다.

예를 들어, 활동은 두 개의 랜딩 페이지를 테스트할 수 있습니다. 하나는 여성의 여름 신발을 강조 표시하는 것이고 다른 하나는 보다 일반적인 여름 의류를 강조 표시하는 것입니다. 활동은 각 페이지가 표시되는 시기를 제어하는 조건과 더 성공적인 페이지를 결정하는 지표를 결정합니다. 활동은 특정 날짜 또는 활동의 승인과 이후 비활성화와 같이 특정 조건이 충족되면 시작되고 종료됩니다.

활동을 디자인할 때는 신중하게 계획합니다. 활동이 시작되는 시기와 지속되는 기간을 결정한 다음, 오퍼를 나열하고 각 오퍼에 타겟 대상을 할당합니다.

### 활동 유형 {#activity-types}

[!DNL Target]에 여러 활동 유형이 포함되어 있습니다. 다음 표는 자세한 내용을 볼 수 있는 링크와 함께 각 유형에 대한 개요를 제공합니다. 최상의 활동 유형을 선택하기 위해 [!DNL Target] 팀도 [Adobe Target 활동 안내서](/help/main/c-activities/target-activities-guide.md)를 만들었습니다.

| 활동 유형 | 설명 |
|---|---|
| [A/B 테스트](/help/main/c-activities/t-test-ab/test-ab.md) | 두 개 이상의 웹 사이트 콘텐츠 버전을 비교하여 사전 지정된 테스트 기간 동안 전환율이 가장 많이 향상된 버전을 확인합니다. |
| [자동 할당](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 둘 이상의 경험에서 승자를 식별하고, 테스트가 계속 실행되고 학습되는 동안 변환을 늘리기 위해 더 많은 트래픽을 승자에게 자동으로 재할당합니다. |
| [자동 타겟](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | 고급 머신 러닝을 사용하여 여러 가지 고성능, 마케터 정의 경험을 식별합니다. 자동 타겟 활동은 개별 고객 프로필과 유사한 프로필을 가진 이전 방문자의 행동을 기반으로 각 방문자에게 가장 적합한 경험을 제공하여 콘텐츠를 개인화하고 전환을 유도합니다. |
| [Analytics 데이터 사용](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | [!DNL Adobe Analytics]을(를) 보고 소스로 사용하도록 활동을 구성합니다. 이 활동 유형을 사용하려면 [!DNL Adobe Experience Cloud] 계정이 [!DNL Analytics] 및 [!DNL Target]과(와) 모두 연결되어 있어야 합니다. |
| [다변량 테스트](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing(MVT)는 페이지의 요소 간에 오퍼 조합을 비교하여 특정 대상에 대해 성과가 가장 좋은 조합을 판별하고 활동의 성공에 영향을 가장 많이 주는 요소를 식별합니다. |
| [경험 타기팅](/help/main/c-activities/t-experience-target/experience-target.md) | Experience Targeting (XT)에서는 마케터가 정의한 규칙 및 기준에 따라 콘텐츠를 특정 대상에 전달합니다. |
| [자동화된 개인화](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | Automated Personalization(AP)는 콘텐츠를 개인화하고 전환을 유도하기 위해 오퍼나 메시지를 결합하고 고급 기계 학습을 사용하여 개별 고객 프로필을 기반으로 다양한 변형을 각 방문자와 연결합니다. |
| [추천](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | 사이트에서의 방문자 활동에 따라 웹 사이트 방문자에게 제품을 제안하는 방법을 결정합니다.<br>예를 들어, 배낭을 구입하는 사람이 하이킹 신발과 등산용 스틱까지 구입하도록 하려면 &quot;이 제품을 구입하고 다른 제품도 구입한 사람&quot; 알고리즘을 사용하여 종종 함께 구입하는 항목을 권장 사항에 표시할 수 있습니다. 방문자가 미디어 사이트에서 더 많은 시간을 보낼 수 있도록 &quot;해당 항목을 본 사용자&quot; 알고리즘을 사용하여 시청 중인 비디오와 유사한 비디오를 제안하는 것이 좋습니다. |

>[!NOTE]
>
>이제 권장 사항을 A/B 테스트(자동 할당 및 자동 타겟 포함)와 경험 타깃팅 활동 내에 포함할 수 있습니다. [오퍼로서의 추천](/help/main/c-recommendations/recommendations-as-an-offer.md)를 참조하십시오. 이 기능을 사용하려면 [Target Premium 라이선스](/help/main/c-intro/intro.md#premium)가 필요합니다.

## 위치 {#locations}

주로 위치는 웹 사이트의 페이지입니다. 위치는 모바일 앱, 이메일 또는 최적화가 실행되는 다른 모든 장소일 수도 있습니다.

위치는 활동 및 경험에 필수적입니다. 각 위치에서는 다음 중 하나 또는 둘 다를 수행할 수 있습니다.

* 방문자에 대한 콘텐츠를 표시하고 바꾸기
* 방문자 행동 기록

[!DNL Target Standard]에서 추적할 각 페이지에 [!DNL Target]을(를) 활성화하는 `<head>` 섹션의 단일 코드 행이 포함되어 있는 한 위치는 페이지의 모든 요소가 될 수 있습니다. 이 코드 행은 정보를 수집하고 방문자에게 타기팅된 경험을 전달하는 데 필요한 JavaScript 라이브러리를 호출합니다.

위치를 대상과 결합하면 타깃팅 정보에 대한 선택 사항이 거의 무제한으로 제공됩니다. 예를 들어 이전에 사이트를 방문한 적이 없는 방문자는 신규 고객에 대한 할인 쿠폰을 볼 수 있지만 페이지는 이전에 사이트를 방문한 적이 있는 방문자에게 재방문 고객에 더 최적화된 오퍼를 표시할 수 있습니다.

또한 위치는 웹 사이트를 통한 방문자의 진행 상황과 방문자가 장바구니에 항목 추가 또는 구매 완료와 같은 특정 성공 지표를 완료하는지 여부를 추적할 수 있습니다.

## 경험 및 페이지 디자인 {#experiences}

레서피라고도 하는 경험은 페이지에 표시되는 콘텐츠를 정의하며, 링크와 같은 기타 페이지 요소도 정의합니다.

경험은 특정 타기팅 조건이 충족되면 특정 위치에 어떤 오퍼가 표시될지 결정합니다. 예를 들어 경험은 페이지 맨 위에서 재방문자에게 이틀간 배송하는 오퍼를 표시할 수 있고, 처음 방문자에게 동일한 위치에서 10% 할인을 제공할 수 있습니다.

경험은 방문자를 원하는 결과로 유도하기 위해 페이지에 표시되는 오퍼, 이미지 에셋 또는 기타 HTML 요소(예: 링크)로 구성됩니다. [!DNL Target]은(는) 위치, 오퍼 및 경험을 결합하여 특정 테스트 동안 사이트에 표시되는 콘텐츠를 결정합니다.

경험은 다른 페이지 디자인일 수도 있습니다. 예를 들어 한 경험은 페이지 상단에 하나의 링크 세트를 배치할 수 있지만 다른 경험은 다른 링크를 배치하거나 다른 순서로 동일한 링크를 배치할 수 있습니다. 테스트에서는 한 이미지가 다른 이미지보다 더 많은 상승도를 제공하는지 또는 페이지 상단 근처에 있거나 다른 위치에서 광고를 클릭할 가능성이 더 높은지 여부를 결정할 수도 있습니다.

[!DNL Target]은(는) 디지털 터치 포인트에서 각 방문자에 대한 경험을 최적화하고 서로 다른 경험을 테스트하여 가장 성공적인 경험을 결정합니다. 경험을 신중하게 타기팅하면 사이트 방문자가 페이지에서 가장 관련성이 높은 오퍼를 올바른 위치에 볼 수 있으므로 성공적인 방문 가능성을 높일 수 있습니다.

## 오퍼 {#offers}

오퍼는 캠페인이나 활동 중에 웹 페이지에 표시되는 콘텐츠입니다. 웹 페이지를 테스트할 때 각 경험의 성공은 해당 위치의 다양한 오퍼를 통해 측정됩니다.

오퍼는 다음 항목을 포함하여 다양한 유형의 콘텐츠를 포함할 수 있습니다.

* 이미지
* 텍스트
* HTML
* 링크
* 버튼

예를 들어 웹 페이지는 방문자가 이전에 사이트를 방문했는지 여부에 따라 두 오퍼 중 하나를 표시할 수 있습니다.

## 대상 {#audiences}

대상은 활동에 대한 타겟을 정의하며 타깃팅을 사용할 수 있는 모든 곳에서 사용됩니다. 특정 기준을 충족하는 활동 참여자를 위해 타겟팅된 콘텐츠를 최적화합니다.

[!DNL Target] 대상자는 정의된 방문자 기준 세트입니다. 오퍼를 특정 대상(또는 세그먼트)에 타깃팅할 수 있으며, 해당 대상에 속하는 방문자만 오퍼에 타깃팅된 경험을 보게 됩니다. 예를 들어 활동은 특정 브라우저나 운영 체제를 사용하는 방문자, 한 지역의 방문자 또는 특정 검색 엔진에서 페이지에 액세스하는 사람으로 구성된 대상을 타깃팅할 수 있습니다.

여러 활동에서 재사용할 수 있도록 대상자를 저장하거나, 특정 활동용으로 대상자자를 만들 수 있습니다.

| 대상자 유형 | 설명 |
|---|---|
| 재사용 가능한 대상 | 모든 활동에 대해 선택할 수 있습니다. 이러한 대상 중 하나를 변경하면 이 대상을 사용하는 모든 활동에 대해 대상이 변경됩니다. |
| 사용자 지정 세그먼트 | 캠페인별 세그먼트라고도 합니다. Target Classic의 캠페인에 따라 다릅니다. 캠페인의 일부로 만들어지므로 다른 캠페인에서 재사용할 수 없습니다. |
| 공유 대상 | [!DNL Adobe Experience Cloud] 솔루션에서 공유할 수 있습니다. 예가 필요하면 [대상자](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=ko-KR)를 참조하십시오. |

방문자 프로필에서 사이트 방문자에 대한 정보를 추적하는 방법에 대한 자세한 내용은 [방문자 프로필](/help/main/c-target/c-visitor-profile/visitor-profile.md)을 참조하십시오.

## 교육 비디오 {#training-videos}

다음 비디오에는 이 페이지에서 설명한 개념에 대한 자세한 정보가 포함되어 있습니다.

+++ 활동 유형(9:03)

다음 비디오에서는 [!DNL Target Standard/Premium]에서 사용할 수 있는 활동 유형에 대해 설명합니다.

* [!DNL Adobe Target]에 포함된 활동 유형 설명
* 목표를 달성하기 위한 적절한 활동 유형 선택
* 모든 활동 유형에 적용되는 3단계 안내가 있는 워크플로 설명

>[!VIDEO](https://video.tv.adobe.com/v/30520?captions=kor)

+++

+++ Adobe Target에서 대상 사용(6:21)

다음 비디오에서는 [!DNL Target Standard/Premium]에서 대상자를 사용하는 방법을 설명합니다.

* 용어 &quot;대상&quot; 설명
* 최적화에 대상을 사용하는 두 가지 방법 설명
* 대상자 목록에서 대상자 찾기
* 활동을 대상자에 타기팅
* 활동에서 수동 보고에 대상 사용

>[!VIDEO](https://video.tv.adobe.com/v/30527?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
