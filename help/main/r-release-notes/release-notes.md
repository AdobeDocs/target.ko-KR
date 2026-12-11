---
keywords: 릴리스 정보;새로운 기능;릴리스;업데이트;업데이트;릴리스;향상;향상;수정;버그 수정;업데이트;현재 업데이트
description: SDK, API, JavaScript 라이브러리를 포함하여 [!DNL Adobe Target]의 현재 릴리스에 포함된 새로운 기능 및 개선, 수정 사항에 대해 알아봅니다.
landing-page-description: '[!DNL Adobe Target]의 현재 릴리스에 포함된 새로운 기능, 개선 사항 및 수정 사항에 대해 알아봅니다.'
short-description: '[!DNL Target]의 현재 릴리스에 포함된 새로운 기능, 개선 사항 및 수정 사항에 대해 알아봅니다.'
title: 현재 릴리스에는 무엇이 포함됩니까?
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 7e6fdc08939caf6dfa19d5d414bfa555ac56749c
workflow-type: tm+mt
source-wordcount: '1165'
ht-degree: 14%
---
# [!DNL Target] 릴리스 정보 (현재)

[!DNL Adobe Target]의 최신 기능, 개선 사항 및 수정 사항을 살펴보십시오. 이러한 릴리스 노트는 해당되는 경우 [!DNL Target]개의 API, SDK, [!DNL Adobe Experience Platform Web SDK], at.js 및 기타 플랫폼 구성 요소에 대한 업데이트도 다룹니다.

TGT-12345과 같은 문제 번호는 내부 [!DNL Adobe]용입니다.

## [!DNL Target Standard/Premium] 26.12.2(2026년 12월 11일)

<table>
<thead>
<tr>
<th><strong>활동 메뉴에 조치 가능한 우선순위 추가됨</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>새 <strong>실행 가능한 우선 순위</strong> 페이지는 각 활동을 개별적으로 검토할 필요가 없도록 결정 또는 작업이 필요한 [!DNL Target] 계정의 상황을 중앙 집중화합니다. [!DNL Target]은(는) 매일 계정의 데이터를 분석하고 감지된 각 상황을 설명하는 카드로 표시하며 다음 단계를 권장합니다.</p>
<ul>
<li><strong>주의 필요</strong> 탭은 결정을 위한 준비, 승자의 트렌드 또는 결정적인 결과를 생성할 가능성이 없는 라이브 테스트를 식별합니다.</li>
<li><strong>테스트 후보</strong> 탭은 활동이 사용하지 않는 트래픽이 많은 위치와 아직 계정이 사용하지 않는 개인화 기능을 식별합니다.</li>
<li><strong>정리</strong> 탭에는 더 이상 수정되거나 사용되지 않는 저장된 대상이 나열되어 있으므로 다시 사용하거나 삭제할 수 있습니다.</li>
<li>카드에서 테스트를 진단하거나, 테스트를 디자인하거나, [!DNL Coworker] (으)로 사용하지 않는 대상을 검토할 수 있습니다.</li>
</ul>
<p>이 페이지에 액세스하려면 <strong>활동</strong> &gt; <strong>실행 가능한 우선 순위</strong>를 선택하십시오.</p>
<p>자세한 내용은 <a href="../c-activities/actionable-priorities.md">실행 가능한 우선 순위 페이지</a>를 참조하세요.</p>
<p>문제 참조: TGT-56868</p>
</td>
</tr>
</tbody>
</table>

<!--
<table>
<thead>
<tr>
<th><strong>Recommendations added to the Experiment Status Banner</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>The Experiment Status Banner on the <strong>AI Insights</strong> tab of eligible manual A/B activities now shows the status of the activity, recommendations, and warnings to help you decide what to do next. It replaces the previous conclusiveness and estimated time banner.</p>
<ul>
<li>The status shows the statistical significance, the leading experience, and the estimated time to significance.</li>
<li>Recommendations suggest, for example, deploying the winning experience or stopping an activity that is unlikely to reach significance.</li>
<li>Warnings flag issues such as missing views or outcomes, slowed traffic, or high negative lift.</li>
</ul>
<p>The advice is informational only. [!DNL Target] does not stop an activity or deploy an experience automatically.</p>
<p>Issue reference: TOP-6063</p>
</td>
</tr>
</tbody>
</table>
-->

<table>
<thead>
<tr>
<th><strong>연결 테스트 및 업로드 오류 메시지가 권장 사항 피드에 추가되었습니다.</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot of the Test Connection button and the feed details panel here -->
<p>[!DNL Target] 이제 [!DNL Recommendations] 피드 업로드에 대한 자세한 피드백을 제공합니다. 업로드가 실패하거나 일부만 가져오는 경우 [!DNL Target] UI는 문제의 원인과 권장 사항에 영향을 주기 전에 피드 문제를 해결하는 데 도움이 되는 권장 다음 단계를 나타냅니다.</p>
<ul>
<li><strong>연결 테스트</strong> 단추를 사용하여 [!DNL Target]이(가) 피드에 연결할 수 있는지 확인한 후 저장합니다.</li>
<li>피드 세부 사항에는 마지막 업로드 시도, 각 실패의 원인이 되는 부분 가져오기의 실패한 항목 및 피드의 업로드 내역이 표시됩니다.</li>
<li>조직에 [!DNL Coworker]에 대한 액세스 권한이 있는 경우 <strong>동료에게 도움을 요청하세요</strong>. 오류를 해결하는 데 도움이 됩니다.</li>
</ul>
<p>자세한 내용은 <a href="../c-recommendations/c-products/feed-statuses.md#upload-errors">피드가 실패한 이유 확인</a>을 참조하세요.</p>
<p>문제 참조: TAPER-8762</p>
</td>
</tr>
</tbody>
</table>

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 보고서] | **자동화된 세그먼트 보고서의 사이드 패널에서 세그먼트가 겹칩니다**<br>&#x200B;자동화된 세그먼트 보고서의 사이드 패널에서 세그먼트 세부 사항이 겹쳐서 읽을 수 없는 문제가 해결되었습니다. | TGT-56780 |

## [!DNL Target Standard/Premium] 26.12.1(2026년 12월 3일)

<table>
<thead>
<tr>
<th><strong>Audiences 및 Offers 라이브러리에 추가된 동료 메뉴</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>조직에 [!DNL Coworker]에 대한 액세스 권한이 있는 경우 <strong>Audiences</strong> 라이브러리의 각 대상과 <strong>Offers</strong> 라이브러리의 각 코드 오퍼에는 이제 <strong>동료에게 묻기</strong> 메뉴가 있습니다. 선택한 대상자 또는 오퍼에 대한 프롬프트로 [!DNL Coworker]을(를) 열 질문을 선택하거나, 대상자 또는 오퍼를 컨텍스트로 사용하여 채팅을 시작할 마지막 항목을 선택하십시오.</p>
<ul>
<li>[!DNL Target]에서 만든 대상의 경우 메뉴를 통해 대상의 규칙을 설명하고 향상된 복사본을 만들고 중복되거나 겹치는 대상을 찾고 대상이 사용되는 위치를 확인할 수 있습니다. 자세한 내용은 <a href="../c-target/c-audiences/audiences.md#coworker">대상 목록에서 Coworker 사용</a>을 참조하세요.</li>
<li>코드 오퍼의 경우, 메뉴를 통해 오퍼 오류의 확인, A/B 테스트 변형 작성, 대상자를 위한 오퍼 개인화, 다른 작업 영역에 오퍼 복사, 오퍼의 사용 위치 확인 등이 가능합니다. 자세한 내용은 <a href="../c-experiences/c-manage-content/assets-working.md#coworker">코드 오퍼 라이브러리에서 동료 사용</a>을 참조하세요.</li>
</ul>
<img src="../r-release-notes/assets/offer-coworker.gif">
<p>문제 참조: TGT-56798</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.11.1(2026년 11월 12일)

<table>
<thead>
<tr>
<th><strong>활동 목록에 추가된 동료 시작 지점</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Coworker entry points in the Activities list here, for example <p><img src="assets/do-not-localize/coworker-entry-points.gif"></p> -->
<p>조직에 [!DNL Coworker]에 대한 액세스 권한이 있는 경우 이제 <strong>활동</strong> 목록에 각 활동에 대한 <strong>내 라이브 테스트 검토</strong> 단추와 <strong>동료에게 묻기</strong> 메뉴가 포함됩니다. [!DNL Coworker]이(가) 실시간 활동을 검토하거나 특정 활동에 대한 질문에 답변하도록 할 수 있습니다.</p>
<p>자세한 내용은 <a href="../c-activities/activities.md#coworker">활동 목록</a>을 참조하세요.</p>
<p>문제 참조: TGT-56536</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.10.2(2026년 10월 15일)

<table>
<thead>
<tr>
<th><strong>Adobe Target에 추가된 Safari 지원</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] 은(는) 이제 [!DNL Safari] 브라우저에서 지원됩니다. 시각적 경험 작성기 및 [!DNL Enhanced Experience Composer]은(는) [!DNL Safari]에서 지원되지 않습니다. 따라서 이제 [!DNL VEC]에 오버레이가 표시되어 사용자에게 편집기를 사용하려면 [!DNL Chrome] (으)로 전환해야 함을 알립니다.</p>
<p>자세한 내용은 <a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">브라우저 요구 사항</a>을 참조하세요.</p>
<p>문제 참조: TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL 활동] | **활동 개요에 잘못된 목표 설정이 표시됨**<br>&#x200B;활동의 **[!UICONTROL 개요]** 페이지에 표시된 목표 설정이 올바르지 않은 문제가 해결되었습니다. 예를 들어 실제 목표 구성이 올바르지만 `https://`이(가) 페이지 URL에 추가되고 **[!UICONTROL URL 포함]** 조건이 표시되지 않습니다. | TGT-56326 |
| [!UICONTROL 추천] | **실시간 활동에서 프로모션이 업데이트된 후 표시되는 백업 권장 사항**<br>&#x200B;실시간 [!DNL Recommendations] 활동에서 프로모션을 편집하면 [!DNL Target]에서 정의에 변경된 사항이 없음에도 불구하고 새 프로모션 및 권장 사항 단위를 만드는 문제가 해결되었습니다. | TGT-56369 |
| [!UICONTROL 보고서] | **보고 사전 설정이 2주 후에 삭제됨**<br>&#x200B;사용자가 활동에 대해 저장한 보고 사전 설정이 약 2주 후에 자동으로 삭제되는 문제가 해결되었습니다. | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1(2026년 10월 13일)

| 영역 | 변경 | 문제 |
|---|---|---|
| [!UICONTROL Analytics for Target] | **A4T 보고에 &quot;문제가 발생했습니다&quot; 오류가 발생하여 실패했습니다.**<br>&#x200B;새로 추가된 보고서 세트를 사용하는 [!DNL A4T] 활동에서 결과가 아닌 [!DNL Target] 보고서에 &quot;문제가 발생했습니다&quot; 오류가 표시되는 문제가 해결되었습니다. **[!UICONTROL 분석에서 보기]**&#x200B;를 클릭하면 [!DNL Analytics for Target] 분류 정보가 누락된 &quot;호환되지 않는 보고서 세트&quot; 메시지도 표시됩니다. | TGT-56389 |
| [!UICONTROL 시각적 경험 작성기]&#x200B;(VEC) | **mbox를 통해 전달된 [!DNL Experience Fragments]의 오퍼 이름 대신 원시 HTML이 표시됨**<br>[!DNL Experience Fragment]이(가) mbox를 통해 전달된 경우 **[!UICONTROL 수정]** 패널에 오퍼 이름 대신 원시 HTML/코드가 표시되는 문제가 해결되었습니다. | TGT-56241 |

## 알아야 하는 시간에 민감한 업데이트 {#time-sensitive}

>[!IMPORTANT]
>
>[!DNL Adobe Target] 및 구현과 관련된 시간에 민감한 업데이트의 경우 [!DNL Adobe]에서 [!UICONTROL Experience League]을(를) 통해 자세한 릴리스 정보 및 설명서를 제공합니다. 구현과 관련된 다음 주요 사항을 검토하십시오.

### [!DNL Target] UI 버전 사용 중단 전환

자세한 내용은 [[!DNL Target] UI 업데이트 FAQ](/help/main/c-intro/updated-ui-faq.md)를 참조하십시오.

## 추가 리소스

| 리소스 | 세부 사항 |
|---|---|
| [릴리스 정보: Adobe Target Platform Experience Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=ko) | Platform Web SDK의 각 버전 변경 내용에 대한 세부 사항입니다. |
| [at.js 버전 세부 사항](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank} | [!DNL Adobe Target] at.js JavaScript 라이브러리의 각 버전 변경 내용에 대한 세부 사항입니다. |
| [설명서 변경 내용](/help/main/r-release-notes/doc-change.md) | 이 릴리스 노트에 포함되지 않은 이 안내서의 업데이트에 대한 자세한 정보입니다. |
| [이전 릴리스에 대한 릴리스 노트](/help/main/r-release-notes/release-notes-for-previous-releases.md) | Target Standard 및 Target Premium 이전 릴리스의 새로운 기능 및 개선 사항에 대한 정보입니다. |
| [Adobe Experience Cloud 릴리스 노트](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=ko-KR){target=_blank} | Adobe Experience Cloud 솔루션에 대한 최신 릴리스 정보입니다. |

## 프리릴리스 정보 {#section_5D588F0415A2435B851A4D0113ACA3A0}

다음 리소스를 통해 다음 [!DNL Target] 릴리스의 결과를 확인할 수 있습니다.

| 리소스 | 세부 사항 |
|---|---|
| [Adobe 우선순위 제품 업데이트](https://www.adobe.com/kr/subscription/priority-product-update.html){target=_blank} | [!DNL Target] 및 기타 [!DNL Adobe Experience Cloud] 솔루션의 향후 제품 개선 사항에 대한 사전 알림을 받으십시오. |
| [Target 릴리스 정보 (프리릴리스)](/help/main/r-release-notes/target-release-notes.md){target=_blank} | 사전 릴리스 정보를 포함하여 이번 달 [!DNL Target] 릴리스에 대한 정보입니다. |
