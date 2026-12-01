---
keywords: aem;experience manager;adobe experience manager;통합;통합 기능;경험 조각;콘텐츠 조각
description: '[!DNL Adobe Target] 활동에서 [!DNL Adobe Experience Manager]개의 경험 및 콘텐츠 조각을 사용하는 방법을 알아봅니다.'
title: '[!DNL Adobe Experience Manager] (AEM) [!UICONTROL 경험 조각] 및 [!UICONTROL 콘텐츠 조각]을 사용하려면 어떻게 해야 합니까?'
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 35%
---
# AEM [!UICONTROL 경험 조각] 및 [!UICONTROL 콘텐츠 조각] 시작

최적화 및 개인화를 지원하기 위해 [!DNL Target] 활동의 [!DNL Adobe Experience Manager]&#x200B;(AEM)에서 만든 [!UICONTROL 경험 조각]&#x200B;(XF) 및 [!UICONTROL 콘텐츠 조각]&#x200B;(CF)을 사용합니다.

[!DNL Target] 활동의 [!DNL AEM]에서 만든 [!UICONTROL 경험 조각] 및 [!UICONTROL 콘텐츠 조각]을(를) 사용하면 [!DNL AEM]의 편의성과 기능을 [!DNL Target]의 강력한 AI(인공 지능) 및 ML(기계 학습) 기능과 결합하여 경험을 다양한 규모로 테스트 및 개인화할 수 있습니다.

[!DNL AEM]에서는 모든 콘텐츠 및 에셋을 중앙 위치에 가져와서 개인화 전략을 실행합니다. [!DNL AEM]을 사용하면 코드를 작성하지 않고도 한 위치에서 데스크탑, 태블릿 및 모바일 디바이스의 콘텐츠를 쉽게 만들 수 있습니다. 모든 장치에 대해 페이지를 만들 필요가 없습니다. [!DNL AEM]은 콘텐츠를 사용하여 모든 디바이스에 대한 각 경험을 자동으로 조정합니다.

[!DNL Target]을 사용하면 행동 변수, 상황별 변수 및 오프라인 변수를 통합하는 규칙 기반 및 AI 중심 머신 러닝 접근 방식들의 결합을 기반으로 다양한 규모의 개인화된 경험을 제공할 수 있습니다.

[!UICONTROL 경험 조각] 및 [!UICONTROL 콘텐츠 조각]은(는) 콘텐츠/경험 작성자 및 관리자를 [!DNL Target]을(를) 사용하여 비즈니스 결과를 이끄는 최적화 및 개인화 전문가에게 연결하기 위한 매우 큰 단계를 나타냅니다.

## 고려 사항

[!DNL Target]에서 AEM [!UICONTROL 경험 조각] 및 [!UICONTROL 콘텐츠 조각]을 사용하여 작업할 때 다음 사항을 고려하십시오.
* 이 기능을 사용하려면 [!DNL Adobe Experience Manager] (AEM) 고객이어야 합니다. 각 조각 유형에 대한 요구 사항을 충족하는지 확인: [경험 조각](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) 또는 [콘텐츠 조각](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements).
* [!UICONTROL 경험 조각] 및 [!UICONTROL 콘텐츠 조각]을(를) 다음 활동 유형에 사용할 수 있습니다.

  * [[!UICONTROL A/B 테스트]](/help/main/c-activities/t-test-ab/test-ab.md)
  * [[!UICONTROL 자동 할당]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
  * [[!UICONTROL 자동 타깃팅]](/help/main/c-activities/auto-target/auto-target-to-optimize.md)
  * [[!UICONTROL Automated Personalization] (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md)
  * [[!UICONTROL 경험 타기팅] (XT)](/help/main/c-activities/t-experience-target/experience-target.md)

* [!UICONTROL 경험 조각] 및 [!UICONTROL 콘텐츠 조각]은(는) 다음 활동 유형에 사용할 수 없습니다.

  * [[!UICONTROL 다변량 테스트] (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)
  * [[!UICONTROL 추천]](/help/main/c-recommendations/recommendations.md)

* [시각적 경험 작성기](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)(VEC) 및 [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)를 사용하여 [!DNL Target] 활동에서 [!UICONTROL 경험 조각]을 사용할 수 있습니다.
* [양식 기반 경험 작성기](/help/main/c-experiences/form-experience-composer.md)만 사용하여 [!DNL Target] 활동에서 [!UICONTROL 콘텐츠 조각]을 사용할 수 있습니다.

## [!UICONTROL 경험 조각]과(와) [!UICONTROL 콘텐츠 조각] 간의 차이점은 무엇입니까?

[!DNL Adobe Experience Manager] [!UICONTROL 경험 조각] 및 [!UICONTROL 콘텐츠 조각]은(는) 표면적으로는 비슷해 보일 수 있지만 각 조각 유형은 다른 사용 사례에서 주요 역할을 합니다.

[!UICONTROL 경험 조각]과(와) [!UICONTROL 콘텐츠 조각]의 유사성, 차이성, 사용 시기 및 방법에 대한 자세한 내용은 [AEM Sites 비디오 및 자습서 안내서](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/overview.html?lang=ko){target=_blank}의 [콘텐츠 조각 이해] 및 [[!UICONTROL 경험 조각]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=ko){target=_blank}을(를) 참조하십시오.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
