---
keywords: 보고서;보고서 다운로드;csv;성공 지표;주문 세부 사항
description: Excel, Access 또는 기타 데이터 분석 프로그램으로 빠르게 가져올 수 있도록 Adobe [!DNL Target] 활동의 데이터를 CVS 형식으로 다운로드하는 방법에 대해 알아봅니다.
title: 보고서 데이터를 CSV 파일로 다운로드하려면 어떻게 합니까?
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 16%
---
# CSV 파일로 데이터 다운로드 {#download-csv}

>[!BEGINSHADEBOX]

**이 페이지에서:** CSV 형식으로 보고서 데이터를 다운로드하는 방법, 내보낸 각 보고서에 포함된 내용 및 적용되는 제한 사항에 대해 알아봅니다.

>[!ENDSHADEBOX]

보고서 데이터를 .csv 형식으로 다운로드하면 [!DNL Excel], [!DNL Access] 또는 다른 데이터 분석 프로그램으로 빠르게 가져올 수 있습니다.

## 모범 사례

* 순서를 기록하려면 `orderTotal` 매개 변수를 전달하십시오.
* `ProductPurchasedId` mbox 매개 변수를 통해 전달된 값은 **[!UICONTROL 주문 세부 사항]** 보고서에 나열됩니다.
* 중복 주문이 자동으로 무시되도록 `orderID` 및 `orderTotal`을(를) 포함하십시오.

## 주의 사항 {#section_49B9590904A645B18E694B4EFFFC1DEF}

**[!UICONTROL 다운로드]** 옵션에 다음 경고가 적용됩니다.

| 주의 사항 | 세부 사항 |
|--- |--- |
| 다운로드 가능한 보고서 | **[!UICONTROL A/B 테스트]**, **[!UICONTROL Automated Personalization]**, **[!UICONTROL 경험 타깃팅]** 및 **[!UICONTROL 다변량]** 활동에 대한 보고서를 모두 다운로드할 수 있습니다. **[!UICONTROL 권장 사항]** 활동에 대한 **[!UICONTROL 성공 지표]** 보고서를 다운로드할 수 없습니다. |
| 데이터가 없는 경험 | 연결된 데이터가 없는 경험은 다운로드한 보고서에 기록되지 않습니다. |
| 대상 | [!DNL Target] 보고 UI에 적용된 대상은 다운로드된 보고서로 이전되지 않습니다. |
| 여러 지표 | 활동이 둘 이상의 지표를 사용하는 경우 .csv 파일로 다운로드하기 위해 생성된 보고서가 일관성이 없습니다. 다운로드 가능한 보고서는 보고서 설정만 기반으로 생성되며 사용된 다른 지표에 대해 동일한 값을 고려합니다. 진실의 원본은 항상 [!DNL Target] UI에 표시되는 보고서입니다. |

## 보고서 다운로드

두 개의 보고서를 다운로드할 수 있습니다. 수행할 분석과 일치하는 항목을 선택합니다.

1. **[!UICONTROL 활동]**&#x200B;을 클릭한 다음, 목록에서 원하는 활동을 클릭합니다. 긴 활동 목록을 필터링하려면 [보고서 표시](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)를 참조하세요.
1. **[!UICONTROL 보고서]** 탭을 클릭합니다.
1. **[!UICONTROL 다운로드]**( ![다운로드 아이콘](/help/main/assets/icons/Download.svg)) 아이콘을 클릭한 다음 [!DNL Excel] 및 기타 도구에서 분석할 수 있도록 다운로드할 보고서 유형을 선택하십시오.

   * [**[!UICONTROL 보고서를 CSV로 내보내기]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL 주문 세부 사항을 CSV로 내보내기]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

   ![메뉴 다운로드](assets/download.png)

## [!UICONTROL 보고서를 CSV로 내보내기] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

**[!UICONTROL 성공 지표]** 보고서는 [!DNL Target] UI에서 사용할 수 없는 다음 지표와 성공 지표에 대한 정보를 제공합니다.

* 평균 전환 시간(시간)을 표시합니다. 이 값은 평균 방문자가 전환 지점에 도달하는 데 걸리는 시간을 보여 줍니다.
* 오프라인 통계 신뢰도 계산에 대한 매출의 합계, 제곱.

활동이 끝날 때까지 데이터가 저장됩니다.

>[!NOTE]
>
>CSV 보고서에는 원시 데이터만 포함됩니다. 방문자당 수입, 상승도 또는 A/B 테스트에 사용되는 신뢰도와 같은 계산된 지표는 포함되지 않습니다. 이러한 지표를 계산하려면 [!DNL Target] [Complete Confidence Calculator](/help/main/assets/complete_confidence_calculator.xlsx) Excel 파일을 다운로드하고 활동의 값을 입력하거나, [A/Bn 테스트의 통계 계산](/help/main/c-reports/statistical-methodology/statistical-calculations.md)을 검토하십시오.

## [!UICONTROL 주문 세부 사항을 CSV로 내보내기] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

**[!UICONTROL 주문 세부 사항]** 보고서에서 주문에 대한 정보를 제공합니다. 주문이 있는 경우에만 가능합니다. 다음 표에서는 포함된 정보에 대해 설명합니다.

| 정보 | 세부 사항 |
|--- |--- |
| 주문 날짜 및 시간 | 주문이 이루어진 날짜와 시간. |
| 주문 금액 | 주문 mbox를 삽입한 경우 사용할 수 있습니다. |
| 주문 플래그 | 중복 또는 예외적인 주문을 나타냅니다. 주문이 예외로 플래그가 지정된 시기를 결정하는 규칙에 대해서는 [예외적인 값 제외](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values)를 참조하십시오. |
| 제품 ID | 쉼표로 연결된 제품 ID의 총 길이는 255자를 초과할 수 없습니다. 그렇지 않으면 ID가 보고서에 제대로 표시되지 않습니다. 예를 들어 주문에 ID가 &quot;aa, bb&quot;인 제품이 있다면 총 길이는 &quot;aa,bb&quot; = 5입니다. |
| 경험 | **[!UICONTROL A/B 테스트]**, **[!UICONTROL 경험 타깃팅]**(XT) 및 **[!UICONTROL 다변량 테스트]**(MVT) 활동에 대한 **[!UICONTROL 주문 세부 사항]** 보고서에서 **[!UICONTROL 경험]** 열에 경험 `localId`이(가) 포함됩니다. 이것은 오퍼 토큰에 있는 `$campaign.recipe.id`의 값 출력입니다.<br>**[!UICONTROL Automated Personalization &#x200B;]**(AP) 활동에&#x200B;**[!UICONTROL &#x200B;경험&#x200B;]**&#x200B;열이 없습니다.**[!UICONTROL &#x200B;알고리즘 이름&#x200B;]**&#x200B;열은 [!DNL Target]의 다른 곳에 표시된 대로 &quot;통제&quot; 및 &quot;타깃팅된&quot; 용어로 대체되었습니다.<br>**[!UICONTROL 권장 사항]** 활동은 영향을 받지 않았습니다. |

>[!NOTE]
>
>* 주문 보고서 데이터에는 기본 환경(호스트 그룹)의 경우는 4주, 비기본 환경의 경우는 2주 동안의 데이터가 포함됩니다.
>* **[!UICONTROL 증분 카운트로 설정된 매출 지표는 동일한 방문자가 수행한 첫 번째 주문에 대해서만 사용자를 활동에 보관]** 로그 순서 세부 정보를 기록합니다. 모든 후속 주문은 전환 수를 증가시키지만 RPV, AOV 또는 매출에는 매출을 추가하지 않으며 **[!UICONTROL 주문 세부 사항]** 보고서에 포함되지 않습니다.


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
