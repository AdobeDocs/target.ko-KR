---
keywords: Automated Personalization;ap;데이터 업로드;오프라인 데이터;개인화 알고리즘;자동 타겟;자동 타겟;우수 사례
description: '[!DNL Adobe Target] [!UICONTROL Automated Personalization] (AP) 및 [!UICONTROL 자동 타겟] 활동에서 개인화 모델을 만들 때 오프라인 데이터를 업로드하는 방법을 알아봅니다.'
title: Personalization 알고리즘을 위해 데이터를 업로드하려면 어떻게 해야 합니까?
feature: Automated Personalization, Auto-Target
role: Developer, User
level: Intermediate, Experienced
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ko#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
exl-id: c750e0e5-8ebd-49a2-9705-05f593aaf0b9
TQID: 'https://experienceleague.adobe.com/B1vwWrii4DfQzXftwcmgzbhBkDAZFo5mDRn3a7dULj0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '365'
ht-degree: 7%
---
# [!DNL Target] 개인화 알고리즘에 대한 데이터 업로드 {#upload-data-personalization}

>[!BEGINSHADEBOX]

**이 페이지에서:** 오프라인 및 사용자 지정 데이터를 **[!UICONTROL Automated Personalization]** 및 **[!UICONTROL 자동 타겟]** 알고리즘으로 보내는 방법과 따라야 할 모범 사례를 알아봅니다.

>[!ENDSHADEBOX]

CRM 정보 또는 고객 이탈 성향 점수와 같은 오프라인 데이터는 [!DNL Adobe Target] **[!UICONTROL AP(Automated Personalization]**) 및 **[!UICONTROL 자동 타겟]** 활동에서 개인화 모델을 만들 때 매우 유용할 수 있습니다.

AP(**[!UICONTROL Automated Personalization]**) 및 **[!UICONTROL 자동 타겟]** 개인화 알고리즘에서 데이터를 입력하는 방법에는 여러 가지가 있습니다. [데이터를 Target에 가져오는 메서드](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=ko){target=_blank}의 메서드 외에 [!DNL Experience Cloud]개의 공유 대상(**[!UICONTROL Adobe Analytics]**, [!DNL Audience Manager]) 및 활동 보고 대상도 [!DNL Target] 알고리즘에서 사용됩니다.

**[!UICONTROL Automated Personalization]** 및 **[!UICONTROL 자동 타겟]** 개인화 알고리즘에서 자동으로 수집 및 사용되는 데이터에 대한 자세한 내용은 [Automated Personalization 데이터 수집](/help/main/c-activities/t-automated-personalization/ap-data.md)을(를) 참조하십시오.

## 모범 사례 {#section_DE96C7B7D114491DBB67FB5B7DA3D37B}

[!DNL Target] 개인화 알고리즘에 대한 데이터를 업로드할 때 다음 모범 사례를 따르십시오.

* [!DNL Target] 개인화 알고리즘에서 사용할 수 있는 고품질 데이터가 많을수록 **[!UICONTROL Automated Personalization]** 및 **[!UICONTROL 자동 타겟]** 활동에서 결과 모델의 품질이 향상됩니다.
* 동일한 목적에 사용되는 여러 프로필 스크립트 또는 속성의 사용을 제한합니다.
* 세션 ID와 같은 고유 ID가 필요하지 않은 경우 전달하지 마십시오.
* 중복 정보를 보내지 않도록 [!DNL Target]에서 자동으로 수집하는 데이터([Target Personalization 알고리즘에 대한 데이터 수집](/help/main/c-activities/t-automated-personalization/ap-data.md))를 검토하십시오. 예를 들어 [!DNL Target]은(는) IP 주소를 사용하여 방문자의 우편 번호를 결정합니다. 이 정보를 별도의 변수로 전달하지 않아도 됩니다.
* 동일한 속성 또는 변수에 여러 값을 전달하지 마십시오. 여러 변수가 연결된 경우 [!DNL Target] 개인화 알고리즘이 각 문자열을 고유한 값으로 처리하므로 개인화를 위한 정보의 값이 줄어듭니다.
* 기억에 남고 의미 있는 명명 규칙을 사용하여 [Personalization 통찰력 보고서](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md)를 보다 쉽게 이해할 수 있습니다.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-uploading-data-for-the-target-personalization-algorithms.md}}
