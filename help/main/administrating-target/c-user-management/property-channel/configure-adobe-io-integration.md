---
keywords: 통합;역할;사용자 권한;Admin Console
description: Adobe Target에서 원하는 역할을 가진 모든 작업 공간에 기존 Adobe I/O 통합 액세스 권한을 부여하는 방법을 알아봅니다.
title: 작업 영역에 Adobe I/O 통합 액세스 권한을 부여하고 역할 할당
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '397'
ht-degree: 16%
---
# 작업 영역에 Adobe I/O 통합 액세스 권한을 부여하고 역할 할당 {#grant-io-access}

>[!BEGINSHADEBOX]

**이 페이지에서:** 조직의 작업 영역에 기존 Adobe I/O 통합 액세스 권한을 부여하고 [!DNL Target Premium]에서 역할을 할당하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 엔터프라이즈 권한]**&#x200B;을 통해 [!DNL Target] 고객은 단일 조직을 사용할 수 있지만 여러 팀 또는 워크플로우를 위한 작업 공간으로 나눌 수 있습니다. 이 기능을 사용하면 팀 간의 최적화 프로그램을 효율적으로 확장할 수 있습니다.

>[!NOTE]
>
>속성 및 권한 기능은 [Target Premium](/help/main/c-intro/intro.md#premium) 솔루션의 일부로 사용할 수 있습니다. 이 기능은 [!DNL Target Premium] 라이센스가 없는 [!DNL Target Standard]에서는 사용할 수 없습니다.

## 조치 필요 {#action-needed}

현재 모든 작업 영역의 리소스(활동, 대상, 제안 및 보고)에서 CRUD 운영을 위해 API를 사용하는 고객은 사용 사례에 따라 원하는 역할을 가진 모든 작업 영역에 기존 Adobe I/O 통합 액세스 권한을 부여해야 합니다. 이렇게 하려면 [!DNL Adobe Admin Console]에서 각 [!DNL Target] **[!UICONTROL 제품 프로필]**&#x200B;을 선택하고 **[!UICONTROL 통합]** 탭에 통합을 추가하십시오. 9월 릴리스 이전에는 **[!UICONTROL 제품 역할]** 드롭다운 목록에서 선택한 사항과 관계없이, **[!UICONTROL 승인자]** 액세스 권한으로 모든 통합이 작동했습니다. 이제 원하는 역할을 선택할 수 있습니다.

>[!NOTE]
>
>이 작업이 수행되지 않으면 [!DNL Target] 2019년 9월 릴리스 이후 액세스 제어가 활성화되고 액세스가 기본 작업 영역으로 제한됩니다. (현재 조직이 설정된 방식) 통합을 미리 설정해도 부작용이 없으므로 이 변경이 빨리 수행될수록 좋습니다. 조직의 작업 영역 수에 따라 이 프로세스는 몇 번의 클릭만으로 원하는 역할을 가진 작업 영역에 기존 통합을 추가할 수 있습니다.

## 액세스 권한 부여 및 역할 할당 {#grant-access}

1. **[Adobe Admin Console](https://adminconsole.adobe.com)**&#x200B;을(를) 엽니다.

1. **[!UICONTROL 제품]** 탭을 클릭한 다음 원하는 제품의 이름을 선택합니다.

   ![Adobe Admin Console에서 제품 선택](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. 원하는 작업 영역(제품 프로필)을 선택합니다.

   ![제품 프로필 선택](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. **[!UICONTROL 통합]** 탭을 클릭합니다.

1. (조건부) 새 통합을 추가하려면 **[!UICONTROL 통합 추가]**&#x200B;를 클릭하고 원하는 통합을 선택한 다음 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

1. **[!UICONTROL 제품 역할]** 드롭다운 목록에서 해당 작업 영역에 대해 원하는 역할을 선택합니다. 각 역할에 대한 설명은 [용어 및 정의](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)를 참조하십시오.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
