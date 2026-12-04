---
keywords: 깜박임, 사전 숨기기, 사전 숨김, 개인화, 구현, 깜박임 방지, VEC, 시각적 경험 작성기
description: 계정 수준 설정, 간단한 페이지 라이브러리 및 활동별 컨트롤을 사용하여 활성 Adobe Target 개인화가 변경되는 영역만 숨김으로써 콘텐츠 사전 숨김이 깜박임을 줄이는 방법에 대해 알아봅니다.
title: 개인화된 경험을 위한 콘텐츠 사전 숨김
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '640'
ht-degree: 0%
---
# 개인화된 경험을 위한 콘텐츠 사전 숨김 {#content-pre-hiding}

>[!BEGINSHADEBOX]

**이 페이지에서:** 콘텐츠 사전 숨김이 깜박임을 줄이는 방법과 계정 및 개별 활동에 대해 콘텐츠를 활성화하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

방문자가 페이지를 로드할 때 기본 콘텐츠가 잠깐 나타났다가 [!DNL Adobe Target]에서 개인화된 콘텐츠로 바뀔 수 있습니다. 이 보이는 스위치를 종종 **깜박임**&#x200B;이라고 하며, 이는 개인화 프로그램의 일반적인 경험 문제입니다.

콘텐츠 사전 숨김은 페이지 로드 중 활동이 개인화하는 페이지의 부분만 숨겨 플리커를 관리하므로 고객은 깜박임이 적고 빈 화면 시간이 줄어듭니다.

## 콘텐츠 사전 숨김 작동 방식

페이지 구현 및 활동별 선택 사항을 통해 계정 기본값에서 콘텐츠 사전 숨김이 작동합니다.

1. 계정에서 전역 기본값을 설정할 때 콘텐츠 사전 숨김을 활성화합니다. 기본적으로 꺼져 있습니다. 자세한 내용은 [계정에 대해 콘텐츠 사전 숨김 사용](#content-pre-hiding-enable-account)을 참조하십시오.
1. 콘텐츠 사전 숨김 라이브러리가 개인화 활동이 실행되는 모든 페이지의 `<head>`에 추가됩니다.
1. [!DNL Target]이(가) 라이브 **[!UICONTROL 시각적 경험 작성기]** 및 **[!UICONTROL 향상된 경험 작성기]** 활동에서 규칙 집합을 만듭니다. 규칙 집합은 게재가 변경될 수 있는 선택기 및 영역을 나열합니다. **[!UICONTROL 양식 기반 작성기]** 활동, 사용자 지정 코드 및 리디렉션 경험은 지원되지 않습니다.
1. 라이브러리는 Adobe CDN에서 해당 규칙 세트를 가져오고 개인화된 콘텐츠가 로드되는 동안에만 일치하는 요소를 사전에 숨깁니다.
1. **[!UICONTROL 목표 및 설정]**&#x200B;에서 **[!UICONTROL 콘텐츠 사전 숨김]**&#x200B;은(는) 개별 활동에 대해 사용하지 않도록 설정할 수 있지만, 계정 수준에서 사용하도록 설정된 경우에만 사용할 수 있습니다. 자세한 내용은 [활동에 대해 콘텐츠 사전 숨김 사용](#content-pre-hiding-activity)을 참조하십시오.

## 계정에 대해 컨텐츠 사전 숨김 활성화 {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>**관리자**&#x200B;만 인스턴스에 대해 콘텐츠 사전 숨김을 활성화할 수 있습니다.

콘텐츠 사전 숨김은 활성화될 때까지 인스턴스에 대해 해제됩니다. **[!UICONTROL 관리]** > **[!UICONTROL 구현]**&#x200B;을 사용하여 기능을 켜고 기본값을 설정한 다음 구현 팀의 다운로드에 액세스하십시오.

1. [!DNL Target]에서 **[!UICONTROL 관리]** > **[!UICONTROL 구현]**&#x200B;을 클릭합니다.
1. **[!UICONTROL 콘텐츠 사전 숨김]** 메뉴에서 콘텐츠 사전 숨김 옵션을 활성화합니다.

   ![](assets/content-pre-hiding-1.png)

1. 필요한 경우 **[!UICONTROL 미리 숨기는 시간 제한]**&#x200B;을(를) 초 단위로 업데이트합니다.
1. 플리커 관리 설정을 인스턴스에 적용하려면 **[!UICONTROL 저장]**&#x200B;을 클릭하십시오.
1. **[!UICONTROL 다운로드]**&#x200B;를 클릭한 다음 [!DNL at.js] 또는 [!DNL Web SDK] 전에 로드되도록 `<head>` 페이지에 파일을 추가하십시오. 전체 구현 지침은 [콘텐츠 사전 숨김 SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/prehide-sdk)을 참조하십시오.

   ![](assets/content-pre-hiding-2.png)

이제 인스턴스는 저장된 콘텐츠 사전 숨김 및 시간 초과 설정을 옵트인 활동의 기본값으로 사용합니다.

## 활동에 대해 컨텐츠 사전 숨김 활성화 {#content-pre-hiding-activity}

인스턴스에 대해 사전 숨김을 활성화하면 각 활동이 **[!UICONTROL 목표 및 설정]**&#x200B;에서 옵트인하거나 옵트아웃할 수 있습니다. 사전 숨김이 활성화된 활동은 라이브 상태일 때 타깃팅된 동작에 포함됩니다. 그런 다음 [!DNL Target]은(는) **[!UICONTROL 시각적 경험 작성기]**(VEC)에서 작성된 라이브 활동에서 게재가 변경될 수 있는 선택기와 영역을 설명하는 간단한 규칙 집합을 만듭니다.

활동을 만들거나 편집할 때:

1. 활동을 열어 의 사전 숨김 옵션을 활성화합니다.
1. **[!UICONTROL 활동 편집]** 드롭다운을 클릭하고 **[!UICONTROL 목표 및 설정 편집]**&#x200B;을 선택합니다.

   ![](assets/content-pre-hiding-3.png)

1. **[!UICONTROL 콘텐츠 사전 숨김]** 메뉴에서 **[!UICONTROL 콘텐츠 사전 숨김 사용]** 옵션을 전환하여 사전 숨김 여부에 관계없이 활동을 선택합니다.

   ![](assets/content-pre-hiding-4.png)

1. **[!UICONTROL 저장 및 닫기]**&#x200B;를 클릭합니다.

활동이 저장되고 활동이 활성화 또는 비활성화되면 각 시작에 대한 페이지 코드를 편집하지 않고 사전 숨김 상태가 실제로 전달하는 것과 일치하도록 규칙 세트가 업데이트됩니다. 방문자 측에서 라이브러리는 각 페이지 로드 시 Adobe CDN에서 규칙 세트를 검색하고 개인화된 콘텐츠가 준비될 때까지 필요한 경우에만 일치하는 요소를 사전에 숨깁니다.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
