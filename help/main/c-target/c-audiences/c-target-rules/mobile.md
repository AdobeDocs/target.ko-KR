---
keywords: 타깃팅;모바일;target 모바일;deviceatlas;iPhone;iPhone 모델;장치 atlas;displaywidth;디스플레이 너비;디스플레이 높이;장치 유형;displayheight;휴대폰;태블릿;태블릿;장치 모델
description: '[!DNL Adobe Target]에서 대상을 만들어 모바일 장치를 타깃팅하는 방법에 대해 알아봅니다.'
title: 모바일 옵션에 따라 방문자를 타깃팅할 수 있습니까?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 23%
---
# 모바일 {#mobile}

>[!BEGINSHADEBOX]

**이 페이지에서:** 대상의 모바일 장치를 타깃팅하는 방법, 모바일 타깃팅이 작동하는 방법, 특정 장치를 타깃팅할 때 고려할 사항에 대해 알아봅니다.

>[!ENDSHADEBOX]

대상 빌더의 [!UICONTROL Mobile] 범주는 모바일 장치, 장치 유형, 장치 공급업체, 화면 차원 등과 같은 매개 변수를 기반으로 하여 모바일 장치를 타깃팅합니다.

예를 들어, 컴퓨터를 사용하여 방문하는 사용자와 휴대폰을 사용하여 페이지를 방문하는 사용자에게 다른 콘텐츠를 표시하려면 **[!UICONTROL 모바일]** 대상을 선택한 다음 **[!UICONTROL 휴대폰임]** 옵션을 선택하십시오. 그런 다음 휴대폰 유형 및 화면 크기(픽셀 단위)와 같이 활동에 중요한 특정 세부 정보를 추가할 수 있습니다.

## 모바일 장치를 타깃팅하는 대상자 만들기 {#create}

사용하는 디바이스에 따라 방문자에게 서로 다른 콘텐츠를 표시할 대상을 만듭니다.

1. [!DNL Target] 인터페이스에서 **[!UICONTROL 대상]** > **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.

1. 대상자의 이름을 지정하고 선택적 설명을 추가합니다.

1. **[!UICONTROL Mobile]**&#x200B;을(를) 대상 빌더 창으로 끌어다 놓습니다.

1. **[!UICONTROL 선택]**&#x200B;을 클릭한 후 다음 옵션 중 하나를 선택합니다. 하나 이상의 모바일 장치 속성을 선택할 수 있으며 여러 선택 항목이 OR 연산자로 연결됩니다.

   * 장치 마케팅 이름
   * 장치 모델
   * 장치 공급업체
   * 모바일 장치입니다.
   * 휴대 전화입니다.
   * 태블릿입니다.
   * OS
   * 화면 높이(픽셀)
   * 화면 너비(픽셀)

   >[!NOTE]
   >
   >[지역 설정](/help/main/c-target/c-audiences/c-target-rules/geo.md#geo)에서 이동통신사별 타깃팅을 사용할 수 있습니다.

1. (선택 사항) 대상에 대한 추가 규칙을 설정합니다.

1. **[!UICONTROL 완료를 클릭합니다]**.

다음 그림은 모바일 디바이스인 Google에서 제조한 디바이스를 사용하는 방문자를 타깃팅하는 대상을 보여줍니다.

![타겟 모바일 장치](assets/target_mobile.png)

## 모바일 타깃팅이 작동하는 방식 {#how-it-works}

모바일 타깃팅은 DotMobi의 서비스인 [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester)에서 제공됩니다. DeviceAtlas는 제조업체와 네트워크 운영자를 비롯한, 수 많은 소스에서 컴파일된 데이터 위에 구축된 휴대 장치의 포괄적인 데이터베이스입니다. 그런 다음 이 데이터를 확인, 상호 참조 및 검증하여 크고 정확한 모바일 디바이스 데이터베이스를 구축합니다.

장치 검색은 사용자-에이전트 문자열을 분석하여 수행됩니다. Apple과 같은 일부 장치 제조업체에서는 UA에서 충분한 정보를 제공하지 않음으로써 이 기능을 비활성화합니다. 예를 들어 Apple 디바이스는 UA에서 디바이스 모델별 토큰을 공유하지 않습니다. 따라서 간단한 키워드 기반 방법으로는 iPhone 모델(예: iPhone 12 Pro, iPhone 12 및 iPhone 11 Pro Max)을 감지할 수 없습니다.

### Apple 디바이스를 위해 수집된 매개변수 {#apple-parameters}

iPhone 및 기타 Apple 장치를 정확하게 검색하기 위해 [!DNL Target]에서는 다음 매개 변수를 사용하여 추가 데이터를 수집합니다.

| 매개 변수 | 유형 | 설명 |
|--- |--- |--- |
| devicePixelRatio | 문자열 | 브라우저의 실제 픽셀과 장치 독립적인 픽셀(dips) 간의 비율입니다. 예: &quot;1.5&quot; 또는 &quot;2&quot; |
| screenOrientation | 문자열 | 장치와 브라우저의 JavaScript 엔진은 장치 방향을 지원합니다. 가로이거나 세로일 수 있습니다. |
| webGLRenderer | 문자열 | 그래픽 드라이버의 브라우저 렌더러입니다. |

>[!NOTE]
>
>Mobile SDK을 사용하는 고객은 이 기능을 적용하기 위해 아무 작업도 하지 않아도 됩니다. at.js를 사용하는 고객은 [at.js 버전 1.5.0으로 업그레이드](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}(또는 그 이상 버전)해야 합니다.

사용자 지정 통합(at.js 또는 Mobile SDK를 사용하지 않음)을 사용하는 고객은 이러한 매개 변수를 직접 수집하여 mbox 매개 변수로 전달할 수 있습니다.

## 고려 사항 {#considerations}

모바일 장치를 타깃팅할 때 다음 정보를 고려하십시오.

### iOS 12.2 이상을 실행하는 타깃팅 디바이스

iOS 12.2에 도입된 새로운 변경 사항으로 인해 iPhone 모델을 지정하는 **[!UICONTROL 장치 마케팅 이름]** 및 **[!UICONTROL 장치 모델]**&#x200B;로 정의된 규칙으로 대상을 만드는 것이 영향을 받습니다. [!DNL Target]은(는) 더 이상 iOS 12.2 이상이 설치된 iPhone 사용자를 타깃팅할 수 없습니다. 그러나 이러한 사용자에게 iOS 12.2 이상이 없는 경우 iPhone 모델 타깃팅이 계속 제대로 작동합니다.

iOS 12.2 이상 업데이트는 iPhone, iPhone 3G, iPhone 3GS, iPhone 4, iPhone 4s, iPhone 5, iPhone 5c, iPad, iPad 2, iPad / Retina 디스플레이, iPad Retina(4세대), iPod Touch 4 및 iPod Touch 5와 같은 모델을 iOS 12.2로 업그레이드하는 것을 지원하지 않으므로 이러한 모델을 식별하는 데 영향을 주지 않습니다.

### Safari 14.0.2 이상을 실행하는 타깃팅 장치

모바일 규칙을 사용하여 macOS에서 Safari 버전 14.0.2 이상을 실행하는 장치를 타깃팅할 때, Apple의 사용자 에이전트 및 DeviceAtlas와 관련된 알려진 문제로 인해 [!DNL Target]에서 Mac 및 iPad 장치의 Safari를 잘못 식별합니다. 이 문제는 차후에 해결될 것입니다.

### 사용자 에이전트를 덮어쓰는 사용자 지정 스크립트 {#custom-scripts-overwrite-user-agent}

모바일 장치 타깃팅은 사용자 에이전트 문자열을 사용하므로 [!DNL Target]이(가) 읽기 전에 `navigator.userAgent`을(를) 수정하는 페이지의 모든 사용자 지정 스크립트로 인해 장치 타깃팅이 실패할 수 있습니다.

웹 사이트에 필요한 특정 이벤트 대신 모든 이벤트를 수신하는 사용자 지정 스크립트가 있는 경우 해당 스크립트는 의도하지 않게 [!DNL Web SDK] 이벤트를 가로채고 `navigator.userAgent`을(를) 덮어쓸 수 있습니다. 따라서 [!DNL Target]이(가) 방문자의 실제 장치 대신 잘못된 장치 정보를 받게 되고 예상 경험이 전달되지 않습니다.

모바일 장치 타깃팅이 예상대로 작동하지 않는 경우 페이지의 사용자 지정 스크립트 또는 이벤트 리스너가 `navigator.userAgent`을(를) 수정하는지 확인하고 해당 리스너의 범위를 가능한 좁게 설정하여 [!DNL Target] 또는 웹 SDK 이벤트를 실수로 가로채지 않도록 합니다.

## 교육 비디오 {#training-video}

+++ 대상자 만들기

이 비디오에는 대상 카테고리 사용에 대한 정보가 포함되어 있습니다.

* 대상자 만들기
* 대상 카테고리 정의

>[!VIDEO](https://video.tv.adobe.com/v/3507775?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}
