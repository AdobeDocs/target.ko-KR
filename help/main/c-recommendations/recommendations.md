---
keywords: 권장 사항;권장 사항 기준;권장 사항 알고리즘;권장 사항 활동;기준;권장 사항 타기팅;recs
description: 이전 사용자 활동이나 기타 알고리즘을 기반으로 고객의 흥미를 끌 수 있는 콘텐츠를 자동으로 표시하는 Adobe [!DNL Target]의 권장 사항 활동에 대해 알아봅니다.
title: '[!DNL Target] 추천이란?'
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ko#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Recommendations
role: User
level: Beginner
exl-id: 0d986e17-bc99-4c08-a963-7f9a6619609a
TQID: 'https://experienceleague.adobe.com/gR3x6ABhdZNZ4lKvBHpJ-edRj7ZdCKBklMITXaLUhTA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 66%
---
# Recommendations 시작 {#recommendations}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target Recommendations]의 기능, 추천 작동 방식 및 이 섹션에서 사용되는 용어에 대해 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target Recommendations] 활동은 이전 사용자 활동, 환경 설정 또는 기타 기준을 기반으로 방문자의 흥미를 끌 수 있는 제품, 서비스 또는 콘텐츠를 자동으로 표시합니다. [!DNL Recommendations]은(는) 방문자가 모를 수 있는 관련 항목으로 안내하고 적절한 시간과 장소에 관련 콘텐츠를 제공합니다.

>[!NOTE]
>
>[!DNL Recommendations] 작업은 [Target Premium 솔루션](/help/main/c-intro/intro.md#premium)의 일부로 사용할 수 있습니다. 이 기능은 [!DNL Target Premium] 라이선스가 없는 [!DNL Target Standard] 에서는 사용할 수 없습니다.
>
>[!DNL Recommendations Classic]을 사용 중이라면 [추천 Classic과 Target Premium의 권장 사항 활동 비교](/help/main/c-recommendations/c-recommendations-faq/recommendations-classic-versus-recommendations-activities-target-premium.md) 를 참조하십시오.

[!DNL Recommendations]은(는) 채널, 앱, 페이지, 이메일 메시지 및 기타 전달 선택 사항에 대한 실시간 제안을 최적화 및 사용자 지정하여 관리 노력을 줄이면서도 참여 및 전환을 높입니다. [!DNL Recommendations]을(를) 사용하여 다음을 수행할 수 있습니다.

* 정교한 기준(규칙)을 만들어 권장 사항을 자동화합니다.
* 몇 개의 JavaScript 스니펫을 사용하여 권장 사항을 자동으로 표시합니다.
* 권장 사항을 표시하는 기준과 디자인을 테스트하고 최적화합니다.
* 권장 사항 활동의 결과를 보고합니다.

다음 그림은 웹 페이지에 권장 사항을 보여 줍니다.

![velocity_example 이미지](assets/velocity_example.png)

권장 사항은 사이트에서의 방문자의 활동에 따라 방문자에게 제품을 제안하는 방법을 결정합니다. 예:

| 원하는 작업 | 권장 사항 |
|--- |--- |
| 배낭을 구입하는 사람이 하이킹 신발과 등산용 스틱까지 구입하도록 유도합니다. | &quot;이 항목을 구입하고 다른 항목도 구입한 사람&quot; 알고리즘을 사용하여 종종 함께 구입하는 항목을 보여 주는 권장 사항을 생성합니다. |
| 시청 중인 내용과 유사한 미디어 콘텐츠를 추천하여 방문자가 여러분의 미디어 사이트에서 보내는 시간을 늘립니다. | &quot;이 항목을 보고 다른 항목도 본 사람&quot; 기준을 사용하여 다른 비디오를 제안하는 권장 사항을 생성합니다. |
| 또한 은행의 저축 제도에 대한 정보를 본 고객이 IRA 계좌에 대해서도 읽도록 제안합니다. | &quot;이 항목을 보고 다른 항목도 구입한 사람&quot; 기준을 사용하여, 권장 사항에 있는 첫 번째 제품을 표시하지 않고 고객이 한 제품을 본 후에 구입한 다른 제품을 표시합니다. |

이러한 기준 및 기타 [!DNL Recommendations] 기준에 대한 자세한 내용은 [기준](/help/main/c-recommendations/c-algorithms/algorithms.md)을 참조하십시오.

## 용어

[!DNL Recommendations]을(를) 사용하기 전에 이 섹션에서 사용되는 용어를 숙지하십시오. 이 용어는 [!DNL Recommendations] 활동을 설정할수록 명확해집니다.

| 용어 | 정의 |
| --- | --- |
| 활동 | [!DNL Target] 의 활동을 통해 특정 대상자에게 콘텐츠를 개인화하고 페이지 설계를 테스트할 수 있습니다. [!DNL Recommendations]은(는) [!DNL Target]에서 사용할 수 있는 활동 유형 중 하나입니다. 자세한 내용은 [Target 활동 유형](/help/main/c-activities/target-activities-guide.md)을 참조하십시오. |
| 엔티티 | 엔티티는 추천할 항목을 나타냅니다. 엔티티는 제품, 콘텐츠(예: 문서, 슬라이드쇼, 이미지, 비디오 및 TV 프로그램 등), 구인 및 구직 정보, 식당 등 어떤 것이든 될 수 있습니다. 자세한 내용은 [엔티티](/help/main/c-recommendations/c-products/products.md)를 참조하십시오. |
| 피드 | 피드는 [!DNL Recommendations]로 엔티티를 가져오는 데 사용됩니다. 엔티티는 CSV 파일, Google 제품 검색 피드 형식 및/또는 Adobe Analytics 제품 분류를 사용하여 보낼 수 있습니다. 자세한 내용은 [피드](/help/main/c-recommendations/c-products/feeds.md)를 참조하십시오. |
| 카탈로그 | 카탈로그는 전체 제품 세트(엔티티)를 나타냅니다. 카탈로그에는 제품을 논리 버킷으로 구성하는 여러 컬렉션이 포함될 수 있습니다. |
| 컬렉션 | 컬렉션은 단일 제품 범주와 같이 유사하거나 관련된 항목 집합을 나타냅니다. 그러나 어떤 항목이든 특정 가격 범위나 색상 또는 특정 지역에서 관심을 가질 수 있는 항목 등, 비즈니스에 의미가 있는 범주로 그룹화할 수 있습니다. 자세한 내용은 [컬렉션](/help/main/c-recommendations/c-products/collections.md)을 참조하십시오. |
| 기준 | 기준은 사전 결정된 방문자 행동 세트를 기준으로 추천할 제품을 결정하는 규칙입니다.<br>기준의 몇 가지 예는 다음과 같습니다. <ul><li>이 항목을 구입하고 다른 항목도 구입한 사람</li><li>이 항목을 보고 다른 항목도 본 사람</li><li>비슷한 속성을 갖는 항목</li><li>마지막으로 구매한 항목</li><li>즐겨찾는 카테고리</li></ul>  자세한 내용은 [기준](/help/main/c-recommendations/c-algorithms/algorithms.md)을 참조하십시오. |
| 디자인 | 디자인은 행, 열, 테이블 또는 그리드 같이 [!DNL Recommendations] 활동에서 권장 사항의 모양을 정의합니다. 이 문서 맨 위에 있는 그림은 4 x 1 디자인을 보여 줍니다. 자세한 내용은 [디자인 만들기](/help/main/c-recommendations/c-design-overview/create-design.md)를 참조하십시오. |
| 위치 | 위치는 개인화 및 최적화를 위해 활동을 실행하는 웹 페이지, 모바일 앱 또는 이메일의 특정 콘텐츠 영역을 나타냅니다. |
| 대상자 | 대상은 타깃팅된 활동을 보는 유사한 활동 참여자의 그룹입니다. 대상은 새 방문자, 재방문자 또는 중서부의 재방문자와 같이 동일한 특성을 가진 사람 그룹입니다. 대상 기능을 사용하면 적절한 시간에 적절한 사람에게 적절한 메시지를 표시하여 웹 마케팅을 최적화하도록 다양한 콘텐츠 및 경험을 특정 대상에 타깃팅할 수 있습니다. 자세한 내용은 [대상자](/help/main/c-target/target.md)를 참조하십시오. |
| 오퍼로서의 추천 | A/B 테스트(자동 할당 및 자동 타겟 포함) 및 XT(경험 타기팅) 활동 내에 권장 사항을 포함할 수 있는 기능입니다. 자세한 내용은 [오퍼로서의 추천](/help/main/c-recommendations/recommendations-as-an-offer.md)를 참조하십시오. |

## 교육 비디오: 활동 유형 ![개요 배지](/help/main/assets/overview.png)

다음 비디오에서는 [!DNL Target Standard/Premium]에서 사용할 수 있는 활동 유형에 대해 설명합니다. [!DNL Recommendations]은(는) 7시 20분부터 논의됩니다.

* [!DNL Adobe Target]에 포함된 활동 유형 설명
* 목표를 달성하기 위한 적절한 활동 유형 선택
* 모든 활동 유형에 적용되는 3단계 안내가 있는 워크플로 설명

>[!VIDEO](https://video.tv.adobe.com/v/30520?captions=kor)

<!--
## Adobe Target Basics Webinar: Introduction to Recommendations ![Tutorial badge](/help/main/assets/tutorial.png) {#intro-to-recs}

The *Introduction to Recommendations* webinar includes an in-depth exploration of how to leverage the value of [!DNL Adobe Target Recommendations]. Find out how this [!DNL Target] activity automatically displays products or content that might interest your customers by optimizing real-time suggestions based on previous visits. Further, dive into the [!DNL Target] UI for a step-by-step overview of how to build a [!DNL Recommendations] activity.

[Introduction to Recommendations](https://adobecustomersuccess.adobeconnect.com/p8gt31drhs3e/?OWASP_CSRFTOKEN=4bd6cac5d0806167ee0a5449ba93d6300548d09c922bcb751c38973897a5703a)
-->

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-recommendations.md}}
