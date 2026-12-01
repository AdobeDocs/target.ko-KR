---
keywords: spa vec;triggerView;보기;at.js 2.x;react;단일 페이지 앱
description: 마케터가 Adobe [!DNL Target] VEC에서 사용할 수 있도록 at.js 2.x를 설치하고 단일 페이지 애플리케이션의 보기에 triggerView()를 호출하는 방법에 대해 알아봅니다.
title: SPA VEC에 대한 보기 구현
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 4%
---
# SPA VEC에 대한 보기 구현 {#implement-views}

>[!BEGINSHADEBOX]

**이 페이지에서:** 마케터가 [!DNL Adobe Target] **[!UICONTROL 시각적 경험 작성기]**(VEC)에서 사용할 수 있도록 at.js 2.x를 설치하고 단일 페이지 응용 프로그램의 보기에서 `triggerView()`을(를) 호출하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

VEC는 SPA의 코드에 정의된 보기만 검색합니다. 이 일회용 개발자 설정은 마케터가 보기를 사용할 수 있도록 하며, 마케터는 이를 사용하여 VEC에서 A/B 및 XT 테스트를 실행합니다.

## at.js 2.x 설치

at.js 2.x는 SPA를 염두에 두고 개발되었습니다. 이전 at.js 버전은 보기 및 SPA용 VEC를 지원하지 않습니다.

**[!UICONTROL 관리]** > **[!UICONTROL 구현]**&#x200B;의 [!DNL Target] 인터페이스에서 at.js 2.x를 다운로드합니다.

![구현 세부 사항 대화 상자](/help/main/c-experiences/assets/imp-200.png)

at.js 2.x는 [Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html){target=_blank}의 태그를 통해 배포할 수도 있습니다. 그러나 태그에 대한 [!DNL Adobe Target] 확장이 현재 최신 상태가 아니거나 지원되지 않습니다.

## 각 보기에서 triggerView() 호출 {#trigger-view}

A/B 또는 XT 테스트를 실행하는 SPA의 보기가 정의된 후 매개 변수로 전달된 보기 이름을 사용하여 각 보기에 대해 at.js 2.x의 [triggerView()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html){target=_blank} 함수를 호출합니다. 이 호출을 통해 마케터는 VEC에서 해당 보기에 대한 테스트를 디자인하고 실행할 수 있습니다.

보기에 대해 `triggerView()`이(가) 호출되지 않으면 VEC가 해당 보기를 감지하지 않으므로 마케터는 A/B 또는 XT 테스트에서 해당 보기를 사용할 수 없습니다.

**`adobe.target.triggerView(viewName, options)`**

함수에는 두 개의 매개 변수가 사용됩니다.

* `viewName`(String, 필수): 보기를 나타내는 모든 문자열. 이 이름은 마케터가 작업을 만들고 A/B 및 XT 활동을 실행하는 VEC의 **[!UICONTROL 수정 사항]** 패널에 표시됩니다. 이름은 다음 규칙을 충족해야 합니다.

  * 뒤에 공백이 없고 비어 있지 않습니다.
  * 모든 페이지에 대해 고유합니다.
  * `/`(으)로 시작하거나 끝나지 않습니다(아래 경고 참조).
  * 동일한 보기가 `{page: true}` 옵션으로 연속적으로 여러 번 트리거되지 않습니다.

* `options`(개체, 선택 사항): 다음 옵션을 포함합니다.

  * `page`(부울, 선택 사항): 호출이 노출로 계산되는지 여부를 제어합니다. 다음 표에는 값이 나열되어 있습니다.

>[!WARNING]
>
>보기 이름은 일반적으로 URL 경로에서 추출되며 &quot;home&quot; 및 &quot;`/home`&quot;은(는) 다른 보기 이름입니다.

| `page` 값 | 효과 |
|---|---|
| **TRUE**(기본값) | 노출 수가 증가하도록 Edge 서버로 알림이 전송됩니다. |
| **FALSE** | 노출 수가 증가하도록 알림이 전송되지 않습니다. 이 값을 사용하여 오퍼가 있는 페이지의 구성 요소만 다시 렌더링합니다. |

다음 예제에서는 가상의 전자 상거래 SPA에 대해 React에서 `triggerView()`을(를) 호출합니다.

+++ 홈 사이트

전체 홈 사이트에서 A/B 테스트를 실행하기 위해, 보기의 이름을 &quot;home&quot;으로 지정할 수 있으며, 이 이름은 URL에서 추출됩니다.

![React의 홈 사이트](/help/main/c-experiences/assets/react1.png)

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ 제품 사이트

제품 사이트의 두 번째 행을 개인화하려면, 예를 들어 방문자가 **[!UICONTROL 추가 로드]**&#x200B;를 클릭한 후 가격 레이블 색상을 빨간색으로 변경하면 해당 단추를 클릭하면 보기가 트리거됩니다.

![React의 제품 사이트](/help/main/c-experiences/assets/react4.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ 체크아웃

선택한 게재 환경 설정에 따라 콘텐츠를 개인화하기 위해 각 환경 설정에 대해 보기가 만들어집니다. **[!UICONTROL 일반 게재]**&#x200B;을 선택하면 &quot;일반 게재&quot;가 만들어지고 **[!UICONTROL 빠른 게재]**&#x200B;을 선택하면 &quot;빠른 게재&quot;가 만들어집니다.

![React에서 체크아웃](/help/main/c-experiences/assets/react6.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

보기가 구현되면 마케터는 해당 보기에 대한 활동을 만들 수 있습니다. 자세한 내용은 [VEC에서 활동 만들기](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities)를 참조하십시오.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}
