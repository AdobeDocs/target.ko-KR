---
keywords: faq;자주 묻는 질문;analytics for target;a4T;분류;분류;분류 가져오기;post-tnt-action;이벤트 코드
description: 분류 및 [!UICONTROL Analytics for Target] (A4T) 사용에 대한 질문에 대한 답변을 찾아보십시오.
title: 분류 - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 7%
---
# 분류 - A4T FAQ {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Target]&#x200B;(A4T)에 대해 [!DNL Analytics]의 분류를 사용하여 `post_tnt_action` 값을 활동 이름과 일치시키는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 분류 가져오기]**&#x200B;를 사용하여 분류를 다운로드한 후 `post_tnt_action` 값을 활동 이름과 일치시킬 수 있습니다. 이 페이지에서는 TNT 문자열의 생성 방법과 형식을 설명합니다.

## 분류 다운로드

A4T/TNT 문자열에 대한 분류는 관리 도구 [분류 가져오기](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=ko)에서 다운로드할 수 있습니다. 변수는 내보내기 목록에서 &quot;TNT&quot;라고 합니다. 다운로드한 데이터에는 활동, 경험 등에 대한 친숙한 이름이 포함됩니다.

이 조회 파일은 [!DNL Adobe]의 클릭스트림 데이터 피드를 받는 고객에게 유용합니다. 이 파일에는 `post_tnt` 및 `post_tnt_action` 열을 위한 친숙한 이름이 있습니다.

## TNT 문자열 형식 {#tnt-string-format}

TNT 문자열의 형식은 활동 유형에 따라 다릅니다.

| 활동 유형 | 형식 |
|---|---|
| 표준 **[!UICONTROL A/B 테스트]** 및 **[!UICONTROL 경험 타깃팅]**(XT) | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]** | `activityId:experienceId:targettype:algorithmId\|event` |

`targettype` 및 `algorithmId` 값은 **[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]** 활동에 사용되는 내부 식별자입니다.

`event` 값은 다음 중 하나입니다.

| 이벤트 | 의미 |
|---|---|
| 0 | 경험 입구입니다. |
| 1 | 경험 방문. |
| 2 | 활동 노출 횟수. |
| 3-32766 | [!DNL Analytics] 성공 지표 ID입니다. |
| 32767 | 활동 전환. |
| -1 또는 65535 | 사용자는 활동 또는 경험에서 제거됩니다. 이러한 상황은 방문자가 전환할 때 자주 발생합니다. 방문자가 경험에서 해제되어 이제 다른 경험을 사용할 수 있습니다. |

## 분류 파일 가져오기

[브라우저 가져오기](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=ko) 또는 [FTP 가져오기](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=ko)를 사용하여 UI에서 자주 분류 파일을 가져올 수 있습니다. 또한 엔지니어링 서비스를 사용하여 클릭스트림 데이터 피드와 함께 조회 테이블로서 파일을 가져올 수 있습니다.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
