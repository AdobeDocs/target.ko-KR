---
keywords: 트래픽 예상;트래픽 견적 도구;예상;트래픽;신뢰도;통계적 검정력;상승도;bonferroni;전환율;일별 방문자 수;기간
description: '[!DNL Adobe Target] [!UICONTROL 다변량 테스트] 활동을 성공적으로 수행할 수 있는 트래픽이 충분한지 확인할 수 있는 트래픽 견적 도구를 사용하는 방법을 알아봅니다.'
title: '[!UICONTROL 다변량 테스트] (MVT) 활동에 필요한 트래픽은 얼마입니까?'
feature: Multivariate Tests
role: User
level: Intermediate
exl-id: 2b32f4a7-b9b4-40bf-a17b-88225bc88787
TQID: 'https://experienceleague.adobe.com/XHBXV7Jtvp87ve4NTd-016E2dFkHTbPu-8-nY8GE-VM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: b934e7cf-c07f-5a64-924b-3c9da8413e3d
    internal-label: Multivariate Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 8%
---
# 성공적인 [!UICONTROL 다변량 테스트] 활동에 필요한 트래픽 예측 {#traffic-estimator}

>[!BEGINSHADEBOX]

**이 페이지에서:** **[!UICONTROL 트래픽 견적 도구]**&#x200B;를 사용하여 **[!UICONTROL 다변량 테스트]** 활동에 충분한 트래픽이 있는지 확인하는 방법을 알아보세요.

>[!ENDSHADEBOX]

다변량 테스트는 여러 경험을 비교하므로 의미 있는 결과를 제공하는 데 필요한 트래픽의 양을 파악하는 것이 중요합니다. **[!UICONTROL 트래픽 견적 도구]**&#x200B;는 페이지 및 테스트되는 경험 수에 대한 통계를 사용하여 테스트를 성공적으로 완료하는 데 필요한 트래픽의 양과 테스트 기간을 예측합니다. 또한 성공하기 위해 디자인한 테스트에 대해 충분한 트래픽이 있는지 여부를 알 수 있는 피드백을 제공합니다.

**[!UICONTROL 트래픽 견적 도구]**&#x200B;는 다음을 확인하는 데 필요한 샘플 크기를 예측합니다.

* **95% 신뢰도.** 이 통계는 실제 상승도가 없는 경우 긍정 오류(false positive)를 보고할 확률이 5%(100% - 신뢰 수준)임을 의미합니다.
* **80% 통계 출력입니다.** 이 통계는 테스트가 25% 이상의 실제 상승도를 감지할 확률이 80%라는 것을 의미합니다.
* **25%, 안정적으로 감지할 수 있는 최소 상승도.** [!DNL Target]은(는) 25% 이상의 실제 상승도를 감지할 80% 가능성을 가져야 하는 트래픽의 양을 계산합니다.

테스트는 Bonferroni 수정을 사용하여 다중 비교에 맞게 수정합니다. 이 방법은 비교적 큰 최소 안정적인 감지 가능한 상승도를 적용하여 균형을 맞추는 보수적 방식으로 알려져 있습니다.

## 트래픽 견적 도구 사용 {#use-traffic-estimator}

**[!UICONTROL 다변량 테스트]**&#x200B;를 디자인하는 동안 **[!UICONTROL 트래픽 견적 도구]**&#x200B;를 사용하여 페이지에 대한 트래픽이 테스트할 경험 수에 충분한지 확인할 수 있습니다. 테스트를 실행하기 전에 이 검사를 실행하면 충분한 방문자에게 도달하지 못하여 의미 있는 결과를 생성하는 테스트를 방지하는 데 도움이 되며, 트래픽이 충분하지 않은 경우 조합 수 또는 테스트 기간을 조정하는 방법을 보여 줍니다.

1. **[!UICONTROL 다변량]** 활동에 있는 **[!UICONTROL 시각적 경험 작성기]**&#x200B;의 **[!UICONTROL 경험]** 페이지에서 페이지의 왼쪽 상단 모서리에 있는 **[!UICONTROL 트래픽]** 아이콘(![트래픽 견적 도구 아이콘](/help/main/assets/icons/Gauge2.svg))을 클릭합니다.

   **[!UICONTROL 트래픽 견적 도구]**&#x200B;가 열립니다. 숨기려면 아이콘을 다시 클릭합니다.

   ![트래픽 견적 도구 사용자 인터페이스](/help/main/c-activities/c-multivariate-testing/t-create-multivariate-test/assets/mvt-est.png)

   **[!UICONTROL 트래픽 견적 도구]**&#x200B;의 상단 근처에서 입력한 값이 계산되고 결과가 표시됩니다.

1. (선택 사항) 일반적인 전환율, 일별 예상 방문자 수 및 테스트 기간을 제공합니다.

   **[!UICONTROL 트래픽 견적 도구]**&#x200B;는 이러한 통계를 사용하여 테스트를 성공적으로 실행하기 위해 필요한 조정을 결정합니다.

   | 지표 | 설명 |
   | --- | --- |
   | **[!UICONTROL 콘텐츠 조합 수]** | 이 지표는 제외 후 활동의 일부로 만들어지는 경험 수에 따라 자동으로 계산됩니다. |
   | **[!UICONTROL 일반 전환율]** | 이 지표는 사용자의 예측 또는 분석 시스템의 과거 데이터를 기반으로 백분율로 표시됩니다. |
   | **[!UICONTROL 일별 예상 방문자 수]** | 이 지표는 타깃팅 기준에 따라 이 페이지를 볼 수 있는 방문자의 수입니다. 이 숫자는 분석 데이터를 기반으로 할 수 있습니다. |
   | **[!UICONTROL 테스트 기간]** | 활동을 실행할 일수입니다. |

1. 결과를 검토합니다. 숫자를 변경하면 예측값이 변경됩니다.

   예를 들어, 많은 경험을 테스트하고 전환율과 노출이 너무 낮은 경우 **[!UICONTROL 트래픽 견적 도구]**&#x200B;는 테스트가 성공적으로 실행되기 위해 실행해야 하는 시간을 보여 줍니다. 또는 트래픽이 낮은 경우 **[!UICONTROL 트래픽 견적 도구]**&#x200B;에서 원하는 기간(일 수) 동안 테스트를 실행할 수 있도록 경험 수를 줄일 수 있습니다.

1. 트래픽이 충분하지 않은 경우 다음 중 하나 또는 모두를 수행합니다.

   * 오퍼의 조합 수와 위치 수를 줄입니다.
   * 테스트의 지속 기간을 늘립니다.

1. **[!UICONTROL 트래픽 견적 도구]**&#x200B;가 충분한 트래픽이 있음을 나타낼 때까지 숫자를 조정한 다음 그에 따라 테스트를 디자인합니다.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-multivariate-testing-t-create-multivariate-test-traffic-estimator.md}}
