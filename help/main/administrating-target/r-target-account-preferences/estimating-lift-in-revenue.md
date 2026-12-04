---
keywords: 수입 상승도;수입;수입의 상승도 예상;상승도 계산;예상 값
description: 테스트 도중 트렌드가 계속 한다면, 모든 방문자가 우승 경험을 보게 될 경우 달성할 수 있는 상승도를 예측하십시오.
title: 매출 상승도 평가
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '510'
ht-degree: 11%
---
# 매출 상승도 평가 {#estimating-lift}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Target]이(가) 모든 방문자가 우승 경험을 볼 경우 매출 상승도를 예측하는 방법과 예상 값이 표시되지 않을 경우에 대해 알아봅니다.

>[!ENDSHADEBOX]

>[!NOTE]
>
>예상 상승도는 현재 **[!UICONTROL 경험 타깃팅]**(XT) 활동에서 사용할 수 없습니다.

[!DNL Adobe Target]은(는) 모든 방문자가 우승 경험을 보고 테스트 도중과 같이 트렌드가 계속되면 달성할 매출 상승도를 예측할 수 있습니다. 예상 값은 우승 경험으로 달성한 향상도와 활동 기간 동안의 총 방문자 수를 기반으로 합니다.

>[!IMPORTANT]
>
>예상 상승도는 추정값일 뿐입니다. 정확도는 현재 트렌드가 계속될 경우에 예측되는 수치를 비롯한 여러 요인에 따라 좌우됩니다. 이 값은 과거 성과를 기반으로 하므로 재무 지침에 사용해서는 안 됩니다. 수치 결과는 다를 수 있습니다.

예상 상승도 기능은 기본적으로 꺼져 있으며, [!DNL Experience Cloud]명의 관리자 사용자만 계정 환경 설정에서 해당 기능을 활성화하거나 비활성화할 수 있습니다. 자세한 내용은 [보고 구성](/help/main/administrating-target/reporting.md)을 참조하세요. 기능이 비활성화되면 해당 필드가 인터페이스에 표시되지 않습니다. 비활성화하면 기능이 활성화되었는지 여부에 관계없이 데이터가 수집되므로 추정에 사용된 데이터를 포함한 데이터가 손실되지 않습니다.

## 예상 계산 방법

매출액에서 예상되는 향상도는 다음 공식을 사용하여 **[!UICONTROL 기본 목표]** 지표의 방문당 매출(RPV)을 기반으로 합니다.

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

압축된 폼이 소수 앞에 한 자릿수만 있으면 결과는 압축되어 최대 소수 첫째 자리로 반올림됩니다. 예를 들어 $1.6M, $60K, $900, $8.5K, $205K입니다.

다음 예를 생각해 보십시오.

* 우승 경험은 $0.59의 상승도를 보여주며 제어 경험은 $0.15의 상승도를 보여주며 방문자당 $0.44의 차이를 보입니다. 75,000명의 방문자가 있는 경우, 모든 방문자가 우승 경험을 보고 현재 트렌드가 계속 된다면 매출 상승도는 33,000달러입니다.
* 우승 경험은 제어 경험에 비해 0.17 USD의 상승도를 보여주며 테스트에는 192,000명의 방문자가 있었습니다. 예상 매출 상승도는 현재 추세가 지속될 경우 32,640달러입니다.

우승 경험을 보는 방문자의 100%가 [!DNL Target] 보고서의 맨 위에 나타날 경우의 예상 매출액입니다.

## 목표의 예상 값

활동의 목표를 설정할 때 **[!UICONTROL 예상 값]** 필드에 목표에 대한 통화 값이 제공됩니다. 이 값을 사용하면 [!DNL Target]에서 예상 매출액 상승도를 계산할 수 있습니다. 필드는 선택 사항이지만 비수익 지표의 증분 매출은 이 필드 없이 계산할 수 없습니다. 데이터 유형은 통화이며, 사용자가 목표를 충족하기 위해 수행한 작업을 표시한 후 필드가 점진적으로 표시됩니다.

다음과 같은 경우 매출 필드의 예상 상승도에 &quot;—&quot;이 표시됩니다.

* 적절한 추정치를 계산하기에는 방문자가 충분하지 않다.
* 지표 설정 페이지에서 지표에 대한 예상 값을 제공하지 않았습니다.
* 최상의 수행 경험은 제어입니다.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
