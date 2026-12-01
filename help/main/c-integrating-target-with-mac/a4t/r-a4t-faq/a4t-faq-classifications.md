---
keywords: faq;자주 묻는 질문;analytics for target;a4T;분류;분류;분류 가져오기;post-tnt-action;이벤트 코드
description: 분류 및 [!UICONTROL Analytics for Target] (A4T) 사용에 대한 질문에 대한 답변을 찾아보십시오.
title: A4T를 사용하는 분류에 대한 정보는 어디에서 찾을 수 있습니까?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '336'
ht-degree: 25%
---
# 분류 - A4T FAQ

이 주제에서는 분류와 [!DNL Analytics]을(를) [!DNL Target]&#x200B;(A4T)의 보고 소스로 사용하는 것과 관련하여 자주 묻는 질문에 대한 답변을 제공합니다.

## [!UICONTROL 분류 가져오기]를 사용하여 분류를 다운로드한 후 post-tnt-action 값을 활동 이름과 일치시키는 방법은 무엇입니까? {#section_6045DAC488B248418F430E663C38D001}

+++답변
관리 도구 [분류 가져오기](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=ko)에서 A4T/TNT 문자열에 대한 분류를 다운로드할 수 있습니다. 변수는 내보내기 목록에서 &quot;TNT&quot;라고 합니다. 다운로드한 데이터에는 활동, 경험 등을 위한 친숙한 이름이 포함되어 있습니다.

이 조회 파일은 [!DNL Adobe]의 클릭스트림 데이터 피드를 받는 고객에게 유용합니다. 이 파일에는 `post_tnt` 및 `post_tnt_action` 열을 위한 친숙한 이름이 있습니다.

표준 [!UICONTROL A/B 테스트] 및 [!UICONTROL 경험 타깃팅]&#x200B;(XT) 활동의 경우 TNT 문자열 형식은 다음과 같습니다.

```
activityID:experienceID:targettype|event
```

[!UICONTROL 자동 할당] 및 [!UICONTROL 자동 타겟] 활동의 경우 TNT 문자열의 형식은 다음과 같습니다.

```
activityId:experienceId:targettype:algorithmId|event
```

* `targettype` = `targettype` 및 `algorithmId`은(는) [!UICONTROL 자동 할당] 및 [!UICONTROL 자동 타겟] 활동에 사용되는 내부 식별자입니다.
* Event = 0은 경험 입장을 나타냅니다.
* Event = 1은 경험 방문을 나타냅니다.
* Event = 2는 활동 노출을 나타냅니다.
* 이벤트 = 3-32766은 분석 성공 지표 ID를 나타냅니다.
* Event = 32767은 활동 전환을 나타냅니다.
* 이벤트 -1 또는 65535은 사용자가 활동 또는 경험에서 제거되었음을 나타냅니다. 이러한 상황은 방문자가 전환할 때 자주 발생합니다. 방문자가 경험에서 해제되어 이제 다른 경험을 사용할 수 있습니다.

[브라우저 가져오기](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=ko) 또는 [FTP 가져오기](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=ko)를 사용하여 UI에서 자주 분류 파일을 가져올 수 있습니다. 엔지니어링 서비스에 참여하여 클릭스트림 데이터 피드와 함께 조회 테이블로서 이 파일을 얻을 수도 있습니다.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
