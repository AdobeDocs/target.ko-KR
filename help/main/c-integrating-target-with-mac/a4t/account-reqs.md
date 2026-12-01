---
keywords: Analytics를 보고 소스로 사용;a4t;A4T;요구 사항
description: A4T(Analytics for [!DNL Target])를 사용하여 Adobe [!DNL Target]에서 Adobe Analytics 기반 활동을 만드는 데 필요한 사용자 계정 요구 사항을 구성하는 방법에 대해 알아봅니다.
title: 사용자 권한 요구 사항
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 6%
---
# 사용자 권한 요구 사항 {#a4t-permissions}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]&#x200B;(A4T)에서 [!DNL Adobe Analytics] 기반 활동을 만들기 위한 사용자 계정 요구 사항에 대해 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Target]에서 [!DNL Analytics] 기반 활동을 만들려면 [!DNL Analytics] 사용자 계정과 [!DNL Target] 사용자 계정이 모두 필요합니다. [!DNL Analytics] 활동이 정의된 경우 보고서 세트를 선택하려면 먼저 두 계정을 구성해야 합니다. 다음 표에는 요구 사항과 그 다음 섹션에서는 요구 사항을 충족하는 방법에 대해 설명합니다.

| 제품 | 요구 사항 |
|---|---|
| [!DNL Adobe Experience Cloud] | [!DNL Analytics] 및 [!DNL Target] 사용자 계정이 Adobe ID에 연결되어 있으며 사용자는 [!DNL Analytics] 및 [!DNL Target]에 액세스할 수 있는 하나 이상의 [!DNL Experience Cloud] 그룹의 구성원입니다. |
| [!DNL Adobe Analytics] | 사용자에게 보고서 세트에 대한 액세스 권한이 있고 [!DNL Web Services Access] 그룹에 대한 액세스 권한이 부여되었습니다. |
| [!DNL Adobe Target] | 추가적인 권한이 필요하지 않습니다. |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

다음 작업은 사용자 계정을 연결하고 그룹 멤버십을 설정합니다. [!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com)에서 완료하십시오.

### Adobe ID에 솔루션 계정 연결

[!DNL Analytics] 및 [!DNL Target] 사용자 계정이 Adobe ID에 연결되어 있어야 합니다.

자세한 내용은 [조직 및 계정 연결](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=ko)을 참조하세요.

### Experience Cloud 그룹 멤버십 구성

사용자는 [!DNL Analytics] 및 [!DNL Target]에 대한 액세스 권한이 있는 하나 이상의 [!DNL Experience Cloud] 그룹의 구성원이어야 합니다.

자세한 내용은 [Experience Cloud 사용자 및 제품 관리](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html?lang=ko)를 참조하십시오.

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

지정된 보고서 세트에서 A4T를 사용하려면 사용자에게 해당 보고서 세트에 대한 액세스 권한이 있어야 하며 [!DNL Web Services Access] 그룹에 액세스 권한을 부여해야 합니다. 다음 단계에서는 보고서 세트 액세스를 확인하고 그룹 액세스를 구성합니다.

1. **[!UICONTROL Admin Console]**&#x200B;에서 **[!DNL Analytics]** 제품 프로필을 클릭한 다음 **[!UICONTROL 권한]** 탭을 클릭합니다. 탭에는 프로필이 액세스할 수 있는 보고서 세트가 나열됩니다.

1. [!DNL Target]에서 사용할 보고서 세트가 사용자의 제품 프로필에 나열된 보고서 세트 중 하나인지 확인하십시오.

   다음 그림은 모든 보고서 세트에 액세스할 수 있는 제품 프로필을 보여 줍니다.

   ![Admin Console 권한 탭](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. **[!UICONTROL 웹 서비스 액세스]** 그룹에 대한 액세스를 구성하십시오. [!DNL Target]의 보고 소스로 [!DNL Analytics]을(를) 사용하려면 이 액세스가 필요합니다.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
