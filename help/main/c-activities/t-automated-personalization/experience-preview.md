---
keywords: 경험 미리 보기;경험 URL;URL 생성;경험 URL 보기
description: Adobe [!DNL Target] Automated Personalization 활동에 대한 경험 미리 보기 URL을 사용하여 활동이 라이브 상태가 되기 전에 사이트에서 직접 경험 콘텐츠를 보는 방법에 대해 알아봅니다.
title: Automated Personalization 활동에서 경험 미리보기 URL을 사용하려면 어떻게 해야 합니까?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Automated Personalization
role: User
level: Intermediate
exl-id: 9f329b8a-5f86-4cae-a3be-eed24fa0a9cd
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '774'
ht-degree: 39%
---
# 경험치 미리보기 URL을 사용하여 Automated Personalization 활동 미리보기 {#experience-preview}

>[!BEGINSHADEBOX]

**이 페이지에서:** **[!UICONTROL Automated Personalization]** 활동에 대한 경험 미리 보기 URL을 생성하여 활동이 활성화되기 전에 사이트에서 경험을 보는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

미리 보기 및 QA 목적으로 활동이 라이브 상태가 되기 전에 사이트에서 직접 경험 콘텐츠를 볼 수 있도록 [!DNL Target] **[!UICONTROL Automated Personalization]** 활동에 대한 경험 미리 보기 URL을 생성할 수 있습니다. 경험 미리보기 URL은 타깃팅을 우회하여 특정 경험을 강제로 볼 수 있습니다.

>[!NOTE]
>
>다른 유형의 [!DNL Target] 활동에 대한 경험 미리 보기 URL을 만들 수 있습니다. 그러나 그 과정은 약간 다르다. 자세한 내용은 [활동 QA](/help/main/c-activities/c-activity-qa/activity-qa.md#section_1C59BAA247B247BDB125D1BE8EAD4547)를 참조하십시오.

별도의 QA 활동을 만들지 않고 경험 미리보기 URL을 사용하여 팀 구성원과 경험을 공유하고 브라우저 및 환경에서 경험을 QA할 수 있습니다. 이 기능은 사이트가 복잡한 경우나 보안 정책 때문에 해당 사이트를 시뮬레이터에서 볼 수 없는 경우에 특히 유용합니다.

1. [자동화된 개인화 활동](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity)을 만들거나 해당 활동을 클릭하여 엽니다.

   경험을 미리 보기 위해 활동이 라이브 상태일 필요는 없습니다.

1. 활동 개요 페이지에서 세 개의 세로 점을 클릭한 다음 **[!UICONTROL 경험 URL 보기]**&#x200B;를 클릭합니다.

1. URL을 검토 및/또는 지정합니다.

   * **[!UICONTROL 시각적 경험 작성기]**(VEC)를 사용하는 경우 활동에 지정한 기본 URL이 자동으로 입력되며 활동의 각 경험에 대한 링크가 생성됩니다. 원할 경우 이 URL을 변경하고 다른 URL을 추가할 수 있습니다.
   * **[!UICONTROL 양식 기반 경험 작성기]**&#x200B;를 사용하는 경우 기본 URL이 자동으로 입력되지 않습니다. 이전에 경험 미리 보기 URL을 만들지 않은 경우 **새 URL 추가**&#x200B;를 클릭합니다. 미리 보려는 모든 URL과 각 URL의 이름을 지정해야 합니다.

   여러 URL을 추가할 수 있습니다. 이러한 기능은 다중 페이지 테스트 또는 템플릿 테스트를 실행하며 둘 이상의 페이지에서 활동을 미리 보려는 경우에 유용합니다.

   [!DNL Target] VEC 외부의 경험에 대한 &quot;실제 미리 보기&quot;를 얻을 수 있는 모달 창에 사이트의 경험에 대한 링크가 표시됩니다. 미리 보기를 공유하려면 메시지에서 링크를 공유해야 합니다. URL에는 메시지의 링크에서 페이지에 액세스할 때만 페이지를 올바르게 표시하는 매개 변수가 포함되어 있으므로 링크를 클릭한 다음 페이지에서 결과 URL을 복사할 수는 없습니다. 대신 모달 창에서 텍스트를 복사하고 전체 텍스트를 팀에 이메일로 보냅니다.

1. **[!UICONTROL 모두 생성]**&#x200B;을 클릭한 다음 각 경험을 클릭하여 미리 봅니다.

   그런 다음 경험을 변경하는 경우 모달 창으로 돌아가 **링크 갱신**&#x200B;을 클릭하여 새 링크를 가져와서 팀에 대한 새 미리 보기 링크를 생성해야 합니다.

   >[!NOTE]
   >
   >링크 미리보기가 새 탭에서 열리고 브라우저의 팝업 차단이 비활성화되어 있어야 합니다.

1. 활동을 미리 보려면 각 경험 이름을 클릭합니다.

   활동을 표시하는 페이지가 열립니다.

1. 활동 요약으로 돌아가려면 **[!UICONTROL 완료]**&#x200B;를 클릭하십시오.

## 고려 사항 {#example_9F2B333BC63143FF99AE331F57E8BA4C}

**경험 미리 보기 URL 생성**

* 경험 미리보기 URL은 경험 간의 트래픽 분할의 영향을 받지 않습니다.
* 대상 수준 타깃팅은 미리 보기에 영향을 주지 않습니다.
* 활동당 최대 300개의 경험 URL을 자동으로 생성할 수 있습니다. 그 후에는 URL을 수동으로 생성해야 합니다.
* 경험 수에 따라, URL을 생성하는 데 최대 5분이 걸릴 수 있습니다. 대화 상자를 닫지 마십시오. 그렇지 않으면 생성된 URL이 손실됩니다.
* 생성된 미리 보기 링크는 두 달 동안 유효합니다. 이 기간이 지나면 미리 보기 URL을 다시 생성해야 합니다.
* 경험이 변경되면 언제든지 재생성해야 합니다.

**경험 미리 보기 URL 공유**

* 타깃팅된 대상에 속하지 않더라도 경험을 미리 볼 수 있습니다.
* [!DNL Adobe Target]에 대한 액세스 권한이 없는 동료와 경험 미리 보기 URL을 공유할 수 있습니다.

**경험 미리 보기 URL을 사용하여 경험 보기**

* 페이지가 변경되지 않는 한 저장된 활동에 대해 미리보기가 작동합니다.
* 경험 미리보기 URL은 활동이 활성 상태이든 비활성 상태이든 사용할 수 있습니다.
* **[!UICONTROL 초안]** 상태의 경험은 미리 볼 수 없습니다.
* 보고 기능은 경험 미리보기 URL 보기의 영향을 받지 않습니다.

**경험 미리 보기 URL 문제 해결**

* 새 탭에서 미리 보기를 볼 수 없는 경우(브라우저 캐시로 인해) 2~3번 새로 고치거나 링크를 복사한 후 새 브라우저, 새 세션 전용 브라우저 모드에서 엽니다.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-experience-preview.md}}
