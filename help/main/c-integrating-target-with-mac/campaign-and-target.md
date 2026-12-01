---
keywords: 개요 및 참조
description: Adobe [!DNL Target]을(를) Adobe Campaign과 함께 사용하여 전자 메일 콘텐츠를 최적화하는 방법에 대해 알아봅니다.
title: Adobe Campaign과 Target 통합
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 605b8fe4-e32f-43bc-9131-245008b655e1
TQID: https://experienceleague.adobe.com/RMW9ijj8UqzrDr1-PKwwfw5aWfH4YmtSi1HR7rLDSZ4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '422'
ht-degree: 29%
---
# [!DNL Target]을(를) Adobe Campaign과 통합 {#campaign-target-integration}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Target]과(와) [!DNL Adobe Campaign]이(가) 함께 전자 메일 콘텐츠를 최적화하는 방법을 알아봅니다. 여기에는 제한 사항과 전자 메일에 [!DNL Target] 오퍼를 포함하는 단계가 포함됩니다.

>[!ENDSHADEBOX]

[!DNL Adobe Campaign]이(가) 있는 [!DNL Target]은(는) 전자 메일 콘텐츠를 최적화합니다. [!DNL Target]에서 리디렉션 오퍼가 만들어지고 [!DNL Adobe Campaign]에서 전자 메일 오퍼를 관리합니다. 예를 들어, 남성 수신자와 여성 수신자에 대해 서로 다른 오퍼가 표시될 수 있습니다.

## 통합 작동 방식 {#how-it-works}

이메일이 열리면 통합이 발생합니다. 고객이 이메일을 열면 [!DNL Target]에 대한 호출이 이루어지고 컨텐츠의 동적 버전이 나타납니다. 컨텐츠는 모든 브라우저에서 지원되는 정적 이미지로 구성됩니다. [!DNL Target]은(는) 대상 또는 세션 수준에서 오퍼에 대한 반응을 추적하며 해당 데이터는 [!DNL Target] 보고서에서 사용할 수 있습니다.

[!DNL Target]에서 다음 데이터를 추적할 수 있습니다.

* 사용자 에이전트
* IP 주소
* 지리적 위치
* [!DNL Target]에서 방문자의 ID와 연결된 세그먼트(법적 승인 대상)
* [!DNL Campaign] 데이터 마트의 데이터

두 솔루션은 통합의 서로 다른 부분을 설정하는 데 사용됩니다.

| 솔루션 | 통합의 일부 |
|---|---|
| [!DNL Target] | 원시 상자 및 경험 |
| [!DNL Campaign] | 게재 |

>[!NOTE]
>
>rawbox 및 [!DNL Target]을 사용하는 경우 [Target으로 mbox 호출을 보내도록 승인된 호스트를 지정하는 허용 목록 생성](/help/main/administrating-target/hosts.md#allowlist) 아래의 중요 보안 알림을 참조하십시오.

## 제한 {#limitations}

통합에는 다음과 같은 제한 사항이 있습니다.

* 이미지만 사용할 수 있으므로 콘텐츠를 개인화할 수 없습니다.
* 추적이 [!DNL Adobe Campaign]에 통합되지 않았습니다.
* 통합된 사용자 경험이 없습니다.

## 시작하기 전에 {#section_FF19BF1BCA064260930BF6C141313B0E}

[!DNL Adobe Campaign]을(를) 사용하여 타겟팅된 전자 메일 오퍼를 설정하려면 [!DNL Target]에서 다음을 설정하십시오.

* 두 개 이상의 [!DNL Target] 리디렉션 오퍼

  [리디렉션 오퍼 만들기](/help/main/c-experiences/c-manage-content/offer-redirect.md)를 참조하십시오.

* 각 오퍼 및 원하는 [성공 지표](/help/main/c-activities/r-success-metrics/success-metrics.md)에 대한 경험이 있는 [!DNL Target] 활동.

  [URL로 리디렉션](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md)을 참조하십시오.

통합의 [!DNL Campaign] 부분을 설정하기 전에 [!DNL Target]에서 활동을 시작하십시오.

## [!DNL Adobe Campaign] 전자 메일에 [!DNL Target] 오퍼 포함 {#section_B201BBE27A704E18AF0D553F35695837}

[!DNL Adobe Target]에서 제공하는 동적 이미지로 [!DNL Target] 오퍼가 [!DNL Adobe Campaign]의 전자 메일에 포함되어 있습니다.

1. [!DNL Adobe Campaign]에서 전자 메일을 만듭니다.

1. 이메일 속성에서 **[!UICONTROL 포함]** > **[!UICONTROL Adobe Target에서 제공하는 동적 이미지]**&#x200B;를 클릭합니다.

1. 공유 자산에서 기본 이미지를 선택합니다.

1. 위치(rawbox)를 지정합니다.

1. 수신자의 성별 등과 같은 기타 의사결정 매개 변수를 추가합니다.

1. 각 오퍼의 수신자를 한 명 이상 선택하고(이 경우에는 여성 및 남성) 이메일을 미리 봅니다.

1. [!DNL Campaign]에서 활동 및 테넌트의 이름을 제어하는 데 사용되는 [!DNL Target] Edge 서버를 정의합니다.

1. [!DNL Experience Cloud]의 리소스에 액세스할 수 있도록 [!DNL Adobe Experience Cloud]에 사용되는 외부 계정을 지정하십시오.

자세한 내용은 [!DNL Adobe Campaign] 설명서를 참조하십시오.

## 비디오: [!DNL Target]과(와) [!DNL Campaign] 통합 {#video}

>[!VIDEO](https://video.tv.adobe.com/v/3508011?captions=kor)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-campaign-and-target.md}}
