---
keywords: 타깃팅;트래픽 소스;트래픽 소스 타깃팅;검색 엔진 타깃팅;검색 엔진;랜딩 페이지;랜딩 페이지 타깃팅;참조 랜딩 페이지
description: 사이트를 안내하는 검색 엔진 또는 랜딩 페이지에 따라 방문자를 타깃팅하는 대상을 Adobe Target에서 만드는 방법을 알아봅니다.
title: 트래픽 소스
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 61902d29-36ea-4d9a-8650-f6f6690a545b
TQID: https://experienceleague.adobe.com/rRGb2gG1f43Y3lapuZlQMdVYx7cc-fe1IMCjLS2km5I
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '261'
ht-degree: 12%
---
# 트래픽 소스 {#traffic-sources}

>[!BEGINSHADEBOX]

**이 페이지에서:** 사이트에 참조되는 검색 엔진 또는 랜딩 페이지에 따라 방문자를 타깃팅하는 대상을 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target]에 있는 대상 빌더의 [!UICONTROL 트래픽 소스] 범주는 사이트 방문 시 검색 엔진 또는 참조 랜딩 페이지에 따라 방문자를 타깃팅합니다. 참조 랜딩 페이지는 이 세션에서 현재 사이트에 도달하기 위해 방문자가 클릭했던 페이지입니다. 예를 들어 방문자가 Google에서 광고를 클릭하여 `adobe.com` 홈 페이지로 이어지는 경우 참조 랜딩 페이지는 `google.com`입니다.

여러 트래픽 소스를 결합하여 복잡한 타깃팅 규칙을 만들 수 있습니다.

1. [!DNL Target] 인터페이스에서 **[!UICONTROL 대상]** > **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.
1. 대상자의 이름을 지정하고 선택적 설명을 추가합니다.
1. **[!UICONTROL 트래픽 소스]**&#x200B;를 대상 빌더 창으로 끌어다 놓습니다.

   대상 빌더의 ![트래픽 소스 범주](assets/target_traffic_source.png)

1. **[!UICONTROL 선택]**&#x200B;을 클릭하고 다음 옵션 중 하나를 선택합니다.

   * **[!UICONTROL Baidu에서]**
   * **[!UICONTROL Bing에서]**
   * **[!UICONTROL Google에서]**
   * **[!UICONTROL Yahoo에서]**
   * **[!UICONTROL 참조 랜딩 페이지: URL]**
   * **[!UICONTROL 참조 랜딩 페이지: 도메인]**
   * **[!UICONTROL 랜딩 페이지 참조: 쿼리]**

   선택에 따라 추가 정보(평가기 및 값)가 필요할 수 있습니다.

   대상 빌더의 ![트래픽 소스 범주](assets/target_traffic_source_2.png)

1. (선택 사항) 대상에 대한 추가 규칙을 설정합니다.
1. **[!UICONTROL 완료를 클릭합니다]**.

## 교육 비디오 {#training-video}

+++ 대상자 만들기

이 비디오에는 대상 카테고리 사용에 대한 정보가 포함되어 있습니다.

* 대상자 만들기
* 대상 카테고리 정의

>[!VIDEO](https://video.tv.adobe.com/v/3507775?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}
