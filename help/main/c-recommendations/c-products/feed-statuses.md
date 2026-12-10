---
keywords: 권장 사항 피드, 피드 상태, 업로드 오류, 연결 테스트, 문제 해결
description: '[!DNL Adobe Target] [!DNL Recommendations]에서 피드의 상태를 읽고, 업로드 오류를 이해하고, 일반적인 피드 오류를 수정하는 방법을 알아봅니다.'
title: '[!DNL Target Recommendations]의 피드 상태 및 업로드 오류'
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
hide: true
hidefromtoc: true
exl-id: 2068cbdb-da07-4013-94fe-e28d8c1b4d68
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: ca9a0f01ffff5c8a32c2a9d8d36c18042587c3fa
workflow-type: tm+mt
source-wordcount: '1039'
ht-degree: 4%
---
# 피드 상태 및 업로드 오류 {#feed-statuses}

>[!BEGINSHADEBOX]

**이 페이지에서:** 피드의 상태를 읽고, 업로드 오류를 이해하고, 일반적인 피드 오류를 수정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 피드]** 목록의 피드 상태 및 표시기를 사용하여 피드의 진행 상황을 따릅니다. 피드 만들기에 대한 자세한 내용은 [피드](/help/main/c-recommendations/c-products/feeds.md)를 참조하십시오.

## 피드 상태 {#status}

다음은 피드의 가능한 상태입니다.

| 상태 | 설명 |
|--- |--- |
| **[!UICONTROL 동기화 중]** | 피드 설정 세부 정보가 [!DNL Target]에 저장되고 있습니다. |
| **[!UICONTROL 동기화 실패]** | 피드 설정 세부 정보를 [!DNL Target]에 저장할 수 없습니다. 다시 시도하십시오. |
| **[!UICONTROL 피드 실행 안 함]** | 피드를 만들었지만 예약하지 않았습니다(빈도가 사용 안 함으로 설정됨). |
| 예약 일시: *날짜 및 시간* | 피드가 실행되지 않았지만 지정된 날짜 및 시간에 실행되도록 예약되었습니다. |
| **[!UICONTROL 다운로드 대기 중]** | [!DNL Target]이(가) 피드 파일 다운로드를 준비하는 중입니다. |
| **[!UICONTROL 피드 파일 다운로드]** | [!DNL Target]이(가) 피드 파일을 다운로드하고 있습니다. |
| **[!UICONTROL 항목 가져오기]** | [!DNL Target]이(가) 피드 파일에서 항목을 가져오는 중입니다. |
| 피드를 *시간 내에* 성공적으로 가져옴 | [!DNL Target]이(가) 피드 파일을 콘텐츠 전달 시스템으로 가져왔습니다. 항목 속성에 대한 변경 사항은 콘텐츠 전달 시스템에서 만들어졌으며, 곧 전달된 권장 사항에 반영될 예정입니다. 예상 변경 사항이 표시되지 않으면 다시 시도하여 권장 사항이 포함된 페이지를 새로 고치십시오.<br>참고:<ul><li>항목의 속성에 대한 변경 사항으로 인해 항목이 권장 사항에서 제외되는 경우 제외 사항이 즉시 반영됩니다. 항목이 새로 추가되거나 특성을 변경하면 해당 항목이 권장 사항에서 더 이상 제외되지 *않습니다*. 이 경우 24시간 내에 다음 알고리즘 업데이트가 발생할 때까지 반영되지 않습니다.</li><li>이 상태가 표시되면 업데이트가 **[!UICONTROL 카탈로그 검색]** UI에 아직 반영되지 않았을 수 있습니다. 검색 가능한 카탈로그가 마지막으로 업데이트된 시간을 나타내는 별도의 상태가 **[!UICONTROL 카탈로그 검색]**&#x200B;에 나열됩니다.</li></ul> |
| **[!UICONTROL 부분적으로 가져옴]** | 피드 파일의 일부 행이 업로드되지 않았습니다. [피드가 실패한 이유 확인](#upload-errors)을 참조하세요. |
| **[!UICONTROL 색인화 실패]** | 색인 작업에 실패했습니다. 다시 시도하십시오. |
| **[!UICONTROL 서버를 찾을 수 없음]** | FTP, SFTP 또는 URL 위치가 잘못되었거나 연결할 수 없습니다. |

## 피드가 실패한 이유 확인 {#upload-errors}

피드가 일부 항목만 업로드하거나 가져오지 못하면 **[!UICONTROL 피드]** 목록의 **[!UICONTROL 상태]** 열에 **[!UICONTROL 업로드 실패]**, **[!UICONTROL 파일 구문 분석 실패]** 또는 **[!UICONTROL 부분적으로 가져옴]**&#x200B;이 표시됩니다. 무엇이 잘못되었는지 확인하려면 다음 옵션 중 하나를 사용하십시오.

**옵션 1: 피드 세부 정보를 엽니다**

1. **[!UICONTROL 피드]** 목록에서 **[!UICONTROL 업로드 실패]**, **[!UICONTROL 파일 구문 분석 실패]** 또는 **[!UICONTROL 부분적으로 가져옴]** 상태의 피드를 선택합니다.

   세부 정보 대화 상자에는 마지막 시도 날짜 및 시간, 소스 유형, 피드 파일의 위치 및 파일에 있는 항목 수와 비교하여 가져온 항목 수가 표시됩니다.

1. 부분적으로 가져온 피드의 경우 **[!UICONTROL 실패한 항목 검토]**&#x200B;를 클릭하여 행과 엔터티 ID와 함께 가져오지 못한 항목 및 각 실패의 이유를 표시합니다.

   ![피드 페이지 만들기](../assets/feeds_7.png)

1. 피드의 이전 업로드를 표시하려면 **[!UICONTROL 업로드 기록 보기]**&#x200B;를 클릭하십시오.

1. 조직에서 Coworker에 액세스할 수 있는 경우 **[!UICONTROL Ask for help]**&#x200B;를 클릭하여 오류를 해결하는 데 도움을 받을 수도 있습니다.

   ![피드 페이지 만들기](../assets/feeds_8.png)

**옵션 2: 업로드 기록을 엽니다**

1. **[!UICONTROL 피드]** 목록에서 피드의 **[!UICONTROL 추가 작업]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmallList.svg))을 클릭한 다음 **[!UICONTROL 업로드 기록 보기]**&#x200B;를 선택합니다.

   ![피드 페이지 만들기](../assets/feeds_5.png)

1. 이유를 확인하지 못한 실행에서 **[!UICONTROL 오류 보기]**&#x200B;를 선택하십시오.

   ![피드 페이지 만들기](../assets/feeds_6.png)

1. 조직에서 Coworker에 액세스할 수 있는 경우 **[!UICONTROL Ask for help]**&#x200B;를 클릭하여 오류를 해결하는 데 도움을 받을 수도 있습니다.

이유를 찾으면 **[!UICONTROL 피드 편집]**&#x200B;을 클릭하고 피드 구성 또는 피드 파일을 변경한 다음 **[!UICONTROL 저장]**&#x200B;을 클릭하십시오.

일반적인 오류의 원인을 알아보려면 [피드 업로드 오류 문제 해결](#troubleshoot-upload-errors)을 참조하세요.


## 피드 업로드 오류 문제 해결 {#troubleshoot-upload-errors}

다음 표에는 피드가 업로드하지 못하거나 일부 항목만 가져올 때 발생할 수 있는 오류와 해결 방법이 나와 있습니다.

| 오류 | 솔루션 |
|---|---|
| **파일을 찾을 수 없음(404)** | 피드 URL에서 파일을 찾을 수 없습니다. 파일 경로가 올바르고 파일이 아직 있는지 확인합니다. |
| **액세스 거부됨(403)** | 파일을 호스팅하는 서버가 액세스를 거부했습니다. 파일을 공개적으로 액세스할 수 있는지 또는 [!DNL Target]에서 다운로드할 수 있는지 확인하십시오. |
| **인증 실패(401 또는 자격 증명)** | [!DNL Target]이(가) 파일을 호스팅하는 서버에 로그인할 수 없습니다. 피드의 사용자 이름 및 암호를 업데이트합니다. |
| **서버를 찾을 수 없음(DNS)** | 서버 주소를 찾을 수 없습니다. 피드 URL에서 호스트 이름을 확인합니다. |
| **연결이 거부되었거나 시간 초과되었습니다** | [!DNL Target]이(가) 파일을 호스팅하는 서버에 연결할 수 없습니다. 서버가 온라인 상태이고 연결을 허용하는지 확인하십시오. |
| **고객 서버 오류** | 파일을 호스팅하는 서버에서 오류를 반환했습니다. 서버가 올바르게 작동하는지 확인합니다. |
| **FTP 또는 FTPS를 다운로드하지 못했습니다** | [!DNL Target]이(가) FTP 서버에서 파일을 다운로드할 수 없습니다. FTP 호스트, 파일 경로 및 자격 증명을 확인합니다. |
| **파일을 검색할 수 없습니다** | [!DNL Target]에서 파일을 검색할 수 없습니다. 피드 URL이 올바르고 연결 가능한지 확인하십시오. |
| **지원되지 않는 파일 형식** | 파일이 지원되는 형식이 아닙니다. 피드는 CSV 또는 [!DNL Google Product Feed] 파일이어야 합니다. |
| **헤더가 없거나 잘못되었습니다.** | 머리글 행이 누락되었거나 완전하지 않습니다. 첫 번째 줄에 필요한 열 이름이 모두 포함되어 있는지 확인합니다. [CSV 형식](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA)을 참조하세요. |
| **FTP 폴더를 찾을 수 없음** | 피드 설정에서 FTP 폴더를 찾을 수 없습니다. 폴더 경로를 확인합니다. |
| **Analytics 분류를 찾을 수 없음** | [!DNL Target]에서 피드가 사용하는 [!DNL Analytics] 분류를 찾을 수 없습니다. 피드 설정에서 분류를 확인합니다. |
| **부분적으로 가져옴** | 일부 행이 잘못되어 건너뛰었으므로 [!DNL Recommendations]에서 일부 항목을 누락할 수 있습니다. 실패한 항목을 검토한 다음 소스 파일을 수정하십시오. [CSV 형식](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA)을 참조하세요. |
| **플러시 실패** | 피드를 저장하는 동안 [!DNL Adobe]측에서 문제가 발생했습니다. 고객 지원 티켓을 만듭니다. |
| **다른 오류** | 조직에서 Coworker에 액세스할 수 있는 경우 **[!UICONTROL 동료에게 도움을 요청하십시오]**&#x200B;을(를) 클릭하여 오류를 해결하십시오. |

문제를 해결한 후 피드를 편집하고 **[!UICONTROL 연결 테스트]**&#x200B;를 사용하여 [!DNL Target]이(가) 피드에 연결할 수 있는지 확인한 다음 피드를 저장합니다.
