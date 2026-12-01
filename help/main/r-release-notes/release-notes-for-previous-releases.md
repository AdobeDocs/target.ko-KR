---
keywords: 릴리스 노트;프리릴리스 노트;향후 개선 사항;향후 수정 사항;향후 기능;예정된 릴리스
description: Adobe Target의 이전 릴리스에 포함된 기능, 개선 사항 및 수정 사항 목록을 봅니다.
title: 이전 릴리스에는 어떤 기능이 포함됩니까?
feature: Release Notes
exl-id: e4d261a1-d3aa-46ea-b1ce-efa76a90dc71
TQID: 'https://experienceleague.adobe.com/cjheajZKokzwCNspfQckh6PHh5ecetdj7vZrrq9IqXw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '6542'
ht-degree: 4%
---
# 이전 릴리스에 대한 릴리스 정보

[!DNL Target Standard/Premium], [!DNL Target] 플랫폼 및 [!DNL Target] JavaScript 라이브러리(at.js)에 대한 릴리스 정보를 포함하는 이전 [!DNL Adobe Target] 릴리스에 대한 릴리스 정보입니다.

릴리스 노트는 릴리스 월 및 연도별로 내림차순으로 나열됩니다.

[!BADGE 새로 만들기]{type=Positive}은(는) 새 기능 또는 향상된 기능을 표시합니다. TGT-12345과 같은 문제 번호는 내부 [!DNL Adobe]용입니다.

>[!NOTE]
>
>현재 월의 Target 릴리스(플랫폼 및 Target Standard/Premium)에 대한 정보는 [Target 릴리스 정보 (현재)](/help/main/r-release-notes/release-notes.md)를 참조하십시오.

## 릴리스 정보 - 2026

## [!DNL Target Standard/Premium] 26.9.8(2026년 9월 30일)

### 기능

<table>
<thead>
<tr>
<th>[!BADGE 새 항목]{type=Positive} <strong>샘플 크기 계산기</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>샘플 크기 계산기 를 사용하면 필요한 트래픽, 테스트 기간, 경험 수 또는 안정적으로 감지할 수 있는 최소 효과를 예측하여 실행 전에 실험을 계획할 수 있습니다. 활동 메뉴에서 사용할 수 있으며, 입력에 따라 테스트에 필요한 리소스 및 런타임을 결정할 수 있습니다.</p>
<p>샘플 크기 계산기 기능은 현재 Beta 기능으로 사용할 수 있습니다.</p>
<p>자세한 내용은 <a href="../c-activities/sample-size-calculator.md">세부 문서</a>를 참조하십시오.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>[!BADGE 새 항목]{type=Positive} <strong>AI 인사이트</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>AI 인사이트는 수동 트래픽 할당을 통해 A/B 테스트 활동에 대한 AI가 생성한 실험 학습과 최적화 기회를 제공합니다. 일단 실험이 통계적 중요도에 도달하면 인사이트는 성능에 기여했을 수 있는 우승 경험의 속성을 강조 표시합니다. 제안된 기회에는 전환율을 개선하는 데 도움이 되는 새로운 경험 아이디어, 가설 및 구현 지침이 포함됩니다.</p>
<p>AI 인사이트 기능은 현재 베타 기능으로 사용할 수 있습니다.</p>
<p>자세한 내용은 <a href="../c-activities/ai-insights.md">세부 문서</a>를 참조하십시오.</p>
</td>
</tr>
</tbody>
</table>

### 개선 사항

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 관리] | **사용자에게 AI 권한을 부여할 수 없음**<br>&#x200B;제품 관리자 및 시스템 관리자 액세스 권한이 있는 사용자가 다른 사용자에게 AI 권한을 부여할 수 없습니다. 조직에 대해 AI가 활성화된 경우에도 AI 권한을 활성화하려고 하면 `Unauthorized` 오류가 발생했습니다. | TGT-56261 |

## [!DNL Target Standard/Premium] 26.9.7(2026년 9월 28일)


| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 추천] | **&quot;시각적 경험 작성기에서 잘못된 사용자 입력&quot; 오류**<br>&#x200B;시각적 경험 작성기에서 권장 사항 활동을 편집할 때 활동을 저장하고 닫으려고 할 때 &quot;잘못된 사용자 입력&quot; 오류가 발생했습니다. |  |


## [!DNL Target Standard/Premium] 26.9.6(2026년 9월 24일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **Visual Experience Composer를 통해 SSO가 인증한 페이지에 액세스할 때 무한 리디렉션 루프**<br> Visual Experience Composer에 로드된 페이지 URL이 SSO/로그인 리디렉션 흐름을 거칠 때 Visual Experience Composer는 무한 리디렉션 루프에 들어갔으며 의도한 페이지에 도달하지 않았습니다. | TGT-56233 |

## [!DNL Target Standard/Premium] 26.9.5(2026년 9월 21일)

### 기능

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>콘텐츠 사전 숨김</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>콘텐츠 사전 숨김을 사용하면 Adobe Target 개인화가 변경되려고 하는 섹션만 숨겨 페이지 깜박임을 줄이고 콘텐츠를 로드하는 동안 더 원활한 경험을 제공할 수 있습니다. 이 접근 방식은 전체 페이지를 숨기지 않고 새 활동을 시작할 때 구현 노력을 최소화하는 데 도움이 됩니다.</p>
<p>이전에 제한된 가용성으로 릴리스된 이 기능은 이제 모든 환경에서 사용할 수 있습니다(일반 가용성).</p>
<p>자세한 내용은 <a href="../administrating-target/content-pre-hiding.md">세부 문서</a>를 참조하십시오.</p>
</td>
</tr>
</tbody>
</table>

### 개선 사항

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL Analytics for Target] | **A4T 보고서 링크가 [!DNL Target] UI에 생성되지 않음**<br>&#x200B;기본 보고서 데이터가 [!DNL Target] UI와 [!DNL Adobe Analytics] UI 모두에 표시되더라도 [!DNL A4T] 활동의 경우 **[!UICONTROL 보고서]** 섹션에 보고서 링크가 생성되지 않았습니다. | TGT-56247 |

## [!DNL Target Standard/Premium] 26.9.4(2026년 9월 17일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | 가장 위쪽 페이지 요소의 [!DNL Experience Fragments]에 대해 **[!UICONTROL 다음 항목 앞에 삽입] 컨트롤에 액세스할 수 없음**<br>&#x200B;시각적 경험 작성기에서 페이지 위로 스크롤된 페이지에서 가장 위쪽 요소를 선택하면 **[!UICONTROL 다음 항목 앞에 삽입]** 컨트롤이 선택할 수 없는 보이는 뷰포트 위로 렌더링됩니다. | TGT-55829 |

## [!DNL Target Standard/Premium] 26.9.3(2026년 9월 16일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 보고] | **일부 [!DNL A4T Auto-Target] 보고서에 [!UICONTROL 상승도] 및 [!UICONTROL 신뢰도] 값이 없음**<br>**[!UICONTROL 방문 전환율 최대화]** 최적화 목표를 사용하는 [!DNL A4T Auto-Target] 활동의 경우 기본 **[!UICONTROL 내 기본 지표]** 보고서 지표가 올바르게 확인되지 않았으며 **[!UICONTROL 상승도]** 및 **[!UICONTROL 신뢰도]**&#x200B;이 비어 있습니다. | TGT-56137 |
| [!UICONTROL Analytics for Target] | **[!UICONTROL 보고 Source] 필드는 이제 [!DNL Analytics] 액세스 권한이 없는 라이브 활동에 대해 읽기 전용입니다**<br>&#x200B;이전에는 라이브 활동 소유자가 [!DNL Adobe Analytics]에 액세스할 수 없는 경우 **[!UICONTROL 보고 Source]** 필드와 관련 필드를 편집할 수 있었습니다. | TGT-56089 |

## [!DNL Target Standard/Premium] 26.9.2(2026년 9월 8일)


| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 추천] | **[!DNL New]사용자 인터페이스가 피드 URL을 잘못 인코딩합니다**<br>&#x200B;새 [!DNL Target] 인터페이스의 URL에서 권장 사항 피드를 만들 때 피드 URL이 잘못 인코딩되어 알 수 없는 오류로 인해 피드 만들기가 실패합니다. | TGT-56084 |
| [!UICONTROL 보고] | **자동화된 세그먼트 보고서에 특성 값이 일관되게 표시되지 않습니다**<br>&#x200B;자동화된 세그먼트 보고서는 [!DNL Automated Personalization] 및 [!DNL Auto-Target] 활동에 대한 특성 값과 범위를 일관되게 표시하지 않습니다. 일부 자동화된 세그먼트에는 관련 값 또는 범위 대신 속성 이름만 표시되었습니다. | TGT-55855 |

## [!DNL Target Standard/Premium] 26.9.1(2026년 9월 1일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 대상자] | **활동 전용 대상이 있는 활동 복사가 저장되지 않습니다**<br> A/B 활동이 활동 전용(로컬로 범위 지정된) 대상 규칙과 사용자 지정 코드 수정을 사용하는 경우, 이를 복사하고 복사를 저장하는 데 &quot;잘못된 대상 ID&quot; 오류가 발생합니다. | TGT-55785 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] MCP 서버 — 권장 사항 도구(공개 Beta)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] MCP 서버는 이제 추천 도구를 노출하므로 기준, 컬렉션, 디자인, 프로모션 및 제외를 나열, 검사, 만들기 및 업데이트하고 AI 어시스턴트에서 직접 제품 카탈로그를 검색할 수 있습니다.</p>
<p>이 기능을 사용하려면 <strong>Target Premium</strong>이(가) 있는 권장 사항 사용 테넌트가 필요합니다. Premium이 아닌 계정에서는 사용할 수 없습니다.</p>
<p>자세한 내용은 <a href="../c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md">MCP 서버 도구 참조</a>를 참조하십시오.</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.8.5(2026년 8월 18일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 추천 | **제외 및 컬렉션에 대한 Null 값 필터**<br>&#x200B;이제 [!DNL Recommendations]에서 제외 규칙 및 컬렉션 필터를 정의할 때 **값이 있음** 및 **값이 없음** 연산자를 사용할 수 있습니다. | TGT-55790 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **활동을 저장한 후 VEC 편집기에 클릭 지표 요소가 표시되지 않음**<br>&#x200B;활동 보고서에서 지표가 계속 올바르게 추적되더라도 [!UICONTROL 시각적 경험 작성기]에서 활동에 대한 목표 및 지표를 편집할 때 이전에 구성한 클릭 지표가 표시되지 않는 문제를 해결했습니다. | TGT-55826 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **VEC에 간헐적으로 &quot;수정 사항 없음&quot; 메시지가 표시됨**<br>&#x200B;활성 Experience Targeting 활동에서 기존 수정 사항에 대해 **[!UICONTROL 수정 사항]** 패널이 간헐적으로 &quot;수정 사항 없음&quot;으로 표시되는 문제가 해결되었습니다. | TGT-55842 |

## [!DNL Target Standard/Premium] 26.8.3(2026년 8월 13일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동, 오퍼 및 대상자 | **API/MCP에서 만든 활동, 오퍼 및 대상에 대해 편집 사용**<br>&#x200B;관리 API 및 [!DNL Target] MCP를 통해 만든 활동, 오퍼 및 대상을 이제 [!DNL Target] UI에서 편집할 수 있습니다. [!DNL Adobe Target]API에서 만든 활동이 UI에서 편집되면 UI에서 수정된 것으로 처리됩니다. 사용 권한 및 활동 상태에 따라 [!UICONTROL 복사] 및 [!UICONTROL 삭제]를 포함하여 이전에 제한된 작업을 사용할 수 있습니다. | TGT-55116 |

## [!DNL Target Standard/Premium] 26.8.2(2026년 8월 11일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 대상 | **활동 전용 대상을 사용하는 활동에서 사용자 지정 코드 수정 내용을 복사하여 저장할 수 없습니다**<br>&#x200B;사용자 지정 코드 수정 내용을 추가한 후 활동 전용 대상을 사용한 활동을 복사하는 동안 &quot;잘못된 대상 ID&quot; 오류가 발생하여 저장하지 못하는 문제를 해결했습니다. | TGT-55785 |
| 로컬라이제이션 | **활동 URL의 멀티바이트 문자가 손상되었습니다**<br>&#x200B;활동 URL의 멀티바이트 문자가 [!UICONTROL 시각적 경험 작성기] 및 **[!UICONTROL 충돌]** 탭에서 손상된 것으로 표시되는 문제를 해결했습니다. | TGT-55708 |
| 로컬라이제이션 | **삭제된 디자인을 열 때 지역화되지 않은 오류 메시지**<br>&#x200B;다른 사용자가 삭제한 디자인을 열려고 할 때 **[!UICONTROL 요청된 리소스를 찾을 수 없는 문제를 해결했습니다]** 오류 메시지가 지역화되지 않았습니다. | TGT-50902 |

## [!DNL Target Standard/Premium] 26.8.1(2026년 8월 4일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **[!UICONTROL 경험 대상] 패널에서 잘린 아이콘**<br>&#x200B;활동을 만드는 동안 **[!UICONTROL 추가]** 및 확장/축소 아이콘이 **[!UICONTROL 경험 대상]** 패널에서 숨겨지거나 잘린 문제가 수정되었습니다. | TGT-55372 |

## [!DNL Target Standard/Premium] 26.7.5(2026년 7월 30일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | [!DNL A/B Test (Manual)] 활동에 대한 **베이지안 통계**<br>[!DNL A/B Test (Manual)] 활동은 이제 Welch의 t-테스트에 대한 대안으로 베이지안 통계를 지원합니다. [!UICONTROL 목표 및 설정]에서 통계 방법을 선택하십시오. 베이지안 활동의 보고서에는 [!UICONTROL 통제 이길 확률]과 같은 확률 기반 결정 지표와 빈번한 신뢰 구간 대신 신뢰할 수 있는 구간이 표시됩니다. |  |
| 활동 | [!DNL Auto-Allocate] 활동에 대한 **[!DNL Customer Journey Analytics]보고**<br>[!DNL Auto-Allocate] 활동에서 이제 [!DNL Target] 및 [!DNL Adobe Analytics]&#x200B;(A4T) 외에 [!DNL Customer Journey Analytics]을(를) 보고 소스로 사용할 수 있습니다. |  |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **활동에서 HTML 오퍼를 선택하거나 수정할 수 없음**<br>&#x200B;활동에 특정 HTML 또는 경험 조각 오퍼를 추가하면 [!UICONTROL 시각적 경험 작성기]가 충돌하여 오퍼가 선택되거나 수정되지 않는 문제가 해결되었습니다. | TGT-55732 |

## [!DNL Target Standard/Premium] 26.7.4(2026년 7월 23일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 보고 | **특정 모바일 대상에 대해 전환율 그래프를 사용할 수 없음**<br>&#x200B;특정 모바일 대상에 대해 [!UICONTROL 전환율] 그래프가 렌더링되지 않는 문제를 해결했습니다. | TGT-55611 |
| 보고 | 드롭다운에서 선택할 때 **&quot;mbox 확인함&quot; 전환 목표가 작동하지 않음**<br>&quot;mbox 확인함&quot; 전환 목표에 대해 [!UICONTROL 목표 및 설정]의 드롭다운에서 mbox를 선택하면 mbox 이름이 잘못 저장되어 전환이 기록되지 않는 문제가 해결되었습니다. | TGT-55588 |
| 대상 | **대상 라이브러리 페이지의 레이아웃 문제**<br>&#x200B;측면 탐색이 축소되는 동안 [!UICONTROL 대상 라이브러리] 페이지에서 필터를 사용하도록 설정할 때 발생하는 레이아웃 문제를 해결했습니다. | TGT-55502 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **모바일 버전이 올바르게 로드되지 않음**<br>&#x200B;모바일 보기가 올바르게 로드되지 않도록 [!UICONTROL 시각적 경험 작성기]를 새로 고치는 방법을 제공하지 않는 문제를 해결했습니다. | TGT-54408 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **수정 작업 편집 또는 삭제가 작동하지 않는 문제**<br>&#x200B;수정 내용을 [!UICONTROL 경험 편집] 보기에서 편집하거나 삭제하는 문제가 해결되었습니다. | TGT-55250 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **활동이 로드된 후 찾아보기 모드가 응답하지 않음**<br>&#x200B;수정 사항이 포함된 경험에 대해 [!UICONTROL 찾아보기] 모드가 응답하지 않아 추가 탐색 및 작성을 방해하는 문제가 해결되었습니다. | TGT-55306 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **Salesforce LWC(Shadow DOM) 내에서 요소를 선택할 수 없음**<br> Shadow DOM을 사용하여 [!UICONTROL 시각적 경험 작성기]에서 Salesforce Lightning Web Components 내에 중첩된 요소를 선택할 수 없어 &quot;선택기를 찾을 수 없음&quot; 오류가 발생하는 문제가 해결되었습니다. | TGT-54956 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **중복된 오퍼가 [!UICONTROL 시각적 경험 작성기에 표시됨]**<br>활동 작성 UI에서 수정 및 오퍼가 간헐적으로 중복되어 표시되는 문제를 해결했습니다. | TGT-55685 |
| 관리 | **콘텐츠 생성 도우미의 이름을 [!UICONTROL 콘텐츠 생성]**<br>AI 도우미 콘텐츠 생성 기능의 이름을 [!DNL Target]개의 UI 표면에 걸쳐 [!UICONTROL 콘텐츠 생성]&#x200B;(으)로 변경했습니다. | TGT-55689 |
| 추천 | **프로필 특성을 사용하는 인기도 기반 권장 사항**<br>[!DNL Target]&#x200B;은(는) 이제 국가, 기본 언어 또는 멤버십 수준과 같은 방문자 프로필 특성에 따라 동적으로 인기 권장 사항, 가장 많이 본 항목 및 최상위 판매자를 그룹화할 수 있습니다. (TAPER-7614) |  |
| 추천 | **권장 사항 컬렉션이 [!UICONTROL 컬렉션]과(와) 활동 구성 간에 일치하지 않습니다**<br>&#x200B;활동 구성에서 볼 때 [!UICONTROL 권장 사항] 컬렉션이 [!UICONTROL 권장 사항] > [!UICONTROL 컬렉션] 보기와 비교하여 자격을 갖추지 않은 추가 엔터티를 반환하는 문제를 해결했습니다. | TGT-55554 |

## [!DNL Target Standard/Premium] 26.7.2(2026년 7월 16일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **[!UICONTROL 활동 개요] 페이지에서 잘못된 목표 정보**<br>[!DNL Automated Personalization] 활동에 대한 [!UICONTROL 활동 개요] 페이지에서 최적화 목표 대신 추가 목표가 표시되는 문제를 해결했습니다. | TGT-55553 |
| 활동 | **[!UICONTROL 찾아보기] 모드에서 페이지를 탐색할 때 화면이 응답하지 않음**<br>[!UICONTROL 찾아보기] 모드에서 페이지 사이를 탐색할 때 화면이 응답하지 않는 문제를 해결했습니다. | TGT-55565 |
| 홈페이지 | **최고 수행자] 및 [!UICONTROL 저장]**<br>최고 수행자의 UI를 변경하고 환경을 저장합니다.[!UICONTROL  | TGT-54975 |
| 대상자 | **[!UICONTROL 프로필 스크립트 만들기] 대화 상자의 지역화되지 않은 문자열**<br>[!UICONTROL 프로필 스크립트 만들기] 대화 상자의 문자열이 지역화되지 않은 문제를 해결했습니다. | TGT-51527 |

## [!DNL Target Standard/Premium] 26.7.1(2026년 7월 9일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **[!UICONTROL 활동], [!UICONTROL 대상] 및 [!UICONTROL 오퍼] 페이지에서 원본이 일관되지 않게 표시됨**<br>&#x200B;원본이 [!UICONTROL 활동], [!UICONTROL 대상] 및 [!UICONTROL 오퍼] 페이지에서 일관되지 않게 표시되는 문제를 해결했습니다. | TGT-55247 |
| 활동 | **UI를 통해 편집할 때 활동 소스가 변경됨**<br> UI를 통해 활동을 편집하면 원래 활동 소스가 변경되는 문제가 해결되었습니다. | TGT-55248 |
| 대상자 | **대상자를 편집할 때 잘못된 기본 작업 영역**<br>&#x200B;대상자를 편집한 후 기본 작업 영역이 잘못된 문제를 해결했습니다. | TGT-55510 |
| 보고 | **5월 보고서에 대한 CSV 다운로드 실패**<br> 5월에 대한 CSV 보고서를 다운로드하지 못하는 문제를 해결했습니다. | TGT-55524 |

## [!DNL Target Standard/Premium] 26.6.8(2026년 6월 24일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **API 및 MCP용 Source 필터 만들기 리소스**<br>&#x200B;활동, 대상 및 오퍼 목록 페이지에서 [!UICONTROL Adobe Target API] 또는 [!UICONTROL Adobe Target MCP]에 의한 필터링이 작동하지 않는 문제를 해결했습니다. | TGT-55236 |
| 활동 | **활동 원본 필터 값**<br>[!UICONTROL Adobe Target API] 또는 [!UICONTROL Adobe Target MCP] 원본 필터에 새로 API에서 만든 대상이 표시되지 않는 문제가 해결되었습니다. | TGT-55237 |
| 로컬라이제이션 | **JSON 오퍼 만들기] 모달에서 지역화되지 않은 문자열**<br>&#x200B;활동을 만드는 동안 [!UICONTROL 이름] 및 [!UICONTROL Workspace]을(를) 포함하여 [!UICONTROL JSON 오퍼 만들기] 모달의 문자열이 지역화되지 않은 문제가 해결되었습니다.[!UICONTROL  | TGT-50084 |
| 로컬라이제이션 | **[!UICONTROL 권장 사항] 활동에서 지역화되지 않은 toast 메시지**<br>&#x200B;양식 기반 [!UICONTROL 권장 사항] 활동에서 권장 사항을 추가할 때 지역화되지 않은 toast 메시지가 표시되는 문제를 해결했습니다. | TGT-50463 |
| 로컬라이제이션 | **[!UICONTROL 컬렉션] 및 [!UICONTROL 제외] 대화 상자에서 지역화되지 않은 문자열**<br>&#x200B;항목 페이로드 문자열이 [!UICONTROL 권장 사항]의 [!UICONTROL 컬렉션] 및 [!UICONTROL 제외] 대화 상자에서 지역화되지 않은 문제를 해결했습니다. | TGT-51542 |
| 로컬라이제이션 | **Audiences] 탭의 지역화되지 않은 &quot;승인자&quot; 문자열**<br>[!UICONTROL Audience Library] 페이지의 [!UICONTROL Workspace] 열에서 &quot;승인자&quot; 문자열이 지역화되지 않은 문제를 해결했습니다.[!UICONTROL  | TGT-51751 |

## [!DNL Target Standard/Premium] 26.6.5(2026년 6월 17일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **활동에서 소스에서 삭제된 대상을 사용할 때 오류 발생**<br>&#x200B;활동에서 소스에서 삭제된 대상을 하나 이상 사용함을 나타내는 오류가 표시되는 문제를 해결했습니다. | TGT-55272 |
| [!UICONTROL Analytics for Target] (A4T) | **A4T 보고서가 표시되지 않음**<br> A4T(Analytics for Target) 보고서를 표시하지 않는 [!UICONTROL Analytics for Target] 문제를 해결했습니다. | TGT-55432 |

## [!DNL Target Standard/Premium] 26.6.4(2026년 6월 16일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | 업데이트된 [!DNL Target] UI에서 **[!UICONTROL 저장 및 닫기]**<br>&#x200B;업데이트된 [!DNL Target] UI에서 **[!UICONTROL 저장 및 닫기]** 옵션을 복원했습니다. | TGT-55152 |
| 활동 | **업데이트된 [!DNL Target] UI의 QA URL**<br>&#x200B;업데이트된 [!DNL Target] UI에서 QA URL이 올바르게 작동하지 않는 문제를 해결했습니다. ([TGT-55110](https://jira.corp.adobe.com/browse/TGT-55110)) |  |
| 로컬라이제이션 | **활동 개요 그래프 보고서의 지역화되지 않은 백분율 형식**<br>&#x200B;백분율 형식이 차트에서 **[!UICONTROL 활동 개요]** 페이지의 **[!UICONTROL 보고서]** 탭에 있는 **[!UICONTROL 그래프 보기]**&#x200B;에서 지역화되지 않은 문제가 수정되었습니다. | TGT-50100 |
| 로컬라이제이션 | **활동 URL의 일본어 문자**<br>&#x200B;활동을 저장한 후 **[!UICONTROL 활동 개요]** 페이지와 활동 목록에서 활동 URL의 일본어 문자가 손상된 것으로 표시되는 문제를 해결했습니다. | TGT-53459 |
| 로컬라이제이션 | **기본 활동 이름에 지역화되지 않은 타임스탬프**<br>&#x200B;활동을 만드는 동안 기본 활동 이름을 유지할 때 타임스탬프가 활동 제목에 지역화되지 않은 문제를 해결했습니다. | TGT-53273 |
| [!UICONTROL 추천] | **피드를 만든 후 URL에 있는 멀티바이트 문자**<br>&#x200B;피드를 만든 후 URL에서 멀티바이트 문자가 손상된 것으로 표시되는 문제를 해결했습니다. | TGT-54793 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.6.3(2026년 6월 11일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 로컬라이제이션 | **활동을 만드는 동안 대상 달력 모달에서 지역화되지 않은 주의 첫째 날**<br>&#x200B;활동을 만드는 동안 **[!UICONTROL 만들기]**, **[!UICONTROL 편집]** 및 **[!UICONTROL 중복 대상]** 모달에서 첫 번째 날이 일정에서 지역화되지 않은 문제를 해결했습니다. | TGT-50510 |
| 로컬라이제이션 | **활동 개요 보고서에서 지역화되지 않은 백분율 형식**<br>&#x200B;백분율 형식이 **[!UICONTROL 활동 개요]** 페이지의 **[!UICONTROL 보고서]** 탭에 있는 테이블에서 지역화되지 않은 문제를 해결했습니다. | TGT-50094 |
| 로컬라이제이션 | **지역화되지 않은 [!UICONTROL 기준 만들기] 대화 상자의 숫자 형식**<br>&#x200B;숫자 형식이 **[!UICONTROL 권장 사항]**&#x200B;의 **[!UICONTROL 기준 만들기]** 대화 상자에서 지역화되지 않은 문제를 해결했습니다. | TGT-52250 |

## [!DNL Target Standard/Premium] 26.6.1(2026년 6월 4일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **[!UICONTROL 활동 개요]**<br>의 활동 URL이 완전하지 않습니다. [!UICONTROL 활동 개요]에 활동에 대한 전체 URL이 표시되지 않는 문제가 해결되었습니다. | TGT-54029 |
| 활동 | **활동 보고서의 지역화되지 않은 날짜 형식**<br>**[!UICONTROL 미리 설정된 날짜 범위]** 드롭다운 목록에서 **마지막 X일** 옵션을 선택한 경우 **[!UICONTROL 보고서]** 탭에서 날짜 형식이 지역화되지 않은 문제를 해결했습니다. | TGT-51637 |
| 활동 | **특정 GB18030 문자를 사용하여 양식 기반 활동을 [!UICONTROL 위치]**<br>에 저장할 수 없습니다.**[!UICONTROL &#x200B;위치&#x200B;]**필드에 특정 GB18030 문자가 들어 있을 때 양식 기반 활동을 저장할 수 없는 문제를 해결했습니다. | TGT-46980 |
| [!UICONTROL 대상자] | **중국어(간체) 및 중국어(번체)에 대한 대상 흐름 만들기에서 지역화되지 않은 일정**<br>&#x200B;대상 흐름 만들기 중에 **[!UICONTROL 일정]** 특성의 **[!UICONTROL 시작]** 및 **[!UICONTROL 끝]** 필드에 있는 일정이 중국어(간체) 및 중국어(번체) 로케일에서 지역화되지 않은 문제가 해결되었습니다. | TGT-50619 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **업데이트된 활동 빌더에서 현지화되지 않은 도구 설명**<br>&#x200B;업데이트된 [!UICONTROL 시각적 경험 작성기] 활동 빌더에서 **[!UICONTROL 개선]** 및 **[!UICONTROL 콘텐츠]** 정보 도구 설명이 현지화되지 않은 현지화 문제를 해결했습니다. | TGT-53721 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **지역화되지 않은 [!UICONTROL 경험 대상]**<br>왼쪽 레일의**[!UICONTROL &#x200B;경험 대상&#x200B;]**에 있는**[!UICONTROL &#x200B;모든 방문자&#x200B;]**문자열이 [!UICONTROL 시각적 경험 작성기]에서 지역화되지 않은 문제가 수정되었습니다.][!UICONTROL  | TGT-50086 |
| [!UICONTROL 보고서] | **지역화되지 않은 날짜 형식 [!UICONTROL 사전 설정 만들기] 창에서**<br>&#x200B;지역화되지 않은 날짜 형식 **[!UICONTROL 사전 설정 만들기]** 창의 **[!UICONTROL 날짜 범위]** 필드에서 날짜 형식이 지역화되지 않은 문제를 해결했습니다. | TGT-49239 |
| 로컬라이제이션 | **GB18030 문자가 여러 영역에 표시됨**<br>&#x200B;일부 개인 사용 영역 문자가 **[!UICONTROL 대상]** UI, **[!UICONTROL 관리]** > **[!UICONTROL 속성]**, 모바일 뷰포트 구성 및 알림 알림에서 문자로 잘못 표시되는 문제가 수정되었습니다. | TGT-49622, TGT-49623, TGT-49624, TGT-49625 |

## [!DNL Target Standard/Premium] 26.5.2(2026년 5월 14일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 관리 | **허용된 URL에 대한 정규식 유효성 검사**<br>&#x200B;올바른 유효성 검사 없이 **[!UICONTROL 허용된 URL]** 필드에 잘못된 정규식을 입력할 수 있는 문제를 해결했습니다. | TGT-55095 |
| 대상 | **[!UICONTROL 대상자 편집] 대화 상자의 단추**<br>**[!UICONTROL 대상자 편집]** 대화 상자의 단추가 더 이상 올바르게 렌더링되지 않는 문제를 해결했습니다. | TGT-54638 |

<table>
<thead>
<tr>
<th>[!BADGE 새 항목]{type=Positive} <strong>[!DNL Adobe Target] MCP 서버(공개 Beta)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] 는 이제 MCP 호환 애플리케이션 내에서 직접 실험, 개인화 및 보고 작업을 수행하는 MCP(Model Context Protocol) 서버를 제공합니다. 이 통합을 통해 마케팅 및 기술 담당자는 A/B 테스트를 검사하고, 성능 보고서를 분석하고, 대상 및 오퍼를 탐색할 수 있습니다. 이 모든 작업은 여러 UI 화면을 탐색하거나 [!DNL Adobe Target] REST API에 대한 쿼리를 작성하는 대신 자연어 프롬프트를 사용합니다. 이 기능은 현재 <strong>클라우드 웹</strong>, <strong>클라우드 데스크톱</strong>, <strong>클라우드 코드</strong>, <strong>커서</strong> 및 <strong>ChatGPT</strong>에서 사용할 수 있습니다.</p>
<p>이 기능은 공용 Beta의 모든 고객이 사용할 수 있습니다.</p>
<p>자세한 내용은 [[!DNL Adobe Target] MCP 서버](../c-integrating-target-with-mac/mcp/target-mcp.md)를 참조하십시오.</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.5.3(2026년 5월 21일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 새로운 기능] 페이지 | **새 [!UICONTROL 새로운 기능] 페이지**<br>&#x200B;최신 기능, 개선 사항 및 업데이트를 찾을 수 있도록 [!DNL Adobe Target] UI에 새 **[!UICONTROL 새로운 기능]** 페이지를 추가했습니다. | TGT-55137 |
| 활동 | **[!UICONTROL Automated Personalization] 활동에서 타깃팅을 편집할 때 잘못된 경험이 선택됨**<br> AP([!UICONTROL Automated Personalization]) 활동에서 **[!UICONTROL 타깃팅]** 단계를 편집하는 동안 잘못된 경험을 선택할 수 있는 문제가 해결되었습니다. | TGT-55176 |
| 활동 | **예약된 활동을 닫을 때 이전 날짜**<br>&#x200B;예약된 활동을 닫을 이전 날짜를 선택할 수 없는 문제를 해결했습니다. | TGT-55163 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.5.1(2026년 5월 7일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **[!UICONTROL 그래프 보기]가 테이블 및 다운로드와 동기화되지 않음**<br>&#x200B;활동 보고서에 **[!UICONTROL 표 보기]** 및 다운로드한 보고서에 올바른 값이 표시되더라도 일부 날짜 범위에 대해 **[!UICONTROL 그래프 보기]**&#x200B;에서 누락되거나 0인 지표가 표시되는 문제가 해결되었습니다. | TGT-54998 |
| [!UICONTROL 대상자] | **대상 사용 목록이 완전히 렌더링되지 않음**<br>&#x200B;추가 활동이 해당 대상과 연결되어 있더라도 대상 세부 정보의 **[!UICONTROL 사용]** 섹션에 매핑된 활동의 하위 집합만 표시되는 문제가 해결되었습니다. | TGT-55094 |
| [!UICONTROL 관리] | **마지막 옥텟 IP 난독화를 더 명확하게 확인**<br>**[!UICONTROL 관리]** > **[!UICONTROL 구현]**&#x200B;에서 **[!UICONTROL 방문자 IP 주소 난독화]**&#x200B;을(를) **[!UICONTROL 마지막 옥텟]**(으)로 변경하면 [!DNL Target]에서 방문자 IP 주소의 마지막 옥텟을 숨긴다는 확인 대화 상자가 표시됩니다. | TGT-44821 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **EEC(고급 경험 작성기)가 있는 비어 있거나 불완전한 페이지**<br>&#x200B;향상된 경험 작성기&#x200B;]**를 사용하도록 설정한 경우 [!UICONTROL 시각적 경험 작성기]에서 편집기의 사이트를 로드하지 못하는 문제가 해결되었습니다.**[!UICONTROL  | TGT-54576 |

## [!DNL Target Standard/Premium] 26.4.4(2026년 4월 28일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **보고서의 대상 필터 오류**<br>**[!UICONTROL 목표 및 설정]** 내에서 대상 필터를 변경하면 [!DNL Target] 사용자 인터페이스의 보고 섹션에 오류가 발생하는 문제가 해결되었습니다. | TGT-55006 |
| 활동 | **우선 순위별 활동 정렬**<br>&#x200B;활동 목록에서 **[!UICONTROL 우선 순위]** 열 머리글을 사용하여 우선 순위별 정렬을 추가했습니다. 오름차순 및 내림차순은 정렬 가능한 다른 열과 일치합니다. | TGT-54948 |
| 활동 | **저장 후 추가 활동 속성이 유지되지 않음**<br>&#x200B;활동을 저장하고 다시 연 후 특정 **[!UICONTROL 속성]** 선택이 지속되지 않는 문제를 해결했습니다. | TGT-53889 |
| 로컬라이제이션 | **[!UICONTROL 페이지 배달에 대한 일본어 레이블] 규칙 연산자**<br>&#x200B;일본어 UI에서 페이지 배달 규칙 연산자 레이블에 대한 읽을 수 없거나 손상된 문자열을 수정했습니다. | TGT-53097 |
| API | `segmentId`**<br>에 대한 **보고 [!DNL GraphQL] API 지원 [!DNL GraphQL] API에 `segmentId`을(를) 추가했습니다. | TGT-55021 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **편집기에서 잘못된 경험에 수정 사항이 표시됨**<br>[!UICONTROL 시각적 경험 작성기]에서 경험 간을 전환한 후 삭제나 다른 수정 사항이 잘못된 경험에 표시될 수 있는 문제를 해결했습니다. | TGT-54955 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **삽입 HTML을 삭제할 때 수정 사항이 제거됨**<br>&#x200B;추가 **[!UICONTROL HTML]** 블록을 삭제하고 **[!UICONTROL 다음 항목 앞에 삽입]** 또는 **[!UICONTROL 다음 항목 뒤에 삽입]**&#x200B;과(와) 함께 추가한 문제 또한 CSS 선택기가 없는 연결된 수정 사항을 제거했습니다. | TGT-54530 |

## [!DNL Target Standard/Premium] 26.4.3(2026년 4월 9일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **일부 활동에서 위치 누락**<br>&#x200B;일부 활동에서 **[!UICONTROL 위치]**&#x200B;가 누락되는 문제를 해결했습니다. | TGT-54951 |
| 활동 | **보고 지표 열 순서**<br>&#x200B;업데이트된 [!DNL Target] 인터페이스를 사용하면 전체 선택을 지우고 순차적으로 지표를 다시 추가하지 않고 보고 지표의 순서를 변경할 수 있습니다. 이전에는 사용자가 모든 지표를 선택 취소하고 원하는 순서로 다시 선택해야 했습니다. 이전에는 많은 지표가 활성화되어 있을 때와 열 배치를 조정하여 수평 스크롤을 제한할 때 시간이 오래 걸렸습니다. | TGT-53044 |

<!--
|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.4.2(2026년 4월 7일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **추가 보기에 적용할 때 사용자 지정 코드가 보존됨**<br>&#x200B;동일한 **[!UICONTROL 활동]**&#x200B;에서 다른 **[!UICONTROL 보기]**&#x200B;에 대한 사용자 지정 코드를 추가하거나 저장할 때 하나의 **[!UICONTROL 보기]**&#x200B;에 적용된 사용자 지정 코드가 제거될 수 있는 문제를 해결했습니다. | TGT-53933 |

## [!DNL Target Standard/Premium] 26.4.1(2026년 4월 2일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **활동 보기에 표시되는 대상 특성**<br>**[!UICONTROL 활동]**&#x200B;에서 본 대상 규칙 세부 정보에 **[!UICONTROL 대상]** 섹션에서 동일한 대상을 열 때 나타나는 특정 특성이 표시되지 않는 문제가 해결되었습니다. | TGT-54742 |
| 활동 | **활동 목록 페이지의 CSV 내보내기**<br>&#x200B;사용자 인터페이스에서 활동 목록을 내보낼 수 있도록 **[!UICONTROL CSV 내보내기]** 작업을 추가했습니다. 필터를 적용하는 시기를 비롯하여 일상적인 내보내기를 위한 API에만 의존하지 않고 활동 목록을 내보낼 수 있습니다. | TGT-51466 |
| 활동 | **선택기를 찾을 수 없을 때 플래그가 지정된 경험 수정 사항**<br>&#x200B;이제 경험 수정 사항을 실행하여 선택기 존재 확인을 실행합니다. 선택기를 페이지에서 찾을 수 없을 때는 수정 사항이 유효하지 않은 것으로 플래그가 지정됩니다. | TGT-54815 |
| 활동 | **[!UICONTROL 자동화된 개인화] 활동**<br>&#x200B;사용자가 자동화된 개인화 활동을 안전하게 만들기, 편집 또는 관리할 수 없도록 하는 인터페이스 및 활동 로드 문제가 해결되었습니다. 이로 인해 캠페인 설정이 차단되고 개인화 사용 사례가 지연되었습니다. | TGT-54421 |
| 대상 | **활동에서 대상을 만들 때 대상 이름 및 설명이 표시됨**<br>&#x200B;활동 흐름에서 대상을 만들거나 편집할 때 **[!UICONTROL 대상]**&#x200B;에서 대상을 직접 만들 때와 비교하여 대상 **[!UICONTROL 이름]** 및 **[!UICONTROL 설명]** 필드가 명확하게 두드러지지 않는 문제를 해결했습니다. | TGT-54837 |
| 통찰력 | 인사이트에 대한 **[!UICONTROL 라이브 활동] 카운트**<br>&#x200B;인사이트 대시보드의 **[!UICONTROL 라이브 활동]** 지표가 **[!UICONTROL 모든 활동]**&#x200B;에 라이브로 표시된 활동 수보다 더 많은 합계를 보고할 수 있는 문제를 해결했습니다. | TGT-54788 |
| 추천 | **[!UICONTROL 전역 제외]**<br>의 긴 ID 목록**[!UICONTROL &#x200B;전역 제외&#x200B;]**에 있는 긴 ID 목록을 붙여넣거나 입력하면 업데이트된 인터페이스에서 기존 ID와 비교하여 잘려서 불완전한 제외 목록이 발생하는 문제가 해결되었습니다. | TGT-54422 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **시각적 경험 작성기의 EEC(고급 경험 작성기) 상태 표시기]**<br>EEC 표시기는 고급 경험 작성기의 사용 여부를 나타냅니다. [!UICONTROL 프레젠테이션이 비대화형 상태 표시로만 제공되므로 더 이상 대화형 토글과 유사하지 않도록 수정되었습니다. | TGT-54828 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **시각적 경험 작성기에서 왼쪽 레일을 축소 가능]**<br>편집을 위해 활동을 여는 동안 왼쪽 레일을 축소할 수 있습니다. [!UICONTROL 이렇게 하면 작은 디스플레이를 포함하여 여러 대상 및 페이지를 포함하는 활동에 대한**[!UICONTROL &#x200B;구성 요소&#x200B;]**및**[!UICONTROL &#x200B;속성&#x200B;]**에 대한 액세스가 향상됩니다. | TGT-54269 |

## [!DNL Target Standard/Premium] 26.3.7(2026년 3월 26일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 대상 | **대상 인터페이스의 대상 소스 레이블 정확도**<br> Adobe Experience Platform의 Adobe Target v2 대상에서 오는 대상이 **Adobe Experience Platform** 대신 소스로 **Adobe Experience Cloud**&#x200B;와 함께 나타날 수 있는 문제를 해결했습니다. 이 업데이트는 대상자를 필터링하고 검토할 때 소스 레이블 일관성을 향상시킵니다. | TGT-54802 |

## [!DNL Target Standard/Premium] 26.3.6(2026년 3월 23일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **새 시각적 경험 작성기 UI에서 인증 후 간헐적인 회색 화면**<br>&#x200B;사용자가 새 시각적 경험 작성기에 로그인한 후 회색 화면을 간헐적으로 볼 수 있어 더 이상 편집할 수 없는 문제가 해결되었습니다. 이 업데이트는 사후 인증 로드 안정성을 향상시킵니다. | TGT-54626 |

## [!DNL Target Standard/Premium] 26.3.4(2026년 3월 19일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **디자인/찾아보기 모드 선택이 Visual Experience Composer 웹 편집기에 표시됩니다**<br>&#x200B;이 수정 사항으로 디자인, 찾아보기 및 미리보기 모드 간 전환이 제대로 작동하지만 인터페이스에 활성 모드가 명확하게 표시되지 않는 문제가 해결되었습니다. 이제 선택한 모드가 가시적으로 강조 표시되어 현재 모드 상태를 확인할 수 있습니다. | TGT-54790 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **Visual Experience Composer(Chrome)의 개인 네트워크 URL**<br> Chrome은 로컬 네트워크 액세스가 허용되지 않는 한 개인 네트워크의 페이지를 차단할 수 있습니다. 이제 **[!UICONTROL 시각적 경험 작성기]**&#x200B;에서 프레이밍 Experience Cloud에서 사용하는 권한을 요청하므로 Chrome에서 자동으로 실패하는 대신 허용 프롬프트를 표시할 수 있습니다. 액세스를 허용하면 사용자 환경에서 지원할 때 내부 URL이 VEC에 로드될 수 있습니다. | TGT-54346 |

## [!DNL Target Standard/Premium] 26.3.2(2026년 3월 10일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **경험의 직접 오퍼 변경 사항이 저장되지 않습니다**<br>&#x200B;이 수정 사항은 활동 경험 내에서 직접 오퍼에 대한 수정 사항이 저장되지 않는 문제를 해결합니다. 이전에는 사용자가 직접 오퍼를 열고 변경한 후 저장하면 변경 사항이 처음에 반영되었지만 오퍼를 다시 열 때는 손실되었습니다. 이 수정 사항은 오퍼가 다시 열릴 때 직접 오퍼에 대한 변경 사항이 제대로 저장되고 유지되도록 합니다. | TGT-54653 |
| 구현 | **구현 화면에서 깜박임 관리 추가 토글**<br>&#x200B;깜박임 관리 설정의 사용을 제어하기 위해 [!UICONTROL 구현] 화면에 새로운 토글이 추가되었습니다. 이 토글을 사용하면 관리자가 구현 화면에서 직접 플리커 관리를 구성할 수 있습니다. | TGT-52247 |
| 개요 | **개요 페이지에 대상 및 경험의 전체 이름 표시**<br>&#x200B;이 개선 사항은 대상 및 경험의 전체 이름을 표시하도록 [!UICONTROL 개요] 페이지를 업데이트합니다. 이전에는 긴 이름이 잘리고 완전히 표시되지 않았으므로 사용자가 모든 텍스트를 세 번 클릭하여 전체 이름을 볼 수 있도록 선택해야 했습니다. 업데이트에서는 전체 대상 및 경험 이름이 표시되므로 사용자가 활동 구성을 보다 쉽게 식별하고 검토할 수 있습니다. | TGT-53323 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **VEC 변경 내용이 Shadow DOM(Salesforce Lightning Web Components)을 사용하여 사이트에 반영되지 않음**<br>&#x200B;이 수정 사항은 Adobe Target에서 변경한 내용(예: CTA 색상 변경)이 Lightning Web Components(LWC)를 사용하여 Salesforce 기반 사이트의 라이브 사이트에 저장되거나 반영되지 않는 문제를 해결합니다. CMS이 Target 활동의 업데이트를 수락하지 않으며 이 문제는 A/B 테스트 및 기타 활동 유형에서 일관되게 발생했습니다. | TGT-54059 |

### [!DNL Target Standard/Premium] 26.3.1(2026년 3월 3일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **추가 보기에 적용할 때 사용자 지정 코드가 손실됨**<br>&#x200B;이 수정 사항은 추가 보기에 사용자 지정 코드를 추가하고 적용할 때 한 보기에 적용된 사용자 지정 코드가 손실되는 문제를 해결합니다. 이전에는 사용자가 활동의 여러 보기에 사용자 지정 코드를 적용하면 이전에 적용된 사용자 지정 코드가 사라졌습니다. 이 수정 사항을 사용하면 추가 보기에 수정 사항을 적용할 때 사용자 지정 코드가 모든 보기에서 올바르게 보존됩니다. | TGT-54230 |
| 기준 | **프로필 매개 변수 &#39;In Between&#39; 규칙이 기준에 저장되지 않습니다**<br>&#x200B;이 수정 사항은 프로필 매개 변수에 대해 **In Between** 연산자를 사용하는 기준 규칙이 올바르게 저장되지 않는 문제를 해결합니다. 이전에는 사용자가 **In Between** 연산자로 규칙을 구성하고 범위 값을 입력하면 기준이 성공적으로 저장된 것으로 표시되었지만 기준을 다시 열거나 편집할 때는 규칙이 사라졌습니다. 이 수정 사항을 통해 기준을 다시 열 때 **In Between** 규칙이 올바르게 저장되고 유지됩니다. | TGT-54498 |
| 통찰력 | **모든 활동 이후의 Insights 페이지 위치 변경**<br>&#x200B;탐색에서 **모든 활동** 페이지 다음에 **Insights 페이지** 위치가 표시되도록 업데이트되었습니다. 이제 모든 활동 페이지가 대상 애플리케이션의 기본 페이지입니다. | TGT-54672 |
| 탐색 | **왼쪽 탐색을 축소 가능하게 만들기**<br>&#x200B;이제 왼쪽 탐색을 축소 가능하며 모든 탭에서 확장할 수 있습니다. 축소하면 아이콘에 도구 설명이 표시됩니다. 확장하면 아이콘과 텍스트가 모두 표시됩니다. 이 향상된 기능을 통해 사용자는 탐색 옵션에 대한 빠른 액세스를 유지하면서 필요할 때 더 많은 화면 공간을 사용할 수 있습니다. | TGT-54608 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **백엔드가 null을 반환하는 경우 기본 experienceEditorType이 &quot;visual&quot;입니다.**<br>&#x200B;이 수정 사항은 일부 시나리오에서 `experienceEditorType` 값이 null로 반환되어 편집기 유형이 제대로 초기화되지 않은 UI에서 의도하지 않은 동작이 발생하는 문제를 해결합니다. | TGT-54690 |

### [!DNL Target Standard/Premium] 26.2.2(2026년 2월 16일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **활동에 이미지를 추가할 수 없음 - 알 수 없는 오류**<br>&#x200B;이 수정 사항은 사용자가 활동에서 이미지를 추가하거나 바꾸려고 할 때 &quot;알 수 없는 오류&quot;가 발생하는 문제를 해결합니다. 이 문제는 Scene7 URL 동기화 및 인증 실패와 관련되어 있습니다. 이 수정 사항을 통해 시각적 경험 작성기에서 이미지를 올바르게 추가하고 바꿀 수 있습니다. | TGT-54137 |

### [!DNL Target Standard/Premium] 26.2.1(2026년 2월 8일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 속성 | **제거 후 속성 토큰이 자동으로 다시 추가되지 않습니다**<br>&#x200B;이 수정 사항은 사용자가 활동을 편집할 때 선택하지 않은 속성 토큰이 자동으로 다시 추가되는 문제를 해결합니다. 이전에는 사용자가 자동 감지 속성을 제거하고 여러 단계를 탐색하면 시스템에서 경고나 프롬프트 없이 제거된 속성을 다시 도입하여 예기치 않은 속성에서 활동이 활성화되었습니다. 업데이트는 속성 토큰이 제거되면 이후의 모든 편집 및 탐색 중에 제거된 상태로 유지되도록 합니다. | TGT-54040 |

### [!DNL Target Standard/Premium] 26.1.2(2026년 1월 30일)

<table>
<thead>
<tr>
<th>[!BADGE 새 항목]{type=Positive} <strong>Adobe Target 통찰력 대시보드</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>이제 Adobe Target에는 조직이 실험 및 개인화를 위해 Target을 사용하는 방법에 대한 높은 수준의 보기를 제공하는 새로운 인사이트 대시보드가 포함되어 있습니다. 대시보드에는 라이브 활동, 활동 라이브 및 수정됨, 완료된 활동, 게시된 활동 및 A/B 테스트 활동과 같은 주요 지표가 표시됩니다. 시간 범위 선택기를 사용하여 2025년의 요약 보기를 포함하여 다양한 기간의 트렌드를 살펴보십시오. 이 대시보드는 시간이 지남에 따라 채택 및 활동을 추적하는 지속적인 방법으로 계속 사용할 수 있습니다.</p>
<p><a href="/help/main/c-activities/insights-dashboard.md">Adobe Target 통찰력 대시보드</a>를 참조하세요.</p>
</td>
</tr>
</tbody>
</table>

| 영역 | 변경 | 문제 |
|---|---|---|
| 관리 | **허용 목록에추가된 URL 관리 기능**<br>&#x200B;허용된 원격 오퍼 URL 패턴을 관리하기 위해 새로운 &quot;허용 목록에추가된 URL&quot; 관리 기능이 [!UICONTROL 관리] 섹션에 추가되었습니다. 이 기능에는 표에 허용 목록에추가된 URL을 표시하고, URL을 검색 및 필터링하고, 모달 대화 상자를 통해 새 URL을 추가하고, 확인을 통해 URL을 삭제하는 기능이 포함됩니다. 이 기능을 통해 고객이 원격 오퍼에 사용할 수 있는 URL을 제어할 수 있으므로 보안과 규정 준수가 향상됩니다. | TGT-54486 |
| 통찰력 | **GraphQL에서 createdAt 및 modifiedAt에 의한 필터링 지원**<br>`createdAt` 및 `modifiedAt` 날짜 필드별로 활동 필터링 지원이 GraphQL API에 추가되었습니다. 이러한 향상된 기능을 통해 Target UI에서 정확한 필터링을 수행하고, 클라이언트측 데이터 처리를 줄이며, 필터링된 활동 데이터를 검색하기 위해 여러 API 호출이 필요하지 않습니다. | TGT-54499 |


### [!DNL Target Standard/Premium] 26.1.1 (2026년 1월 18일 월요일)

| 영역 | 변경 | 문제 |
|---|---|---|
| 활동 | **활동을 복사할 수 없음 - 잘못된 사용자 입력**<br>&#x200B;활동을 복사할 때 사용자에게 유용하지 않은 &quot;잘못된 사용자 입력&quot; 오류가 표시되는 문제가 해결되었습니다. 이전에는 활동이 중복되면 해당 작업 영역별 속성 할당이 유지되지 않으므로 ABAactivity에 기본이 아닌 작업 영역에 속하는 속성이 하나 이상 필요하므로 백엔드가 저장 요청을 거부했습니다. 이 불일치로 UI에 일반 오류가 발생하여 사용자에게 지침이 없습니다. 이 수정 사항을 사용하면 복사 작업 중에 작업 공간 할당이 올바르게 유지되므로 사용자가 복사한 활동을 수정 없이 저장할 수 있고 잘못된 유효성 검사 오류를 방지할 수 있습니다. | TGT-54282 |
| 활동 | **웹 편집기 오퍼의 작업 영역 열 사용**<br>&#x200B;이 업데이트는 웹 편집기의 다른 작업 영역에 나타나는 [!UICONTROL 기본 Workspace]의 오퍼로 인해 발생하는 고객 혼란을 해결합니다. 이 동작은 설계된 대로 작동하지만 [!UICONTROL 기본 Workspace] 오퍼는 모든 작업 영역에 의도적으로 표시되지만, 특히 &quot;승인자&quot;와 같은 기본이 아닌 작업 영역에서 활동을 만들 때 UI가 작업 영역 원본을 명확하게 하지 않았다고 고객이 보고했습니다. 명확성을 개선하기 위해 웹 편집기의 오퍼 목록에서 [!UICONTROL Workspace] 열을 활성화하여 사용자가 각 오퍼가 속한 작업 영역을 쉽게 구별하고 표시되는 추가 오퍼를 잘못 해석할 수 있습니다. | TGT-54138 |
| 활동 | **target=&quot;_blank&quot;인 링크가 새 탭에서 열림**<br>&#x200B;이 수정 사항은 [!UICONTROL 찾아보기] 모드를 클릭할 때 ~target=&quot;_blank&quot;~인 링크가 포함된 작성된 웹 사이트가 새 브라우저 탭에서 열려 편집기의 미리 보기 환경을 중단하는 문제를 해결합니다. 이 동작은 앵커 요소가 변형되고 편집기 내에서 탐색을 유지하기 위해 대상이 재정의되는 기존 UI에서와 달리, 작성된 페이지의 기본 링크 속성이 확장의 주입된 JavaScript에 의해 가로채지지 않았기 때문에 발생했습니다. 업데이트를 통해 ~target=&quot;_blank&quot;~을(를) 사용하는 링크가 이제 웹 편집기에서 제대로 처리되므로 작성하는 동안 외부 탭이 더 이상 열리지 않습니다. | TGT-54134 |
| 활동 | **속성 경고 선택 해제**<br>&#x200B;이 업데이트에서는 활동 편집기에서 자동 감지된 속성을 선택 해제할 때 사용자에게 명확하게 알리는 시각적 경고를 제공합니다. 이전에는 자동 감지된 속성을 제거해도 속성이 영구적으로 삭제된다는 표시가 없으므로 타깃팅 구성이 실수로 손실됩니다. 이 수정 사항은 기존 UI의 비헤이비어와 일치하는 경고 아이콘을 추가하여 속성을 선택 해제하면 활동에서 제거됨을 사용자에게 알립니다. | TGT-54121 |
| 활동 | **[!UICONTROL 작업 영역] 드롭다운은 [!UICONTROL 사용자] 섹션**<br>&#x200B;에서 20개로 제한됩니다. 이 수정 사항은 사용자가 더 많은 작업 영역에 액세스할 수 있는 경우에도 [!UICONTROL 관리] > [!UICONTROL 사용자] 섹션의 [!UICONTROL 작업 영역] 드롭다운에 20개의 작업 영역만 표시되는 문제를 해결합니다. `licenseGroups`에 대한 기본 GraphQL 호출도 20개의 결과로 제한되어 사용자가 조직의 더 많은 작업 영역에 액세스할 수 있더라도 UI에 불완전한 목록이 표시됩니다. 업데이트에서는 이 엄격한 제한이 제거되므로 이제 사용 가능한 작업 영역의 전체 세트가 반환되고 올바르게 표시됩니다. | TGT-53820 |
| 활동 | **오퍼 모달에 작업 영역 열이 표시되지 않는 문제가 해결되었습니다.**<br>&#x200B;오퍼 모달에 업데이트된 UI에 작업 영역 열이 표시되지 않는 문제가 해결되었습니다. 이로 인해 [!UICONTROL 기본 Workspace]의 오퍼가 출처를 표시하지 않고 선택한 작업 영역의 오퍼와 함께 표시되므로 고객에게 혼동이 발생했습니다. 이제 작업 영역 열이 활성화되어 고객이 각 오퍼가 속한 작업 영역을 명확하게 식별할 수 있습니다. | TGT-52320 |
| 속성 | **활동 편집에서 자동 검색 속성이 이미 제거된 경우 이 속성을 추가하지 않아야 합니다.**<br>&#x200B;이 수정 사항은 활동을 편집하면 사용자가 이전에 제거한 자동 검색 속성이 자동으로 다시 시작되는 문제를 해결합니다. 편집을 위해 활동을 다시 열 때 시스템에서 제거된 속성을 잘못 복원하여 [!UICONTROL 속성 목록]에서 일관되지 않은 동작과 혼동을 초래했습니다. 업데이트는 자동 검색 속성이 제거되면 이후에 편집하는 동안 제거된 상태로 유지되며 사용자가 명시적으로 다시 추가하지 않으면 다시 나타나지 않습니다. | TGT-54182 |
| 속성 | **이미 제거된 경우 자동 검색 속성을 추가하지 마십시오**<br>&#x200B;이 수정 사항을 사용하면 사용자가 활동에서 자동 검색 속성을 수동으로 제거한 후 활동 편집기 내에서 이후에 탐색하는 동안 시스템에서 더 이상 자동 검색 속성을 다시 도입하지 않습니다. 이전에는 사용자가 자동 검색 속성을 선택 취소하고 [!UICONTROL 타깃팅] 단계로 이동한 다음 [!UICONTROL 경험]&#x200B;(으)로 돌아오면 편집기에서 활동 편집기 상태 슬라이스에 저장된 자동 검색 목록을 기반으로 제거된 속성을 다시 채웁니다. 업데이트된 논리는 이제 자동 감지된 속성을 ~ActivityState~ 슬라이스의 현재 속성과 비교하고, 사용자가 이미 제거한 자동 감지된 속성을 다시 추가하는 것을 방지합니다. 이렇게 하면 여러 단계에서 일관된 동작이 발생하고 사용자 의도를 따릅니다. | TGT-54181 |
| 속성 | **자동 감지된 텍스트를 속성 목록에 추가**<br>&#x200B;이 향상된 기능은 [!UICONTROL 속성 목록]을 업데이트하여 시스템에서 자동으로 감지된 모든 속성에 레이블을 지정합니다. 자동 검색 속성이 사용자가 볼 수 있는 [!UICONTROL 속성 목록]에도 있으면 이제 ~ActivityEditorSlice~ 상태에 저장된 값을 사용하여 이름 옆에 &quot;(자동 검색)&quot; 텍스트가 표시됩니다. 이렇게 하면 기존 UI의 동작이 미러링되며 사용자가 수동으로 선택한 속성과 자동으로 식별된 속성을 쉽게 구분할 수 있습니다. | TGT-54120 |
| 속성 | **자동 감지된 [!UICONTROL 속성]을(를) 상태에 추가**<br>&#x200B;이 업데이트는 ~ActivityEditorSlice.ExperienceEditor~ 상태가 웹 편집기에서 활동 [!UICONTROL 경험] 탭으로 전달된 모든 자동 감지된 속성 ID의 최신 목록을 일관되게 유지하도록 합니다. 사용자가 [!UICONTROL 경험] 탭으로 이동할 때마다 중복을 방지하면서 새로 감지된 속성으로 상태가 새로 고쳐져 정확한 추적이 보장되고 안정적인 다운스트림 동작이 보장됩니다. | TGT-54119 |
| 추천 | **[!UICONTROL 환경] 드롭다운에 100개의 결과만 표시됨**<br>&#x200B;이 수정 사항은 환경이 100개를 초과하는 고객이 [!UICONTROL 권장 사항] 내의 [!UICONTROL 환경] 드롭다운에서 처음 100개의 항목만 볼 수 있는 제한을 해결합니다. 기본 GraphQL 쿼리(~getEnvironmentsV2~)는 100의 하드 코딩된 페이지 크기로 페이지 매김되어 추가 페이지를 사용할 수 있는 경우에도 UI에 부분 목록만 표시됩니다. 환경이 100개를 초과하는 고객의 경우 이 문제로 인해 옵션이 누락되고 선택 경험이 불완전합니다. 업데이트는 제한이 증가하여 모든 환경이 반환되고 표시되므로 환경 수에 관계없이 전체 가시성이 보장됩니다. | TGT-53903 |
| 보고서 | **[!UICONTROL 보고서] 화살표에 확장 가능한 열이 명확하게 표시되지 않는 문제가 해결되었습니다**<br>&#x200B;보고 테이블에서 업데이트된 UI에서 추가 열을 확장할 수 있음을 명확하게 표시하지 않는 문제가 해결되었습니다. 열 헤더 근처에 있는 [!UICONTROL 보고서] 화살표에 사라진 도구 설명이 추가되어 더 많은 열을 사용할 수 있음을 고객이 이해할 수 있습니다. | TGT-53479 |
| 보기 횟수 | **보기에 적용된 수정 사항을 삭제할 수 없습니다**<br>&#x200B;이 수정 사항은 수정 사항이 추가 보기에 다시 적용되지 않는 한 사용자가 활동 내에서 수정 사항을 삭제할 수 없는 문제를 해결합니다. 활동(예: 활동 ID 302467) 편집 시 수정 사항 삭제 시도는 영향을 미치지 않았으므로 사용자가 원치 않는 변경 사항을 제거할 수 없습니다. 그러나 &quot;더 많은 보기에 적용&quot;을 사용하여 수정 사항을 다시 적용하고 `Page Load` 이벤트에 할당하면 예상대로 삭제가 갑자기 작동합니다. | TGT-54088 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **[!UICONTROL 경험 조각] 이름이 새 VEC UI에서 잘렸습니다**<br> | TGT-54312 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **[!UICONTROL 목표 및 설정]에서 [!UICONTROL 매출] 지표에 대해 [!UICONTROL 고급 설정]을 구성할 때 [!UICONTROL 매출] 지표에 대해 [!UICONTROL 고급 설정]을 사용할 수 없습니다**<br>&#x200B;이 수정 사항으로 사용자가 403 &quot;액세스 거부&quot; 오류가 발생하는 문제가 해결되었습니다. 기본 목표에 연결된 종속성 조건을 추가할 때 문제가 발생했습니다. 활동을 만들고 편집할 수 있는 권한이 이미 있는 사용자에게도 백엔드에 편집기 권한이 잘못 필요했습니다. 그 결과, 올바른 구성에도 불구하고 활동을 저장하지 못했습니다. 업데이트는 적절한 액세스 권한이 있는 사용자가 금지된 리소스 오류를 트리거하지 않고 매출 지표 종속성을 성공적으로 추가할 수 있도록 권한 검사를 수정합니다. | TGT-54092 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **추가 단추가 선택한 이미지에 적용되지 않는 문제를 해결했습니다**<br>&#x200B;활동 만들기 프로세스에서 이미지를 선택하거나 업데이트할 때 고객이 특정 이미지를 추가하지 못하는 문제를 해결했습니다. 고객이 특정 자산(예: &quot;ipp&quot;를 검색할 때 반환된 이미지)을 검색할 때 [!UICONTROL 추가] 단추를 클릭해도 선택한 이미지가 적용되지 않고 수정되지 않았습니다. `Homepage-banner-1-moz.jpg`과(와) 같은 다른 이미지를 선택하면 예상대로 계속 작동합니다. 이 업데이트를 통해 모든 유효한 이미지를 업데이트된 UI에서 일관되게 적용할 수 있습니다. | TGT-53610 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **URL 조건을 삭제하면 목표 지표 구성이 재설정되는 문제가 해결되었습니다.**<br>[!UICONTROL 목표] 지표에서 단일 URL 조건을 제거하면 전체 구성이 업데이트된 UI에서 재설정되는 문제가 해결되었습니다. 고객이 [!UICONTROL 전환] > [!UICONTROL 페이지 확인함]에서 저장된 URL 조건을 삭제하려고 하면 목표 유형이 예기치 않게 [!UICONTROL Mbox 확인함]&#x200B;(으)로 전환되고 이전에 구성된 모든 설정이 제거되었습니다. 이 업데이트에서는 선택한 URL 조건만 삭제되고 나머지 목표 설정은 모두 그대로 유지됩니다. | TGT-53271 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **하위 폴더를 검색하지 않는 문제가 해결되었습니다**<br>&#x200B;오퍼를 검색해도 업데이트된 UI의 하위 폴더에서 결과를 반환하지 않는 문제가 해결되었습니다. 고객이 오퍼가 저장된 폴더로 수동으로 이동하여 검색 동작이 API 기능과 일치하지 않는 경우에만 오퍼를 찾을 수 있습니다. 이제 검색은 폴더를 재귀적으로 검색할 수 있도록 지원하므로 고객은 각 폴더를 개별적으로 열 필요 없이 오퍼를 찾을 수 있습니다. | TGT-51954 |
