---
keywords: 허용 목록에 추가하다;원격 오퍼;관리;URL 패턴;활동;오퍼;regex
description: Adobe Target 관리 섹션에서 유효성 검사 동작 및 계정 전체 범위를 포함하여 원격 오퍼에 대한 허용 목록에추가된 URL을 보고, 검색하고, 추가하고, 삭제하는 방법에 대해 알아봅니다.
title: 허용 목록에추가된 URL
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
# 허용 목록에추가된 URL {#allowlisted-urls}

>[!BEGINSHADEBOX]

**이 페이지에서:** 원격 오퍼에 대한 허용 목록에추가된 URL 패턴을 보고 검색하고 추가하고 삭제하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

허용 목록에추가된 URL은 원격 또는 리디렉션 오퍼가 사용되는 경우를 포함하여 조직에서 [!DNL Adobe Target] 경험을 만들고 실행할 수 있는 신뢰할 수 있는 URL 패턴을 정의합니다. 이 목록은 [호스트 관리](/help/main/administrating-target/hosts.md) 및 [환경](/help/main/administrating-target/environments.md)과(와) 함께 작동하지만, 특히 허용된 원격 오퍼 URL 패턴 및 관련 유효성 검사에 적용됩니다.

허용 목록에추가된 URL을 관리하려면 **[!UICONTROL 관리]** > **[!UICONTROL 허용 목록에추가된 URL]**&#x200B;을 클릭하세요.

![URL 목록, 검색 필드 및 URL 컨트롤 추가를 표시하는 허용 목록에추가된 URL 페이지](../administrating-target/assets/allowlist-1.png)

## 허용 목록에추가된 URL 관리 {#add-url}

기본 표에는 단일 열에 있는 각 허용 목록에추가된 패턴이 나열되어 있습니다. 지원되는 항목에는 정확한 URL, 와일드카드 경로 또는 조직이 원격 경험에 대해 허용하는 기타 패턴 형식이 포함될 수 있습니다.

URL을 추가하려면:

1. **[!UICONTROL URL 추가]**&#x200B;를 클릭합니다.

   ![](../administrating-target/assets/allowlist-2.png)

1. 대화 상자에서 조직이 허용해야 하는 URL 또는 패턴을 입력합니다.

   ![](../administrating-target/assets/allowlist-3.png)

1. 변경 사항을 저장합니다.

   패턴이 허용 목록에추가된으로 제공되면 사용자는 다른 [!DNL Target] 규칙에 따라 해당 URL을 사용하는 활동 및 오퍼를 만들거나 실행할 수 있습니다.

목록을 검색하려면 **[!UICONTROL URL 검색]** 필드를 사용하여 테이블을 필터링하십시오.

URL을 삭제하려면 더 이상 필요하지 않은 패턴의 행을 찾아 ![삭제](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg) 아이콘을 클릭합니다.

![](../administrating-target/assets/allowlist-4.png)
