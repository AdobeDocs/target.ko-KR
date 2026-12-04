---
keywords: Target;보고서;보고서 설정;여러 지표;지표;표시된 지표;숨겨진 지표
description: Adobe Target을 사용하여 보고서에서 볼 여러 지표를 선택하는 방법을 알아봅니다.
title: 보고서에서 여러 지표를 보려면 어떻게 합니까?
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 17%
---
# 보고서에서 여러 지표 보기 {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**이 페이지에서:** 보고서에 표시할 여러 지표를 선택하는 방법과 표 및 그래프 보기에서 지표를 보는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target] 보고서에서 보려는 여러 지표를 선택할 수 있습니다. 선택한 지표는 보고서의 **[!UICONTROL 테이블 보기]** 및 **[!UICONTROL 그래프 보기]**&#x200B;에 모두 표시됩니다.

## 고려 사항

보고서에서 여러 지표로 작업할 때는 다음 정보를 유념하십시오.

* 여러 지표를 보는 기능은 [A/B 테스트](/help/main/c-activities/t-test-ab/test-ab.md), [자동 할당](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), [자동 타겟](/help/main/c-activities/auto-target/auto-target-to-optimize.md) 및 [경험 타깃팅](/help/main/c-activities/t-experience-target/experience-target.md)(XT) 활동에만 사용할 수 있습니다.
* [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md)(A4T)을 사용하는 활동에 대한 보고서에 20개 이상의 지표를 추가할 수 없습니다. A4T를 사용하는 *not*&#x200B;하는 활동의 경우 활동에 있는 수만큼 보고서에 추가할 수 있습니다.
* 여러 지표를 선택한 경우 [다운로드 옵션](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)을 사용하여 보고서를 CSV로 다운로드할 수 없습니다. **[!UICONTROL 다운로드]** 옵션을 활성화하려면 단일 지표를 선택해야 합니다.
* 2015년 7월 [!DNL Target] 릴리스(2015년 7월 30일) 이전에 생성된 활동에 대해 여러 지표를 볼 수 없습니다.

## 지표 선택 {#select-multiple-metrics}

표시할 지표는 보고서의 **[!UICONTROL 보고서 지표]** 드롭다운 목록에서 선택됩니다.

1. 보고서를 표시하려면 **[!UICONTROL 활동]**&#x200B;을 클릭하고 목록에서 원하는 활동을 클릭한 다음, **[!UICONTROL 보고서]** 탭을 클릭하십시오.
1. **[!UICONTROL 보고서 지표]** 드롭다운 목록을 클릭하여 **[!UICONTROL 표시된 지표]** 및 **[!UICONTROL 숨겨진 지표]** 목록을 표시합니다.

   **[!UICONTROL 검색]** 상자를 사용하여 **[!UICONTROL 표시된 지표]** 목록에 추가할 사용 가능한 지표를 빠르게 찾을 수 있습니다. 보고서의 **[!UICONTROL 테이블 보기]**&#x200B;와 **[!UICONTROL 그래프 보기]** 모두에서 여러 지표를 선택할 수 있습니다.

   ![표시된 지표 및 숨겨진 지표 목록이 있는 보고서 지표 드롭다운 목록](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. 원하는 지표를 **[!UICONTROL 숨겨진 지표]** 목록에서 **[!UICONTROL 표시된 지표]**(으)로 이동합니다.

1. (선택 사항) **[!UICONTROL 표시된 지표]** 목록의 지표를 원하는 순서로 끌어서 놓습니다. 선택한 순서는 **[!UICONTROL 테이블 보기]** 및 **[!UICONTROL 그래프 보기]**&#x200B;에 반영됩니다. **[!UICONTROL 표시된 지표]** 목록에서 지표를 제거하려면 지표를 마우스 포인터로 가리킨 다음, **X** 아이콘을 클릭하십시오.

1. 완료되면 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

## 지표 보기 {#view-the-metrics}

선택 사항을 저장하면 보고서에 선택한 지표가 표시됩니다. 작업 방식은 보기에 따라 다릅니다.

### 표 보기

**[!UICONTROL 표 보기]**&#x200B;에서 보고서를 보는 동안 모든 지표의 열 머리글 위에 마우스 포인터를 두면 파란색 화살표가 표시됩니다. 화살표를 클릭하여 표를 확장하면 해당 지표의 **[!UICONTROL 상승도]** 및 **[!UICONTROL 신뢰도]**&#x200B;을(를) 표시할 수 있습니다. 한 번에 하나의 지표(열)만 확장할 수 있습니다.

### 그래프 보기

**[!UICONTROL 그래프 보기]**&#x200B;에서 보고서를 보는 동안 드롭다운 목록에서 표시할 개별 지표를 선택할 수 있습니다.

지표 드롭다운 목록이 있는 ![그래프 보기](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
