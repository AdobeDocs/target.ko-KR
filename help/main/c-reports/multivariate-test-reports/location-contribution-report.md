---
keywords: mvt;다변량 테스트;위치 기여도 보고서
description: 각 요소 및 각 오퍼의 성과를 보여 주는 Adobe [!DNL Target] [!UICONTROL 경험 타깃팅] 활동에 대한 위치 기여도 보고서를 사용하는 방법에 대해 알아봅니다.
title: '[!UICONTROL 다변량 테스트] 활동에 대해 [!UICONTROL 위치 기여도] 보고서를 사용하려면 어떻게 해야 합니까?'
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 10%
---
# [!UICONTROL 위치 기여도] 보고서(MVT) {#location-contribution-report}

>[!BEGINSHADEBOX]

**이 페이지에서:** 요소 테이블 및 오퍼 테이블을 포함한 다변량 테스트의 **[!UICONTROL 위치 기여도]** 보고서를 읽는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 위치 기여도]** 보고서는 MVT(다변량 테스트) 활동의 각 요소 및 각 오퍼의 성과를 보여줍니다. 보고서의 상단에는 보고서에 사용된 지표, 시작 및 종료 날짜, 그리고 대상이 표시됩니다. 이러한 요소는 변경할 수 있습니다.

보고서를 표시하려면 활동의 **[!UICONTROL 보고서]** 탭에서 **[!UICONTROL 위치 기여도]**( ![위치 기여도 아이콘](/help/main/assets/icons/LocationContribution.svg)) 아이콘을 클릭하십시오. 다른 보기와 보고서는 [보고서 표시](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)를 참조하십시오.

## 고려 사항

**[!UICONTROL 위치 기여도]** 보고서를 사용할 때는 다음 정보를 참고하십시오.

* 대상 및 지표 선택기는 [!DNL Analytics]이(가) 보고 소스로 사용(A4T)되는 경우에만 사용할 수 있습니다.
* 활동이 **[!UICONTROL Analytics를 보고 소스로 사용]**(A4T)하도록 구성된 경우에도 보고서에 대한 데이터를 [!DNL Target] 백엔드에서 가져옵니다.
* [!DNL Target] 계정 수준에서 다른 기본 환경이 정의된 경우에도 보고서 데이터를 &quot;프로덕션&quot; 환경에 대해 가져옵니다.

## 보고서 테이블

**[!UICONTROL 위치 기여도]** 보고서에 두 개의 테이블이 포함되어 있습니다.

### 요소 테이블

첫 번째 표는 각 요소의 상대적인 영향을 보여줍니다. 오퍼를 추가한 요소 중 가장 많은 전환을 초래하는 요소를 보여 줍니다.

![영향 차트와 요소 테이블이 포함된 위치 기여도 보고서](/help/main/c-reports/assets/locationcontributiontop.png)

### 오퍼 테이블

두 번째 표는 오퍼 수준의 보고서를 보여줍니다. 각 요소에 있는 각 오퍼의 전환율, 상승도 및 신뢰도를 보여줍니다. 이 테이블은 가장 성공적인 오퍼를 결정하는 데 도움이 됩니다. 두 번째 열에는 오퍼와 하나의 표준화에 대해 선택한 지표(전환율, RPV, AOV, 주문 또는 참여 지표)의 값이 표시됩니다.

![오퍼 테이블이 포함된 위치 기여도 보고서](/help/main/c-reports/assets/locationcontributionbottom.png)

## 교육 비디오: MVT 테스트 만들기

이 비디오에서는 안내가 있는 [!DNL Target] 3단계 워크플로우를 사용하여 다변량 테스트를 만드는 방법을 보여 줍니다. **[!UICONTROL 위치 기여도]** 보고서는 8시 45분부터 설명되어 있습니다.

>[!VIDEO](https://video.tv.adobe.com/v/30528?captions=kor)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
