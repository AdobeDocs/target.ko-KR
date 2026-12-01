---
keywords: analytics for target;a4t;보고 소스로 분석;analytics
description: '[!DNL Target]용 Analytics(A4T)를 사용하는 방법을 알아봅니다. A4T에서는 Analytics 지표 및 대상 세그먼트를 사용하는 [!DNL Target] 활동에 대한 Analytics 보고서에 액세스할 수 있습니다.'
title: A4T 보고
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1378'
ht-degree: 14%
---
# A4T 보고 {#a4t-reporting}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Analytics] 및 [!DNL Target]에서 [!DNL Analytics for Target]&#x200B;(A4T) 보고서가 작동하는 방법과 A4T 활동에 대한 오프라인 신뢰도 계산 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Analytics]을(를) [!DNL Adobe Target]에 대한 보고 소스로 사용(A4T)하면 [!DNL Target] 활동에 대한 [!DNL Analytics] 보고서에 액세스할 수 있습니다. 활동 보고서는 [!DNL Analytics]과(와) [!DNL Target] 모두에서 볼 수 있습니다. [!DNL Target]에 대해 [!DNL Analytics]에 대한 보고 모범 사례를 보려면 [이 Adobe Express 페이지](https://express.adobe.com/page/Lo3Spm4oBOvwF/)를 참조하십시오.

## 개요 {#section_035A62D65608423285D8A5A54731E2C5}

[!DNL Analytics]과(와) [!DNL Target] 보고서는 모두 사이트 방문자가 아닌 입국자(테스트를 입력한 사람)를 측정합니다.

방문자가 페이지에서 활동 콘텐츠를 볼 때마다 [!DNL Target]은(는) 방문자가 본 활동 및 경험을 포함하여 [!DNL Analytics]에 대해 직접 서버 간 호출을 합니다. [!DNL Target]은(는) 전환이 이루어질 때마다 [!DNL Analytics]을(를) 호출합니다. [!DNL Analytics]은(는) 전환을 &quot;활동 전환&quot;이라는 이름의 특정 새 [!DNL Analytics] 이벤트로 추가하며, 이 이벤트는 [!DNL Analytics]에서 수집하는 다른 데이터와 함께 추적됩니다.

**[!UICONTROL Select]** 작업을 사용하고 보고서가 *참여자*&#x200B;에 대해 정렬되면 선택한 기간 동안 참여자를 받은 경험만 보고서에 표시됩니다.

>[!NOTE]
>
>[!DNL Target]에서 제공하는 보고서에는 지연 시간이 4분입니다. A4T에서 제공하는 활동의 경우 [!DNL Target] 및 [!DNL Analytics] 보고서에서 모두 보고서 데이터를 경험별로 분류하기 전에 활동을 처음 저장한 후 최대 24시간이 걸릴 수 있습니다. 처음 24시간 동안 수집된 데이터는 여전히 정확하며 올바른 경험에 할당됩니다.

## Analytics의 보고서 {#analytics}

A4T 통합이 활성화되면 [!DNL Analytics]은(는) A4T 보고서에 여러 차원과 지표를 제공합니다.

### 차원

| 차원 | 설명 |
|---|---|
| **[!UICONTROL Analytics for Target]** | 통합을 통해 전달되는 상위 ID입니다. 이 차원의 형식은 `Activity ID:Experience ID:3rd ID`입니다. 다른 차원은 이 차원의 분류입니다. |
| **[!UICONTROL 타겟 활동]** | **[!UICONTROL Analytics for Target]** 차원의 분류. |
| **[!UICONTROL 경험 타기팅]** | **[!UICONTROL Analytics for Target]** 차원의 분류. |
| **[!UICONTROL 타겟 활동]** > **[!UICONTROL 경험]** | **[!UICONTROL Analytics for Target]** 차원의 분류. |
| **[!UICONTROL 세 번째 ID]** | 무시할 수 있습니다. |

### 지표

| 지표 | 설명 |
|---|---|
| **[!UICONTROL 활동 노출 횟수]** | [!DNL Target] 보고서의 **[!UICONTROL 참여자]** 번호와 일치합니다. |
| **[!UICONTROL 활동 전환]** | [!DNL Target] 보고서의 **[!UICONTROL 사용자 지정 전환]** 숫자와 일치합니다. |

[!DNL Analysis Workspace]에서 **[!UICONTROL Analytics for Target]** 패널을 사용하여 향상도와 신뢰도로 [!DNL Target]개의 활동 및 경험을 분석하십시오. 자세한 내용은 [Analytics for Target(A4T) 패널](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=ko-KR)을 참조하십시오.

>[!IMPORTANT]
>
>[!DNL Analytics]의 **[!UICONTROL Target 활동]** 보고서에 활동을 나열하는 대신 &quot;지정되지 않음&quot;이 나열되면 프로비저닝된 계정을 업데이트해야 합니다. 이 문제를 해결하려면 고객 지원 센터에 문의하십시오.

자세한 내용 및 예를 보려면 Adobe Experience League에서 제공한 [Analytics &amp; Target: 분석 우수 사례](https://express.adobe.com/page/Lo3Spm4oBOvwF/) 자습서를 여십시오.

## [!DNL Target]의 보고서 {#section_C0D1F17F88374B6690BF904D7B83B42E}

[!DNL Analytics]을(를) 보고 소스로 사용하면 [!DNL Target]의 보고서에는 [!DNL Analytics]에서 수집한 데이터가 표시됩니다. 이 보고서는 다른 [!DNL Target] 보고서와 다소 다릅니다.

* **[!UICONTROL 대상]** 목록에는 [!DNL Analytics] 보고서 세트에서 사용할 수 있는 대상이 표시됩니다.
* **[!UICONTROL 지표]** 목록에는 [!DNL Analytics]에 빌드된 사용자 지정 지표 또는 계산된 지표를 포함하여 [!DNL Analytics]을(를) 통해 사용할 수 있는 모든 지표가 표시됩니다.
* 증가가 원하지 않는 경우에도 증가하는 숫자는 보고서에서 양수로 표시됩니다. 예를 들어 낮은 바운스 비율이 목표임에도 불구하고 상승도가 가장 높은 승자로 높은 바운스 비율이 표시됩니다. 이러한 지표와 유사한 지표를 알고, 보고서를 기반으로 결정을 내릴 때 증가 또는 감소가 선호되는지 여부를 알고 있어야 합니다.

활동이 시작된 후 또는 테스트가 완료된 후에도 [!DNL Target]의 보고서에 지표 또는 대상을 적용할 수 있습니다. 무엇을 측정해야 하는지 사전에 정확히 알 필요는 없다. 전체 [!DNL Analytics] 보고서는 활동 보고서 페이지에서 바로 볼 수 있습니다.

## 활동 만들기 {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

활동을 만드는 동안 **[!UICONTROL 설정]** 페이지에서 활동에 대한 목표를 지정해야 합니다. 이 목표는 보고서의 기본 지표가 되며 지표 선택기에서 첫 번째 옵션으로 항상 표시됩니다. [!DNL Analytics]이(가) 있는 테스트에서 대상 [!DNL Target]개 대신 [!DNL Adobe Analytics]개의 세그먼트를 사용하므로 보고할 세그먼트를 일반 [!DNL Target] 활동에서처럼 선택할 수 없습니다. 전체 절차는 [Analytics를 보고 소스로 사용하는 활동 만들기](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md)를 참조하십시오.

## 오프라인 신뢰도 계산 {#section_B34BD016C8274C97AC9564F426B9607E}

A4T에 대한 신뢰 구간 및 신뢰 구간은 [!DNL Target] [Complete Confidence Calculator](/help/main/assets/complete_confidence_calculator.xlsx) Excel 파일을 사용하여 오프라인으로 계산할 수 있습니다. 계산에는 [!DNL Analytics]에서 데이터를 내보내야 합니다.

### 신뢰도 계산 방법 {#offline-concept}

A4T의 경우 [Welch의 t-test](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} 계산이 이진 지표가 아닌 연속 변수에 사용됩니다. [!DNL Analytics]에서 방문자는 항상 추적되며 수행한 모든 작업이 계산됩니다. 따라서 방문자가 여러 번 구매하거나 성공 지표에 여러 번 도달하는 경우 추가 히트가 계산됩니다. 이 작업으로 지표는 연속 변수가 됩니다.

Welch의 t-test 계산을 수행하기 위해서는 t-통계량의 분모에 사용되는 분산을 계산하기 위해 &quot;제곱합&quot;이 필요하다. [A/Bn 테스트의 통계 계산](/help/main/c-reports/statistical-methodology/statistical-calculations.md)에서는 사용된 수학 공식의 세부 정보를 설명합니다. [!DNL Analytics]에서 제곱합을 검색할 수 있습니다. 제곱 데이터의 합계를 가져오려면 샘플 기간 동안 최적화되고 있는 지표에 대해 방문자 수준 내보내기가 필요합니다.

예를 들어 방문자당 페이지 보기 수로 최적화할 때 지정된 기간(2일 정도) 동안 방문자당 총 페이지 보기 수 샘플을 내보냅니다(수천 개의 데이터 포인트만 필요한 경우). 그런 다음 각 값을 제곱하고 합계를 합합니다(여기서 작업 순서는 중요합니다). 그런 다음 이 &quot;제곱합&quot; 값은 Complete Confidence Calculator에서 사용됩니다. 이 값에 해당 스프레드시트의 &quot;수입&quot; 섹션을 사용하십시오.

### 방문자 수준 데이터 내보내기 {#export-visitor-data}

다음 단계에서는 [!DNL Analytics] 데이터 내보내기 기능을 사용하여 방문자 수준 데이터를 요청합니다.

1. [!DNL Adobe Analytics]에 로그인합니다.

1. **[!UICONTROL 도구]** > **[!UICONTROL Data Warehouse]**&#x200B;를 클릭합니다.

1. **[!UICONTROL 데이터 웨어하우스 요청]** 탭에서 필드를 채웁니다. 각 필드에 대한 자세한 내용은 [Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=ko)의 &quot;데이터 웨어하우스 설명&quot;을 참조하십시오.

   +++ Data Warehouse 요청 필드

   | 필드 | 지침 |
   |---|---|
   | **[!UICONTROL 요청 이름]** | 요청의 이름을 지정합니다. |
   | **[!UICONTROL 보고 날짜]** | 기간 및 세부기간을 지정하십시오. |
   | **[!UICONTROL 사용 가능한 세그먼트]** | 필요에 따라 세그먼트를 적용하십시오. |
   | **[!UICONTROL 분류]** | 원하는 차원을 선택합니다. 표준은 즉시 사용할 수 있는(OOTB) 반면, 사용자 지정에는 eVar 및 prop이 포함되어 있습니다. |
   | **[!UICONTROL 지표]** | 원하는 지표를 선택합니다. 표준은 OOTB인 반면, 사용자 지정에는 사용자 지정 이벤트가 포함됩니다. |
   | **[!UICONTROL 보고서 미리 보기]** | 보고서를 예약하기 전에 설정을 검토하십시오. |
   | **[!UICONTROL 배달 예약]** | 파일을 전달할 이메일 주소를 입력하고 파일 이름을 지정한 다음, **[!UICONTROL 즉시 전송]**&#x200B;을 선택하십시오. |

   **[!UICONTROL 보고 날짜]**: 첫 번째 요청에 대해 1시간 또는 하루 이하의 데이터를 선택하는 것이 좋습니다. Data Warehouse 파일은 요청된 기간이 길수록 처리하는 데 시간이 오래 걸리므로 파일이 예상 결과를 반환하도록 먼저 적은 기간의 데이터를 요청하는 것이 좋습니다. 그런 다음 요청 관리자로 이동하여 요청을 복제하고 두 번째로 더 많은 데이터를 요청합니다. 또한 세부 기간을 &quot;없음&quot; 이외의 값으로 전환하면 파일 크기가 크게 증가합니다.

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL 분류]**: &quot;Experience Cloud 방문자 ID&quot; 대신 방문자 ID 수준 정보가 필요한 경우 &quot;방문자 ID&quot;를 사용하는 것이 좋습니다.

   * 방문자 ID는 [!DNL Analytics]에서 사용하는 최종 ID입니다. AID(고객이 기존 고객인 경우) 또는 MID(고객이 신규 고객이거나 MC 방문자 ID 서비스가 시작된 이후 쿠키를 삭제한 경우)입니다.
   * Experience Cloud 방문자 ID는 MC 방문자 ID 서비스를 시작한 후 쿠키를 처음 사용하거나 지운 고객에 대해서만 설정됩니다.

   **[!UICONTROL 보고서 미리 보기]**:

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL 배달 예약]**: **[!UICONTROL 고급 배달 옵션]**&#x200B;에서 FTP를 통해 파일을 배달할 수 있습니다.

   ![배달 예약](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. **[!UICONTROL 이 보고서 요청]**&#x200B;을 클릭합니다.

   파일 배달은 요청된 데이터의 양에 따라 최대 72시간이 걸릴 수 있습니다. 요청 진행률은 **[!UICONTROL 도구]** > **[!UICONTROL Data Warehouse]** > **[!UICONTROL 요청 관리자]**&#x200B;를 클릭하여 언제든지 확인할 수 있습니다. 과거에 요청한 데이터를 다시 요청하려면 **[!UICONTROL 요청 관리자]**&#x200B;의 이전 요청을 복제하십시오.

[!DNL Data Warehouse]에 대한 자세한 내용은 [!DNL Analytics] 도움말 설명서에서 다음 링크를 참조하십시오.

* [Data Warehouse 요청 만들기](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=ko)
* [Data Warehouse 우수 사례](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=ko)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
