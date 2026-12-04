---
keywords: Target;보고서;보고서 설정;사전 설정;target 사전 설정;지표;대상자;날짜 범위;설정;다운로드;테이블 보기;그래프 보기;평균 리프트;리프트;리프트 경계;신뢰 구간;신뢰도;위치 기여도;평균 실행;방법론 계산
description: 지표, 대상, 날짜 범위 등을 포함하여 Adobe Target에서 보고서 설정을 구성하는 방법에 대해 알아봅니다.
title: 보고서 설정을 구성하는 방법
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1932'
ht-degree: 14%
---
# 보고서 설정 시작 {#report-settings}

>[!BEGINSHADEBOX]

**이 페이지에서:** 보고서 사전 설정을 저장하고, 보고서의 지표, 대상 및 날짜 범위를 선택하고, 설정, 표 보기 및 그래프 보기 옵션을 사용하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

보고서 설정은 지표, 대상, 날짜 범위, 계산 방법론 및 보기와 같이 [!DNL Adobe Target]의 보고서에 나타나는 요소를 결정합니다. 보고서 설정은 나중에 사용할 수 있도록 사전 설정으로 저장할 수 있습니다.

보고서를 표시하려면 다음 작업을 수행하십시오.

1. **[!UICONTROL 활동]**&#x200B;을 클릭한 다음, 목록에서 원하는 활동을 클릭합니다.

1. **[!UICONTROL 보고서]** 탭을 클릭합니다.

   ![보고서 UI](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Target 사전 설정 {#section_51F67341465045BEB4F1A2FB638A8EB1}

개별 활동의 보고서를 원하는 대로 구성(지표, 날짜 범위, 대상, 고급 설정 등)한 후 최대 10개의 서로 다른 사전 설정을 저장할 수 있습니다. 만든 사람에 관계없이 모든 [!DNL Target] 사용자가 사전 설정을 표시, 편집 및 삭제할 수 있습니다.

구성을 기본(즐겨찾기) 사전 설정으로 저장할 수도 있습니다. 해당 활동의 보고서를 볼 때마다 표시되는 보기입니다.

### 사전 설정 만들기 및 관리

1. 원하는 대로 활동 보고서를 구성합니다.

   사용 가능한 설정은 다음 섹션에 설명되어 있습니다.

1. **[!UICONTROL Target 사전 설정]** 옆에 있는 **[!UICONTROL 추가 옵션]**(![추가 옵션 아이콘](/help/main/assets/icons/MoreSmallListVert.svg) ) 아이콘 > **[!UICONTROL 새 이름으로 저장]**&#x200B;을 클릭합니다.

   **[!UICONTROL 사전 설정 만들기]** 대화 상자가 표시됩니다.

   ![새 사전 설정 대화 상자](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. **[!UICONTROL 사전 설정 이름]**&#x200B;을 추가하고 **[!UICONTROL 필터]** 섹션의 정보를 검토하여 보고서가 원하는 대로 구성되었는지 확인하십시오.

1. (조건부) 이 사전 설정을 기본 보고서 보기로 설정하려면 **[!UICONTROL 기본 사전 설정으로 설정]** 토글을 [켜기] 위치로 밉니다.

1. **[!UICONTROL 만들기]**&#x200B;를 클릭합니다.

1. 기존 사전 설정으로 작업하려면 다음 중 하나를 수행하십시오.

   * **사전 설정 선택:** **[!UICONTROL Target 사전 설정]** 드롭다운 목록에서 원하는 사전 설정을 선택합니다.
   * **사전 설정 편집:** 사전 설정을 선택한 다음 원하는 대로 보고서의 구성을 편집합니다. 구성을 편집하고 **[!UICONTROL 저장]**&#x200B;을 클릭하면 사전 설정 이름 뒤에 별표(&#42;)가 표시되어 사전 설정이 변경되었음을 나타냅니다. 변경 사항으로 새 사전 설정을 만들려면 **[!UICONTROL 추가 옵션]**(![추가 옵션 아이콘](/help/main/assets/icons/MoreSmallListVert.svg) ) 아이콘 > **[!UICONTROL 업데이트]**&#x200B;를 클릭합니다.

     ![새 사전 설정 대화 상자](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **사전 설정 삭제:** 사전 설정을 선택하고 **[!UICONTROL 추가 옵션]**(![추가 옵션 아이콘](/help/main/assets/icons/MoreSmallListVert.svg)) 아이콘 > **[!UICONTROL 삭제]**&#x200B;를 클릭한 다음 **[!UICONTROL 삭제]**&#x200B;를 다시 클릭하여 확인합니다. 삭제된 사전 설정은 복구할 수 없습니다.

### 사전 설정 오류 처리

보고서 내의 경고 및 메시지는 사전 설정이 유효하지 않게 되는 시기를 나타냅니다. 경고 또는 메시지에 올바른 사전 설정을 작성하기 위한 다른 대상, 지표, 호스트 그룹 또는 경험을 선택하라고 표시됩니다.

사전 설정은 다음과 같은 경우 유효하지 않을 수 있습니다.

* 보고 대상이 활동에서 제거되었지만, 사전 설정된 정의에서 참조됩니다.
* 하나 이상의 지표가 삭제되었지만 사전 설정 정의에서 참조됩니다. 예를 들어, 활동에서 하나 이상의 지표를 삭제한 다음 지표를 새로 추가할 수 있습니다.
* 하나 이상의 호스트 그룹(환경)이 존재하지 않지만 사전 설정된 정의에서 참조됩니다.
* 사전 설정이 만들어진 후 하나 이상의 경험이 삭제되었지만 사전 설정 정의에서 참조됩니다.
* 참조된 엔티티가 여전히 존재하지만 사전 설정된 정의의 의미를 변경하는 방식으로 업데이트되었습니다. 예를 들어 &quot;Chrome의 매출&quot;이라는 사전 설정을 만든 다음 나중에 활동을 업데이트하여 **[!UICONTROL 매출]** 대신 **[!UICONTROL 전환]** 지표를 측정한다고 가정해 봅시다. 이 업데이트는 사전 설정 정의를 의미상 무효화합니다.

## 보고서 도구 모음 {#report-toolbar}

보고서의 도구 모음을 사용하면 보고서가 표시되는 항목과 보고서 저장, 새로 고침 또는 다운로드 방법을 선택할 수 있습니다.

![보고서 도구 모음](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| # | 필드 | 세부 사항 |
|--- |--- |--- |
| 1 | **[!UICONTROL 사전 설정]** | 드롭다운 목록에서 저장된 사전 설정을 선택합니다. [사전 설정 만들기 및 관리](#create-and-manage-presets)를 참조하십시오. |
| 2 | **[!UICONTROL 추가 옵션]**( ![추가 옵션 아이콘](/help/main/assets/icons/MoreSmallListVert.svg) ) | **[!UICONTROL 새 이름으로 저장]** 및 **[!UICONTROL 삭제]** 옵션에 액세스합니다. |
| 3 | **[!UICONTROL 보고서 지표]** | 다른 [성공 지표](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) 또는 여러 지표를 선택하여 그래프 및 차트로 표시합니다. 기본적으로 기본 지표는 활동을 만들 때 성공 지표 설정에서 결정된 지표입니다. 설정을 변경하고 활동을 다시 저장하면 보고에 대한 기본 지표가 업데이트됩니다. 여러 지표를 선택하는 방법에 대한 자세한 내용은 [보고서에서 여러 지표 보기](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics)를 참조하십시오. |
| 4 | **[!UICONTROL 대상자]** | 보고서에 표시되는 대상자를 변경합니다. 자세한 내용은 [대상자](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522)를 참조하십시오. |
| 5 | **[!UICONTROL 날짜 범위 미리 설정]** | 사전 설정된 날짜 범위를 선택합니다. [날짜 범위](#date-range)를 참조하세요. |
| 6 | **[!UICONTROL 시작 날짜]** | 보고서의 현재 날짜 범위의 시작 날짜를 표시합니다. |
| 7 | **[!UICONTROL 종료 날짜]** | 보고서의 현재 날짜 범위의 종료 날짜를 표시합니다. **[!UICONTROL 일정]**( ![일정 아이콘](/help/main/assets/icons/Calendar.svg)) 아이콘을 클릭하여 새 **[!UICONTROL 시작]** 및 **[!UICONTROL 종료]** 날짜를 선택합니다. |
| 8 | **[!UICONTROL 보고서 설정]**( ![보고서 설정 아이콘](/help/main/assets/icons/Setting.svg) ) | 계산 방법론, 제어, 환경 등을 구성합니다. [보고서 설정](#section_D99CE462107D45CABE0960F820E1E972)을 참조하세요. |
| 9 | **[!UICONTROL 다운로드]**( ![다운로드 아이콘](/help/main/assets/icons/Download.svg) ) | 보고서 데이터를 [!DNL .csv] 형식으로 다운로드하면 Excel, Access 또는 기타 데이터 분석 프로그램으로 빠르게 가져올 수 있습니다. 자세한 내용은 [CSV 파일로 데이터 다운로드](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)를 참조하십시오. |
| 10 | **[!UICONTROL 새로 고침]**( ![새로 고침 아이콘](/help/main/assets/icons/Refresh.svg) ) | 전체 페이지, 해당 구성 또는 날짜 범위를 새로 고치지 않고 보고서의 테이블 및 그래프 보기를 새로 고칩니다. |

### 날짜 범위 {#section_A410A768403C4E01891F95CB357E63ED}

**[!UICONTROL 최근 7일]**, **[!UICONTROL 최근 15일]** 또는 **[!UICONTROL 최근 30일]** 범위 또는 **[!UICONTROL 활동 시작]** 및 **[!UICONTROL 활동 시작 - 활동 종료]** 범위를 선택할 수 있습니다. 이러한 범위는 롤링 범위입니다. 활동의 시작 일자가 선택한 일수보다 작으면 달력에 시작 일자의 범위가 표시됩니다. 그런 다음 시작 날짜가 활동 기간이 증가함에 따라 선택한 일 수보다 오래된 경우 범위가 롤포워드됩니다.

보고서 날짜는 다음과 같이 제한됩니다.

| 보고서 | 제한 |
|--- |--- |
| 모든 보고서 | 시작 날짜는 최근 2년 이내여야 합니다. |
| 오퍼 그룹 보고서 | 현재 날짜로부터 99일로 제한. |
| 시간별 보고서 | 15일로 제한됩니다. |

### 보고서 설정 {#section_D99CE462107D45CABE0960F820E1E972}

사용 가능한 옵션은 선택한 활동 유형에 따라 다릅니다. 보고서 설정을 구성하려면:

1. **[!UICONTROL 보고서 설정]**( ![보고서 설정 아이콘](/help/main/assets/icons/Setting.svg)) 아이콘(**그림에서**)을 클릭합니다.

1. 다음 옵션에 설명된 대로 원하는 대로 변경합니다.

   +++ 계산 방법

   원하는 방법론을 선택하십시오. **[!UICONTROL 방문자]**, **[!UICONTROL 방문]** 또는 **[!UICONTROL 활동 노출]**.

   계산 방법론은 그래프 모드에서 보고서를 볼 때 보고서의 그래프에 대해 선택할 수도 있습니다. 이렇게 하려면 **[!UICONTROL 기본 목표]** 드롭다운 목록을 클릭한 다음 계산 방법을 선택하십시오. 방법론은 **[!UICONTROL 보고서 설정]** 대화 상자에서 선택한 방법론과 동일합니다. 그래프의 계산 방법론은 **[!UICONTROL Automated Personalization]**(AP) 활동에 대해 지원되지 않습니다.

   다음 주의 사항을 고려하십시오.

   * [**[!UICONTROL 자동 타겟&#x200B;]**&#x200B;활동](/help/main/c-activities/auto-target/auto-target-to-optimize.md)의 경우 계산 방법으로&#x200B;**[!UICONTROL &#x200B;방문자&#x200B;]**&#x200B;를 선택할 수 있는 옵션이 없습니다.**[!UICONTROL &#x200B;자동 타겟&#x200B;]**&#x200B;은(는) 방문자가 플롯할 수 없는 유일한 활동 유형입니다.
   * [Analytics를 보고 소스로 사용(A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)하는 활동의 경우 방문자, 방문 또는 노출을 누적적으로 플롯할 수 없습니다.

   +++

   +++ 컨트롤

   상승도를 계산하고 비교할 때 사용할 제어 경험을 선택하십시오.

   +++

   +++ 환경

   보고서에 사용할 환경(호스트 그룹)을 선택하십시오. 자세한 내용은 [호스트](/help/main/administrating-target/hosts.md#hosts)를 참조하십시오.

   조직에서 [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=ko){target=_blank}(AEP)을 사용하여 지표 데이터를 [!DNL Target]에 보내는 경우 AEP 데이터 스트림의 환경이 [!DNL Target] 보고서 설정의 환경과 일치해야 합니다.

   +++

   +++ 예외적인 값 제외

   **[!UICONTROL 예외적인 값 제외]** 전환은 **[!UICONTROL 매출]** 및 **[!UICONTROL 참여]** 지표 유형이 있는 활동에만 적용됩니다. 자세한 내용은 [예외적인 주문 제외](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values)를 참조하십시오.

   +++

   +++ 보고 데이터 재설정

   이전 보고 데이터를 제거하려면 **[!UICONTROL 보고서 데이터 재설정]**&#x200B;을 클릭하세요. 현재 방문자는 활동에 남아 있습니다. 이 옵션은 **[!UICONTROL 승인자]** 권한이 있는 사용자만 사용할 수 있습니다.

   >[!IMPORTANT]
   >
   >영구적인 작업으로서, 실행을 취소할 수 없습니다.

   +++

   +++ 차원

   RPV(방문자당 매출), 주문 비율, AOV(평균 주문 가격) 또는 총 판매 차원을 선택합니다.

   +++

1. 완료되면 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

## 옵션 보기

활동 유형에 따라 다양한 형식으로 보고서를 볼 수 있습니다. 원하는 아이콘을 선택합니다.

| 보기 | 세부 사항 |
|--- |--- |
| **[!UICONTROL 테이블 보기]**( ![테이블 보기 아이콘](/help/main/assets/icons/Table.svg) ) | 보고서를 표로 표시합니다. |
| **[!UICONTROL 그래프 보기]**( ![그래프 보기 아이콘](/help/main/assets/icons/GraphTrend.svg) ) | 보고서를 그래프로 표시합니다. |
| **[!UICONTROL 자동화된 세그먼트]**( ![자동화된 세그먼트 아이콘](/help/main/assets/icons/AutomatedSegment.svg) ) | [자동화된 세그먼트 보고서](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)를 표시합니다. AP(**[!UICONTROL Automated Personalization]**) 및 AT(**[!UICONTROL 자동 타겟]**) 활동에만 사용할 수 있습니다. |
| **[!UICONTROL 중요 특성]**( ![중요 특성 아이콘](/help/main/assets/icons/ViewList.svg) ) | [중요 특성 보고서](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)를 표시합니다. AP(**[!UICONTROL Automated Personalization]**) 및 AT(**[!UICONTROL 자동 타겟]**) 활동에만 사용할 수 있습니다. |

## 표 보기 옵션

### 평균 상승도, 상승도 한계 및 신뢰 구간 {#section_0D87615B1D3344B3858BA494EEBC16FB}

보고서에는 활동과 연관된 상승도 한계와 신뢰 수준을 보여주는 여러 데이터 포인트와 시각화가 포함됩니다. 이러한 요소는 승자를 보다 정확하게 결정하는 데 도움이 됩니다. 자세한 내용은 [A/Bn 테스트의 통계 계산](/help/main/c-reports/statistical-methodology/statistical-calculations.md)을 참조하십시오.

다음 사항을 고려하십시오.

* 이 기능은 **[!UICONTROL 표 보기]**&#x200B;에서 보고서를 볼 때만 사용할 수 있습니다.
* 이 기능은 [Analytics를 보고 소스로 사용(A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)하는 활동에는 사용할 수 없습니다.

### 위치 기여도 {#section_5832F126AC114AE1ABFFF4D9B904393B}

MVT(다변량 테스트) 활동에 대한 위치별 기여도를 표시하도록 보고서를 전환하려면 [**[!UICONTROL 위치 기여도]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md)( ![위치 기여도 아이콘](/help/main/assets/icons/LocationContribution.svg)) 아이콘을 클릭하십시오.

## 그래프 보기 옵션

다음 옵션은 **[!UICONTROL 그래프 보기]**&#x200B;에서 보고서를 볼 때만 사용할 수 있습니다.

### 경험 {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

차트의 왼쪽에 있는 경험을 선택하거나 선택 해제하여 차트에서 해당 경험을 표시하거나 숨깁니다.

### 평균 실행 {#section_59066693158C4433B87D07402C2BC6CD}

실행 평균은 누적 전환율(보고 기간 시작부터 그래프에 표시된 날짜까지)을 누적 방문자로 나눈 값을 반영합니다.

드롭다운 목록에서 원하는 그래프 보기를 선택합니다. 이 드롭다운 목록의 이름은 선택한 보기에 따라 다르며 다음 중 하나입니다.

* **[!UICONTROL 평균 실행]**
* **[!UICONTROL 평균 리프트 실행 중]**
* **[!UICONTROL 매일]**
* **[!UICONTROL 일별 리프트]**

기본적으로 그래프는 **[!UICONTROL 일별]** 모드로 작성됩니다. 모드를 변경하려면 **[!UICONTROL 일별]** 드롭다운 목록을 클릭한 다음 누적 옵션을 선택하십시오. 이 드롭다운 목록의 이름은 선택한 모드에 따라 달라집니다.

**[!UICONTROL 자동 타겟]** 활동에 대한 네 가지 모드는 **[!UICONTROL 일별 제어]**, **[!UICONTROL 일별 타깃팅]**, **[!UICONTROL 누적 제어]** 및 **[!UICONTROL 누적 타깃팅]**&#x200B;입니다.

### 플로팅 순서

그래프가 표시되는 기본 순서는 활동 유형에 따라 다릅니다.

| 활동 유형 | 주문 |
|--- |--- |
| **[!UICONTROL A/B 테스트]**(**[!UICONTROL 자동 할당]** 및 **[!UICONTROL Automated Personalization]** 포함) | 경험 생성 순서(내림차순). |
| **[!UICONTROL 경험 타기팅]** (XT) | 활동의 경험 순서. |
| **[!UICONTROL 다변량 테스트]** (MVT) | 경험 이름별 알파벳순 |
| **[!UICONTROL 추천]** | 경험 생성 순서(내림차순). |

### 16개 이상의 경험이 있는 그래프

활동에 16개 미만의 경험이 있다면 각 경험은 그래프에서 서로 다른 색상으로 이 표시됩니다.

활동에 경험이 16개를 초과하는 경우 처음 16개 경험에 대한 색상 선이 그래프에 표시됩니다(일부 선이 겹치므로 16개 미만의 선이 있는 것으로 나타남). 16개 경험에 대한 선만 지정된 시간에 표시할 수 있습니다. 왼쪽의 **[!UICONTROL 경험]** 창에서 각 경험 이름 옆에 있는 색상이 있는 점은 경험의 그림 선이 해당 색상으로 표시됨을 나타냅니다.

나머지 경험은 **[!UICONTROL 경험]** 창에서 회색으로 표시되며 그래프에는 해당 그래프 선이 표시되지 않습니다. **[!UICONTROL 경험]** 창에서 아래로 스크롤하면 다음 그림과 같이 17번째부터 26번째 경험까지의 이름이 회색으로 표시됩니다.

회색으로 표시된 경험을 마우스로 가리키면 해당 경험에 해당하는 새 회색 플롯 선이 그래프에 일시적으로 표시됩니다.

회색으로 표시된 경험의 플롯 라인을 색상으로 표시하려면 해당 이름을 클릭하여 색상으로 표시된 경험을 선택 취소한 다음, 해당 이름을 클릭하여 원하는 회색으로 표시된 경험을 선택합니다. 예를 들어 경험 R에 대한 플롯 라인을 표시하고 경험 P에 대한 라인을 표시하지 않으려 한다고 가정합니다. 경험 P의 이름을 클릭하여 선택을 취소한 다음 아래 표시된 대로 경험 R의 이름을 클릭하여 선택합니다.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
