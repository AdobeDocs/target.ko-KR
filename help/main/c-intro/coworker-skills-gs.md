---
keywords: Adobe Target;동료;AI;스킬;실험;권장 사항
title: Adobe Target을 위한 동료 기술
description: 실험 분석, 라이브 페이지에서 활동 만들기, 대상 구성 및 권장 사항을 포함하여 Adobe Target을 위한 동료 기술에 대해 알아봅니다.
feature: Overview
role: User
level: Beginner, Intermediate
hide: true
source-git-commit: 654832fddd8037b8d0cab5e275a40aceec5d8ef8
workflow-type: tm+mt
source-wordcount: '1020'
ht-degree: 3%
---

# Adobe Target을 위한 동료 기술 {#coworker-skills}

>[!BEGINSHADEBOX]

**이 페이지에서:** 실험 최적화, 라이브 페이지에서 활동 만들기, 대상 작성, 권장 사항 관리 등 Adobe Target에서 사용할 수 있는 동료 기술을 살펴보고 이전 스킬의 새 이름을 찾으십시오.

>[!ENDSHADEBOX]

**동료 페이지:**

* Adobe Target의 **동료 기술**
* [경험 최적화를 위한 동료](/help/main/c-intro/coworker-experience-optimization-skills.md)
* [Adobe Target 동료](/help/main/c-intro/coworker-target-plugin-skills.md)

동료 기술은 Adobe Target 실무자가 자연어를 사용하여 테스트 및 개인화 프로그램을 탐색하고, 활동을 만들고 구성하며, 결과를 분석하고, 배달 문제를 해결하는 데 도움이 됩니다. 기술은 **경험 최적화** 및 **Adobe Target** 두 플러그인으로 그룹화됩니다. 동료 채팅에서 작업을 설명한 다음 작업을 수행하기 전에 반환된 권장 사항, 구성 또는 분석을 검토하십시오.

[!DNL Adobe Target] MCP 도구 및 Coworker는 별도로 문서화되어 있으며 다양한 기능을 제공합니다.

* [Target MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md) 지원되는 활동 유형, 매개 변수, 권한, 읽기 또는 쓰기 범위를 포함하여 직접 MCP 서버에 의해 노출된 개별 도구를 문서화합니다.
* [Coworker](https://experienceleague.adobe.com/ko/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences)에서는 기능을 결합하고 추가 워크플로를 적용할 수 있는 별도의 자연어 오케스트레이션 계층을 제공합니다.

다음 표는 관련 기능을 개략적으로 비교한 것입니다.

| 기능 | Target MCP | Coworker |
|---|---|---|
| 실행 중인 실험, 대상, 오퍼 또는 최근에 변경된 항목 나열 | 예 | 예 |
| Automated Personalization 활동 만들기 | 아니요 | 아니오 |
| Target 대상자 만들기 | 예 | 예 |
| Target VEC 활동, 경험 타깃팅 활동 또는 A/B 테스트 만들기 | 예 | 예 |
| Target Recommendations 활동 만들기 | 예 | 예 |
| Target에서 HTML 또는 JSON 오퍼 만들기 | 예 | 예 |
| Target 활동에서 AEM 컨텐츠 조각 사용 | 아니오 | 예 |
| 작동 중인 항목과 다음에 테스트할 항목 추천 | 일반 조언 없음 | 예 |
| 예측, 포트폴리오 및 크기 조정을 포함한 Adobe Journey Optimizer(Experimentation Accelerator) 실험 분석 | 아니오 | 예 |

## Target에서 동료와 함께 작업 {#coworker-howto}

조직에서 Coworker 사용 권한을 부여한 경우 [!DNL Target] UI의 헤더에서 Coworker 아이콘을 선택하여 엽니다. 작업 중인 페이지 옆의 오른쪽에 Coworker 패널이 열립니다.

Target 헤더의 ![Coworker 아이콘](assets/coworker_entry.png)

[!DNL Target] UI에서 작업하는 페이지에서 Coworker를 시작할 수도 있습니다.

* **활동 목록**: **[!UICONTROL 내 라이브 테스트 검토]**&#x200B;를 선택하여 Coworker가 사용자의 라이브 활동을 검토하도록 하거나 활동 옆에 있는 **[!UICONTROL Coworker에게 묻기]** 메뉴를 사용하여 질문합니다. [자세히 알아보기](/help/main/c-activities/activities.md#coworker)
* **실행 가능한 우선 순위**: 카드의 동료 단추를 선택하여 테스트를 진단하고, 테스트를 확인하고, 롤아웃을 계획하고, 테스트를 디자인하고, 개인화 옵션을 탐색하거나, 사용하지 않는 대상을 검토하십시오. [자세히 알아보기](/help/main/c-activities/actionable-priorities.md)
* **대상 목록**: [!DNL Target]에서 만든 대상 옆에 있는 **[!UICONTROL 동료에게 묻기]** 메뉴를 사용하여 규칙을 설명하거나, 향상된 복사본을 만들거나, 겹치는 대상을 찾거나, 사용 위치를 확인하세요. [자세히 알아보기](/help/main/c-target/c-audiences/audiences.md#coworker)
* **코드 오퍼 라이브러리**: 오퍼 옆에 있는 **[!UICONTROL 동료에게 문의]** 메뉴를 사용하여 오류를 확인하거나 A/B 테스트 변형을 작성하거나, 대상자를 위해 개인화하거나, 다른 작업 영역에 복사하거나, 사용 위치를 확인하세요. [자세히 알아보기](/help/main/c-experiences/c-manage-content/assets-working.md#coworker)
* **권장 사항 피드**: 피드 업로드가 실패하면 **[!UICONTROL 동료에게 도움을 요청]**&#x200B;을 선택하여 오류를 해결하는 데 도움을 받으십시오. [자세히 알아보기](/help/main/c-recommendations/c-products/feed-statuses.md)

## 플러그인별 스킬 {#coworker-plugins}

동료 는 다음 두 플러그인에 대한 전용 기술을 제공합니다.

::::landing-cards-container
:::
![아이콘](https://cdn.experienceleague.adobe.com/icons/chart-line.svg?lang=ko)

경험 최적화

Adobe Target 및 Experimentation Accelerator(Adobe Journey Optimizer 실험)에서 테스트를 계획, 평가 및 개선합니다.

[경험 최적화를 위한 기술 살펴보기](coworker-experience-optimization-skills.md)
:::

:::
![아이콘](https://cdn.experienceleague.adobe.com/icons/bullseye.svg?lang=ko)

Adobe Target

Target 리소스를 검색하고, 활동 보고서를 검색하고, 활동, 대상, 오퍼 및 권장 사항을 관리합니다.

[Adobe Target 기술 살펴보기](coworker-target-plugin-skills.md)
:::

::::

## 이전 스킬 및 대체 제품 {#previous-skills}

여러 스킬의 이름이 바뀌거나, 병합되거나, 분할되었습니다. 이전 스킬을 대체하는 스킬을 찾으려면 다음 표를 사용하십시오.

| 이전 스킬 | 2011년 4월부터 | 새 스킬을 사용하여 |
|---|---|---|
| 대상 엔티티 찾아보기 | [대상 찾아보기](/help/main/c-intro/coworker-target-plugin-skills.md#target-browse) 또는<br>[최적화 탐색기](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer) | Target 찾아보기를 사용하여 활동, 대상, 오퍼 및 보고서를 조회하거나 최적화 탐색기를 사용하여 Target 및 Adobe Journey Optimizer에 대한 개요를 살펴보십시오. |
| 대상 엔티티 관리 | [Target 구성](/help/main/c-intro/coworker-target-plugin-skills.md#target-configure) | 활동, 오퍼 및 대상을 만들고 업데이트하며 QA 미리보기 URL을 생성합니다. |
| Target 시각적 경험 작성기 | [Target 구성](/help/main/c-intro/coworker-target-plugin-skills.md#target-configure) | 라이브 페이지의 변경 사항에 대한 설명을 포함하여 시각적 경험 작성기 활동을 만들고 편집합니다. |
| Target 활동 설정 | [최적화 안내서](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-guide) | 테스트를 빌드하고 시작하는 과정을 단계별로 안내합니다. 안내서는 최적화 블루프린트에서 시작합니다. |
| Target 전략 | [최적화 블루프린트](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-blueprint)<br> 또는 [최적화 Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio) | 최적화 블루프린트로 다음에 테스트할 항목을 결정하거나 최적화 Portfolio으로 지난 테스트의 결과를 검토합니다. |
| Target Intelligence | [최적화 위생](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-hygiene) 또는 <br>[최적화 탐색기](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer) | 최적화 위생 을 사용하여 프로그램이 충돌하거나, 어지럽거나, 정리할 수 있는 기회를 감사하거나, 최적화 탐색기를 사용하여 AI 생성 인사이트 및 기회를 찾아보십시오. |
| Target 활동 평결 | [최적화 평결](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-verdict) | 중요도 계산이 지원되는 테스트에서 배를 가져오거나, 대기하거나, 중지, 수정 또는 완료 호출을 수행합니다. 새로운 스킬은 &quot;결론&quot; 결과를 추가합니다. |
| 대상 테스트 크기 계산 | [최적화 크기 조정](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-sizing) | 테스트에 필요한 방문자 수와 실행해야 하는 시간을 알아봅니다. |
| Target Portfolio 보고서 | [최적화 Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio) | 최적화 프로그램의 상태(라이브 실험, 내역 결과 및 테스트 완성도)를 검토하십시오. |
| Target 권장 사항 찾아보기 | [대상 추천 찾아보기](/help/main/c-intro/coworker-target-plugin-skills.md#browse-target-recommendations) | 권장 사항 기준, 컬렉션, 디자인 및 카탈로그를 찾아보고 검사합니다. |
| 실험 탐색기 | [최적화 탐색기](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer) | Adobe Journey Optimizer 실험을 포함하여 실험, 활동 및 테스트를 조회합니다. |
| 실험 분석 | [최적화 평결](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-verdict) 또는 <br>[최적화 Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio) 또는 <br>[최적화 근본 원인](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-root-cause) | 최적화 평결을 사용하여 테스트에 대한 평결을 받거나, 최적화 Portfolio을 사용하여 프로그램 결과를 검토하거나, 최적화 근본 원인을 사용하여 지표의 변경을 조사합니다. |
| 실험 전략가 | [최적화 블루프린트](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-blueprint) | 빌드할 준비가 된 블루프린트와 함께 다음으로 테스트할 항목을 결정합니다. 새 스킬에서는 Creative 복사 생성을 사용할 수 없습니다. |
| 실험 샘플 크기 조정 | [최적화 크기 조정](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-sizing) | 테스트에 필요한 방문자 수와 실행해야 하는 시간을 알아봅니다. |
| 실험 기술 자료 | [최적화 기술 자료](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-knowledge-base) | 팀이 이미 학습한 내용을 검색하거나 새로운 결과를 추가하여 학습할 수 있습니다. |

Adobe Target 플러그인의 세 가지 스킬이 이름을 변경하지 않았습니다. [대상 대상 작성](/help/main/c-intro/coworker-target-plugin-skills.md#compose-target-audience), [대상 권장 사항 관리](/help/main/c-intro/coworker-target-plugin-skills.md#manage-target-recommendations) 및 [대상 권장 사항 진단](/help/main/c-intro/coworker-target-plugin-skills.md#diagnose-target-recommendations).

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
