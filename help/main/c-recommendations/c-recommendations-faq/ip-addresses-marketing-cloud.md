---
keywords: IP 주소, IP 주소, 허용 목록, 허용 목록, 방화벽, recs, 피드, 서버, adobe marketing cloud, 권장 사항
description: '[!DNL Target] 권장 사항 피드 처리 서버에서 사용된 IP 주소 목록을 보고 Adobe 서버에서 시작된 IP 주소를 허용하도록 방화벽을 구성할 수 있습니다.'
title: 추천 피드-처리 서버에서 사용하는 IP 주소는 무엇입니까?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Recommendations
role: Admin
level: Intermediate
exl-id: a666cfc4-ed74-44e8-9ff5-212e4fd65c03
TQID: 'https://experienceleague.adobe.com/-EhfjK6jTuHX33utQig-XYhf-nzkWlxb58VRmK9fLWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '193'
ht-degree: 19%
---
# [!DNL Recommendations] 피드 처리 서버에서 사용하는 IP 주소 {#recs-ip-addresses}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target] [!DNL Recommendations] 피드 처리 서버에서 사용하는 IP 주소를 찾아 [!DNL Adobe] 서버에서 시작된 IP 주소를 허용하는 방화벽을 구성하십시오.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>[!DNL Target] 팀은 현재 [!DNL Recommendations] 피드를 다운로드하기 위해 NAT 게이트웨이 주소를 업데이트하는 중입니다. IP 허용 목록에 추가가 구현되면 다음의 새로운 AWS 호스트를 배포합니다. 기존 호스트는 2024년 6월 30일에 폐기될 예정입니다. 원활한 전환을 위해 9개의 주소를 모두 허용 목록에 추가하다합니다. 기존 주소를 제거해야 할 긴급성은 없습니다.

[!DNL Target] **[!UICONTROL 권장 사항]** 활동에서는 고객의 FTP 서버에 액세스할 때 다음 AWS 호스트를 사용합니다.

**새 호스트**:

| 위치 | 호스트 |
| --- | --- |
| 오레곤 | `52.40.124.129` |
| 오레곤 | `54.148.219.69` |
| 오레곤 | `54.189.208.212` |
| 오레곤 | `44.230.236.35` |
| 오레곤 | `54.190.78.243` |
| 오레곤 | `52.41.73.133` |

**기존 호스트**:

| 위치 | 호스트 |
| --- | --- |
| 오레곤 | `44.241.237.28` |
| 오레곤 | `44.232.167.82` |
| 오레곤 | `52.41.252.205` |

[!DNL Target] **[!UICONTROL 권장 사항]** API도 동일한 AWS 호스트를 사용합니다.
