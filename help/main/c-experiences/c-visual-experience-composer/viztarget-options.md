---
keywords: 시각적 경험 작성기 선택 사항;경험 작성기 선택 사항;경험 선택 사항;텍스트 편집;html 편집;텍스트/html 편집;배경색 편집;배경색;요소 삽입;링크 편집;링크;시각적 경험 작성기 링크;css 클래스 편집;오퍼 바꾸기;오퍼 바꾸기;이미지 교체;이미지 바꾸기;항목 제거;항목 제거;항목 숨기기;항목 숨기기;재배열;요소 이동;요소 이동;요소 크기 조정;요소 크기 조정;요소;선택 확장;이 링크로 이동;링크 탐색;링크 탐색;탐색;링크;실행 취소;다시 실행;실행 취소/다시 실행;사용자 지정 이벤트;웹 구성 요소;오퍼 결정;오퍼 의사 결정
description: '[!DNL Adobe Target] [!UICONTROL 시각적 경험 작성기](VEC)에서 사용할 수 있는 옵션을 살펴보십시오.'
title: 시각적 경험 작성기 옵션
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 3%
---
# [!UICONTROL 시각적 경험 작성기] 옵션 {#vec-options}

>[!BEGINSHADEBOX]

**이 페이지에서:** 업데이트된 [!DNL Adobe Target] **[!UICONTROL 시각적 경험 작성기]**(VEC)의 옵션: 레일, **[!UICONTROL 디자인]** 캔버스, 이미지, 텍스트 및 HTML에 대한 편집 옵션 및 DOM 경로에 대해 알아봅니다.

>[!ENDSHADEBOX]

업데이트된 **[!UICONTROL 시각적 경험 작성기]**(VEC)는 [!DNL Adobe Target Standard/Premium] 25.2.1 릴리스에 도입되었습니다. 이 페이지에서는 인터페이스 및 제공되는 옵션에 대해 설명합니다.

>[!TIP]
>
>업데이트된 VEC가 기존 VEC와 어떻게 다른지 알아보려면 [시각적 경험 작성기 변경 사항](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)을 참조하십시오.

>[!IMPORTANT]
>
>업데이트된 **[!UICONTROL 시각적 경험 작성기]**&#x200B;에는 [!DNL Chrome Web Store]에서 사용할 수 있는 [!DNL Adobe Experience Cloud] [[!UICONTROL 시각적 편집 도우미] 확장](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)이 필요합니다.

활동을 만들거나 편집할 때 VEC가 열립니다.

![VEC(시각적 경험 작성기)](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## VEC UI 개요

다음 섹션에서는 **[!UICONTROL A/B 테스트]** 활동에 대해 업데이트된 VEC의 옵션에 대해 설명합니다. 사용 가능한 옵션은 활동 유형에 따라 다릅니다.

### [!UICONTROL 경험] 레일

VEC의 왼쪽에 있는 **[!UICONTROL 경험]** 레일은 활동의 경험을 관리하며, 보고, 만들고, 이름을 바꾸고, 제거합니다.

![경험 레일](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

**[!UICONTROL 경험]** 레일에서 다음 옵션을 사용할 수 있습니다.

* **경험 보기**: 경험을 클릭하여 **[!UICONTROL 디자인]** 캔버스에 표시합니다.
* **경험 추가**: **[!UICONTROL 추가]** 아이콘(![추가 아이콘](/help/main/assets/icons/Add.svg) )을 클릭하여 경험을 만든 다음 필요에 따라 구성합니다.
* **경험 이름 바꾸기**: **[!UICONTROL 이름 바꾸기]** 아이콘( ![이름 바꾸기 아이콘](/help/main/assets/icons/Rename.svg))을 클릭하여 **[!UICONTROL 경험 이름 바꾸기]** 대화 상자를 표시합니다. 새 이름을 지정한 다음 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.
* **경험을 복제, 삭제 또는 리디렉션**: **[!UICONTROL 추가 작업]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmall.svg))을 클릭한 다음 **[!UICONTROL 복제]**, **[!UICONTROL 삭제]** 또는 **[!UICONTROL URL로 리디렉션]**&#x200B;을 선택합니다.

### 활동 설정/구성 {#settings}

**[!UICONTROL 디자인]** 캔버스 맨 위에 있는 **[!UICONTROL 구성]** 아이콘( ![구성 아이콘](/help/main/assets/icons/Setting.svg))을 클릭하여 활동 속성 메뉴를 표시합니다.

![활동 구성 옵션](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

다음 옵션을 사용할 수 있습니다.

* **[!UICONTROL 속성]**: 활동에 속성을 할당하거나 활동에서 속성을 제거합니다. **[!UICONTROL 속성]**&#x200B;은(는) [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium) 기능입니다. 자세한 내용은 [엔터프라이즈 사용자 권한](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)을 참조하십시오.
* **[!UICONTROL 페이지 전달]**: 사이트의 유사한 페이지에서 동일한 경험을 전달합니다. 이 옵션은 템플릿이나 유사한 요소를 공유하는 페이지에 적합하며, 구조가 유사한 페이지 요소에서 또는 전체 도메인에서 변형을 테스트합니다. 자세한 내용은 [유사한 페이지에 동일한 경험 포함](/help/main/c-experiences/c-visual-experience-composer/temtest.md)을 참조하십시오.
* **[!UICONTROL 사이트 환경 설정]**: 사이트 환경 설정을 구성하여 [!DNL Target]에서 CSS 선택기를 생성하는 방법을 지정합니다. 자세한 내용은 [시각적 경험 작성기 구성]](/help/main/administrating-target/visual-experience-composer-set-up.md)에서 _CSS 선택기_&#x200B;를 참조하십시오.[!UICONTROL 
* **추가 페이지 추가**: 활동에 페이지를 추가하여 다중 페이지 활동(여러 페이지에 걸쳐 제공되는 스토리)을 만들고 각 페이지별 디자인을 만듭니다. 자세한 내용은 [다중 페이지 활동](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md)을 참조하세요.
* **단일 대상**: 활동에 단일 대상을 사용합니다.
* **여러 대상**: 활동에 여러 대상을 할당합니다. 대상자 추가 아이콘(![추가 아이콘](/help/main/assets/icons/Add.svg) )을 클릭한 다음, 목록에서 대상자를 하나 이상 선택합니다. 대상자는 **[!UICONTROL 대상자 추가]** 대화 상자에서 [결합](/help/main/c-target/combining-multiple-audiences.md) 또는 [생성](/help/main/c-target/c-audiences/create-audience.md)될 수도 있습니다.

### [!UICONTROL 디자인]/[!UICONTROL 찾아보기] 모드

**[!UICONTROL 디자인]** 캔버스 상단에서 **[!UICONTROL 디자인]**/**[!UICONTROL 찾아보기]**&#x200B;를 전환하여 디자인 모드와 찾아보기 모드를 전환하십시오.

![디자인 및 찾아보기 전환](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

**[!UICONTROL 찾아보기]** 모드에서는 사이트를 탐색하여 업데이트할 보기 또는 페이지를 선택합니다. **[!UICONTROL 디자인]** 모드에서 변경 내용을 추가하거나 편집합니다.

### [!UICONTROL 실행 취소]/[!UICONTROL 다시 실행]

변경 내용을 취소하려면 **[!UICONTROL 실행 취소]** 아이콘( ![실행 취소 아이콘](/help/main/assets/icons/Undo.svg))을 클릭하십시오.

![VEC의 실행 취소 아이콘](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)

작업을 다시 실행하려면 **[!UICONTROL 실행 취소]**/**[!UICONTROL 다시 실행]** 단추 그룹을 확장하고 **[!UICONTROL 다시 실행]**&#x200B;을 선택하세요.

### [!UICONTROL 구성 요소] 레일 {#components}

**[!UICONTROL 구성 요소]** 레일은 웹 페이지에 구성 요소를 삽입합니다. 삽입된 구성 요소는 필요에 따라 편집할 수 있습니다.

![구성 요소 레일](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>**[!UICONTROL 구성 요소]** 레일 대신 **[!UICONTROL 수정 사항]** 레일이 이 영역에 표시되면 **[!UICONTROL 구성 요소 표시]** 아이콘(![구성 요소 표시 아이콘](/help/main/assets/icons/Add.svg))을 클릭합니다. **[!UICONTROL 구성 요소 표시]** 아이콘 및 **[!UICONTROL 수정 사항 표시]** 아이콘(![수정 사항 표시 레일](/help/main/assets/icons/History.svg) )은 적절한 옵션을 표시하도록 전환합니다.
>
>**[!UICONTROL 구성 요소]** 레일을 축소하고 **[!UICONTROL 디자인]** 캔버스를 확대하려면 레일이 열려 있는 동안 **[!UICONTROL 구성 요소 표시]** 아이콘(![구성 요소 표시 아이콘](/help/main/assets/icons/Add.svg))을 클릭하십시오.

경험에 새 구성 요소를 추가하려면 다음 작업을 수행하십시오.

1. 추가할 구성 요소를 클릭하여 강조 표시합니다.

   사용 가능한 구성 요소는 논리 컨테이너로 그룹화됩니다.

   * **[!UICONTROL 기본]**
     * **[!UICONTROL 분할기]**
     * **[!UICONTROL HTML]**
     * **[!UICONTROL 이미지]**
   * **[!UICONTROL 텍스트]**
     * **[!UICONTROL 머리글]**
     * **[!UICONTROL 단락]**
     * **[!UICONTROL 링크]**
   * **[!UICONTROL 동적]**
     * [[!UICONTROL 권장 사항]](/help/main/c-recommendations/recommendations-as-an-offer.md)
     * [[!UICONTROL 경험 조각]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
     * [[!UICONTROL HTML 오퍼]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. 구성 요소를 **[!UICONTROL 디자인]** 캔버스의 기존 페이지 요소 위로 끌어서 놓습니다.
1. 선택한 요소를 바꾸거나 이전 또는 이후에 구성 요소를 삽입하도록 선택합니다.

### [!UICONTROL 수정] 레일

**[!UICONTROL 수정 사항]** 레일을 열려면 **[!UICONTROL 구성 요소]** 레일에서 **[!UICONTROL 수정 사항 표시]** 아이콘(![수정 사항 표시 레일](/help/main/assets/icons/History.svg))을 클릭합니다.

![수정 레일](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>**[!UICONTROL 구성 요소 표시]** 아이콘( ![구성 요소 표시 아이콘](/help/main/assets/icons/Add.svg))과 **[!UICONTROL 수정 사항 표시]** 아이콘( ![수정 사항 표시 레일](/help/main/assets/icons/History.svg))은 적절한 옵션을 표시하도록 전환합니다.
>
>**[!UICONTROL 수정 사항]** 레일을 축소하고 **[!UICONTROL 디자인]** 캔버스를 확대하려면 레일이 열려 있는 동안 **[!UICONTROL 수정 사항 표시]** 아이콘을 클릭하십시오.

**[!UICONTROL 수정 사항]** 레일에는 **[!UICONTROL 시각적 경험 작성기]**(VEC)의 페이지에 대한 모든 변경 사항이 표시되며 CSS 선택기, Mbox 및 사용자 지정 코드와 같은 추가 변경 사항을 허용합니다.

수정 사항을 추가하거나, 모든 수정 사항을 삭제하거나, 모든 잘못된 수정 사항을 삭제하려면 레일 헤더의 **[!UICONTROL 추가 옵션]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmall.svg))을 클릭하십시오. 일괄 작업을 수행하려면 **[!UICONTROL 선택]**&#x200B;을 클릭하세요. **[!UICONTROL 모든 페이지에 적용]** 또는 **[!UICONTROL 삭제]**.

수정 사항 옆의 **[!UICONTROL 추가 옵션]** 아이콘(![추가 작업 아이콘](/help/main/assets/icons/MoreSmall.svg))을 클릭하여 정보를 보거나 삭제하거나 추가 보기에 적용합니다.

### [!UICONTROL 디자인] 캔버스

**[!UICONTROL 디자인]** 캔버스를 통해 화면 맞춤, **[!UICONTROL 데스크톱]**, **[!UICONTROL 태블릿]**, **[!UICONTROL 모바일 가로]** 및 **[!UICONTROL 모바일 세로]**&#x200B;를 포함한 뷰포트를 선택할 수 있습니다. 기본적으로 캔버스는 [관리](/help/main/administrating-target/visual-experience-composer-set-up.md) 섹션에 정의된 뷰포트와 함께 페이지에 맞게 화면에 표시됩니다.

![뷰포트 옵션](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

확대/축소 아이콘을 클릭하여 확대하거나(![확대 아이콘](/help/main/assets/icons/ZoomIn.svg)) 축소하거나(![축소 아이콘](/help/main/assets/icons/ZoomOut.svg)) 축소합니다.

**[!UICONTROL 디자인]** 캔버스에서 페이지 요소를 클릭하면 해당 요소 유형에 사용할 수 있는 옵션이 있는 메뉴가 열리고 페이지 구조를 탐색하기 위한 DOM 경로가 페이지 하단에 표시됩니다.

VEC는 작업 속도를 높이기 위해 작업을 메뉴 옵션으로 그룹화합니다.

![VEC 선택 사항 메뉴](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>사용 가능한 옵션은 활동 유형과 작성 또는 편집되는 요소에 따라 다릅니다. **[!UICONTROL A/B 테스트]** 활동에서 이미지 및 오퍼 편집에 대한 자세한 내용은 [디자인] 캔버스를 사용하여 요소 편집](#design)을 참조하십시오.[!UICONTROL 

### [!UICONTROL 속성] 레일

**[!UICONTROL 속성]** 레일은 선택한 요소가 HTML 요소인지 [!DNL Target]과(와) 관련된 개체(예: 추천 또는 오퍼)인지 여부에 관계없이 해당 요소의 속성을 편집합니다.

![속성 레일](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

레일 상단의 아이콘은 HTML 코드를 편집하거나 요소를 삭제, 복제 또는 숨깁니다. 결과 변경 내용이 **[!UICONTROL 수정]** 레일에 표시됩니다.

**[!UICONTROL 디자인]** 캔버스를 확대하려면 레일의 오른쪽에 있는 **[!UICONTROL 속성 표시/숨기기]** 아이콘(![속성 아이콘](/help/main/assets/icons/Propertie.svg) )을 사용하여 **[!UICONTROL 속성]** 레일을 축소합니다. 아이콘을 다시 클릭하여 레일을 표시합니다.

## [!UICONTROL 디자인] 캔버스를 사용하여 요소 편집 {#design}

**[!UICONTROL 디자인]** 캔버스는 **[!UICONTROL 구성 요소]**, **[!UICONTROL 수정 사항]** 및 **[!UICONTROL 속성]** 레일과 함께 활동의 경험을 만드는 도구를 제공합니다. 다음 섹션에서는 이미지 및 텍스트를 편집하는 방법을 설명합니다.

이미지와 텍스트가 **[!UICONTROL A/B 테스트]** 활동에서 VEC의 다음 부분을 공유합니다.

* **[!UICONTROL 구성 요소] 프레임**: 왼쪽 프레임에서 구성 요소를 선택하여 [[!UICONTROL 구성 요소] 레일](#components) 섹션에 나열된 요소를 삽입합니다.
* **프레임 위쪽에 있는 아이콘**: HTML을 편집하거나(![HTML 아이콘 삽입](/help/main/assets/icons/Code.svg)), 요소를 복제하거나(![중복 아이콘](/help/main/assets/icons/Duplicate.svg)), 요소를 삭제하거나(![삭제 아이콘](/help/main/assets/icons/Delete.svg)), 숨기거나(![숨기기 아이콘](/help/main/assets/icons/VisibilityOff.svg)). HTML 편집에 대한 자세한 내용은 [HTML 편집](#html)을 참조하십시오.
* **[!UICONTROL 속성] 창**: 오른쪽의 창에서 요소의 추가 속성을 구성합니다.

### 이미지 옵션

**[!UICONTROL A/B 테스트]** 활동에서 이미지를 선택하면 VEC는 다음 그림과 유사합니다.

이미지가 선택된 ![VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

이미지 맨 위에 있는 메뉴는 다음을 수행합니다.

* 링크를 삽입합니다( ![링크 삽입 아이콘](/help/main/assets/icons/Link.svg)).
* 이미지를 변경합니다(![이미지 선택 아이콘](/help/main/assets/icons/Images.svg)).
* 개인화 추가( ![Personalization 추가 아이콘](/help/main/assets/icons/PersonalizationField.svg) ).
* 이미지를 삭제합니다(![삭제 아이콘](/help/main/assets/icons/Delete.svg)).

오른쪽 프레임에 있는 옵션은 다음과 같이 합니다.

* CSS 클래스를 편집합니다.
* 이미지 속성(소스, 제목, 대체 텍스트)을 구성합니다.
* 링크 URL을 편집합니다.
* 이미지 크기(높이 및 너비)를 구성합니다. 최소 및 최대 크기, 너비, 높이, 오버플로 및 개체 맞춤을 구성하려면 **[!UICONTROL 고급 옵션 표시]**&#x200B;를 클릭하십시오.
* 페이지에서 이미지의 위치(절대, 고정, 상대, 정적 또는 고정)를 구성합니다.
* 여백 및 패딩을 포함하여 요소의 간격을 구성합니다.
* 요소의 효과(불투명도)를 구성합니다. **[!UICONTROL 고급 옵션 표시]**&#x200B;를 클릭하여 이미지의 세피아, 회색 음영, 대비, 밝기 및 흐림 값을 구성합니다. 이미지를 반전하거나 회전할 수도 있습니다.
* 이미지의 인라인 스타일을 구성합니다.

### 텍스트 옵션

**[!UICONTROL A/B 테스트]** 활동에서 텍스트를 선택하면 VEC가 다음 그림과 유사합니다.

텍스트가 선택된 ![VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

**[!UICONTROL 수정 사항 표시]** 아이콘( ![수정 사항 표시 아이콘](/help/main/assets/icons/History.svg) )을 클릭하여 환경에 대한 수정 사항을 표시합니다.

텍스트 요소의 맨 위에 있는 메뉴는 다음을 수행합니다.

* 텍스트(제목 수준, 단락, 블록 인용 또는 고정 폭)의 속성을 구성합니다.
* 텍스트 색상을 선택합니다(![텍스트 색상 아이콘](/help/main/assets/icons/TextColor.svg) ).
* 텍스트 특성(굵게, 기울임꼴, 밑줄 또는 취소선)을 구성합니다(![텍스트 특성 선택 아이콘](/help/main/assets/icons/Text.svg) ).
* 텍스트 정렬(왼쪽, 가운데, 오른쪽 또는 양쪽 맞춤)을 구성합니다(![텍스트 정렬 아이콘](/help/main/assets/icons/TextAlignCenter.svg)).
* 링크를 삽입합니다( ![링크 삽입 아이콘](/help/main/assets/icons/Link.svg)).
* 콘텐츠를 HTML 오퍼, [경험 조각](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) 또는 [권장 사항](/help/main/c-recommendations/recommendations-as-an-offer.md)(으)로 바꾸십시오.
* HTML(![HTML 삽입 아이콘](/help/main/assets/icons/Code.svg) )를 편집합니다.
* 개인화 추가( ![Personalization 추가 아이콘](/help/main/assets/icons/PersonalizationField.svg) ).
* 텍스트를 삭제합니다(![삭제 아이콘](/help/main/assets/icons/Delete.svg)).

오른쪽 프레임에 있는 옵션은 다음과 같이 합니다.

* CSS 클래스를 편집합니다.
* 텍스트의 배경색과 이미지를 구성합니다.
* 텍스트의 타이포그래피를 구성합니다(제목 스타일, 글꼴 크기, 글꼴 두께, 줄 높이, 정렬, 텍스트 색상 및 텍스트 스타일: 굵게, 기울임꼴, 밑줄 또는 취소선).
* 글머리 기호, 번호 매기기 또는 A, B, C를 포함한 목록을 구성합니다.
* 테두리 색상을 선택합니다.
* 텍스트 상자의 크기(높이 및 너비)를 구성합니다. 최소 및 최대 크기, 너비, 높이, 오버플로 및 개체 맞춤을 구성하려면 **[!UICONTROL 고급 옵션 표시]**&#x200B;를 클릭하십시오.
* 페이지에서 텍스트 상자의 위치(절대, 고정, 상대, 정적 또는 고정)를 구성하고 위쪽, 오른쪽, 아래쪽 및 왼쪽에서 픽셀 수를 설정합니다.
* 여백 및 패딩을 포함하여 요소의 간격을 구성합니다.
* 요소의 효과(불투명도)를 구성합니다. 세피아, 회색 음영, 대비, 밝기 및 흐림 값을 구성하려면 **[!UICONTROL 고급 옵션 표시]**&#x200B;를 클릭합니다. 텍스트를 반전하거나 회전할 수도 있습니다.
* 인라인 스타일을 구성합니다.

## HTML 편집 {#html}

HTML 편집기는 편집하고 삽입할 수 있는 HTML 코드와 사용자 지정 JavaScript을 모두 처리합니다.

**[!UICONTROL A/B]** 및 **[!UICONTROL 경험 타깃팅]** 활동은 글꼴, 글꼴 스타일, 텍스트 정렬 및 기타 표준 옵션과 같은 텍스트 및 HTML에 대한 서식 있는 텍스트 서식을 제공합니다. HTML이 수정되면 코드 보기와 리치 편집 보기를 모두 사용할 수 있습니다.

다음 HTML5 태그를 중첩할 수 있습니다.

| 태그 | 허용된 중첩 태그 |
| --- | --- |
| `<a>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>`, `<figcaption>` |
| `<ins>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>` |
| `<del>` | `<ul>`, `<ol>`, `<menu>`, `<h1-h6>`, `<p>` |
| `<label>` | `<p>` |

## DOM 경로를 사용하여 요소 탐색 {#dom-path}

페이지에서 요소를 클릭하면 VEC 옵션 메뉴가 열리고 페이지 하단에 해당 DOM 경로가 표시됩니다.

![DOM 경로](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

DOM 경로가 표시되지 않으면 **[!UICONTROL DOM 표시]** 아이콘(![DOM 표시 아이콘](/help/main/assets/icons/LayersBringToFront.svg))을 클릭합니다.

DOM 경로는 선택한 요소의 유형, ID 및 클래스를 표시합니다. 경로를 위 또는 아래로 이동하면 필요한 상위 요소, 형제 요소 또는 하위 요소가 선택됩니다.

DOM 경로 기능은 [클릭 추적](/help/main/c-activities/r-success-metrics/click-tracking.md)을 설정할 때도 사용할 수 있습니다.

## 업데이트된 UI에 대한 추가 정보

* [[!DNL Target Standard/Premium] 25.2.1(2025년 2월 17일) 릴리스 정보](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): **[!UICONTROL 활동]**, **[!UICONTROL 권장 사항]** 및 **[!UICONTROL 시각적 경험 작성기]**(VEC)에 대한 [!DNL Target]의 주요 UI 변경 사항에 대한 요약입니다.
* [[!DNL Target Standard/Premium] 25.1.1(2025년 1월 9일) 릴리스 정보](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): **[!UICONTROL 오퍼 라이브러리]**&#x200B;에 대한 [!DNL Target]의 주요 UI 변경 사항에 대한 요약입니다.
* [UI 이해 [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md): 자세한 정보와 단계별 지침에 대한 링크를 포함하여 [!DNL Target]에 익숙해지려면 간단한 개요를 참조하세요.
* [[!UICONTROL 시각적 경험 작성기] 변경 사항](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): VEC의 이전 버전과 업데이트된 버전 간의 차이점.
* [[!DNL Target] UI 업데이트 FAQ](/help/main/c-intro/updated-ui-faq.md): 탐색 변경, 기능 위치 및 임시 UI 버전 전환 중단 등 새 [!DNL Target] UI 및 **[!UICONTROL 시각적 경험 작성기]**(VEC)에 대한 일반적인 질문에 대한 답변입니다.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}
