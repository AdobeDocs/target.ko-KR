---
keywords: faq;자주 묻는 질문;analytics for target;a4T;활동 설정
description: Analytics for [!DNL Target] (A4T)을(를) 사용할 때 활동 설정에 대한 질문에 대한 답변을 찾아보십시오. A4T를 통해 [!DNL Target]개 활동에 대한 Analytics 보고를 사용할 수 있습니다.
title: 활동 설정 - A4T FAQ
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 9%
---
# 활동 설정 - A4T FAQ {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Analytics]이(가) [!DNL Target]의 보고 소스로 사용되는 경우(A4T) 활동 설정, 보고 소스 및 목표 지표에 대해 자주 묻는 질문에 대한 답변을 알아보세요.

>[!ENDSHADEBOX]

이 페이지는 활동 설정 및 [!DNL Adobe Analytics]을(를) [!DNL Adobe Target]의 보고 소스로 사용(A4T)하는 것과 관련하여 자주 묻는 질문에 대한 답변을 제공합니다.

## 활동 유형, 이름 및 목표

+++ Analytics를 보고 소스로 지원하는 활동 유형(A4T)

전체 목록이 필요하면 [Adobe Target용 보고 소스로서의 Adobe Analytics(A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t)에서 &quot;지원되는 활동 유형&quot;을 참조하십시오.

+++

+++ 별도의 작업 공간에서 두 활동에 대해 동일한 활동 이름

A4T 보고를 사용하는 별도의 [작업 영역](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)의 두 활동에 동일한 활동 이름을 사용하지 마십시오.

[!DNL Target]이(가) 보고 소스인 경우 지원되지만, **[!UICONTROL Analytics for Target]**&#x200B;이(가) 보고 소스인 경우 두 활동에 동일한 활동 이름을 사용할 수 없습니다.

+++

+++ 목표 지표에 대한 고급 설정에 액세스할 수 없음

[!DNL Analytics]을(를) 보고 소스로 사용(A4T)하는 활동의 경우 목표 지표는 **[!UICONTROL 증분 카운트 및 사용자를 활동에 유지]** 및 **[!UICONTROL 노출 시마다]** 설정을 사용합니다. 이러한 설정은 *구성할 수 없습니다*.

자세한 내용은 [지표 정의 - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)에서 &quot;목표 지표에 대한 고급 설정에 액세스할 수 없음&quot;을 참조하십시오.

+++

## 소스 및 데이터 보고

+++ 활동을 만들 때 Analytics를 보고 소스로 선택할 수 없습니다.

**[!UICONTROL 관리]**&#x200B;에서 **[!UICONTROL 보고 설정]** 옵션을 변경할 수 있습니다.

1. [!DNL Target]에서 **[!UICONTROL 관리]**&#x200B;를 클릭합니다.

1. **[!UICONTROL 보고에 사용된 Experience Cloud 솔루션]** 드롭다운 목록에서 **[!UICONTROL 활동당 선택]**&#x200B;을 클릭합니다.

   ![활동당 이미지 선택](assets/select-per-activity.png)

그런 다음 **[!UICONTROL 보고 Source]** 드롭다운 목록을 **[!UICONTROL 목표 및 설정]** 화면에서 활성화하여 활동을 만들고 편집할 수 있습니다.

항상 [!DNL Analytics]을(를) 보고 소스로 사용하려면 **[!UICONTROL 관리]**&#x200B;의 드롭다운 목록에서 **[!UICONTROL Adobe Analytics]**&#x200B;을(를) 선택하십시오.

+++

+++ 방금 생성된 활동에 대해 들어오는 데이터 없음

활동이 만들어지면 [!DNL Target]에서 [!DNL Analytics]&#x200B;(으)로 분류 파일을 보냅니다. [!DNL Analytics]이(가) 데이터를 캡처하고 처리 중이지만 분류 파일이 업데이트될 때까지 보고서에 표시되지 않습니다. 이 프로세스를 완료하는 데 24~72시간이 걸릴 수 있습니다. 72시간 후에도 데이터가 나타나지 않으면 [Client Care에 문의](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)하십시오.

활동 시작 날짜를 알 경우 며칠 전에 활동을 만들 수 있으며 활동을 저장하면 분류가 전송됩니다. 이렇게 하면 활동이 실행될 때 데이터가 보고서에 표시됩니다. [!DNL Analytics]에서 데이터를 처리하는 데 45~90분이 소요됩니다.

+++

## 자동 타겟 및 자동 할당

+++ A4T를 사용하는 자동 타겟 활동에서 타기팅된 경험과 제어 경험 사이를 전환하는 방문자

다음은 visitorId가 방문 사이에 방문자에 대해 변경되지 않는다고 가정할 때 true입니다.

활동 중간에 트래픽 할당 비율을 조정하면 방문자가 타깃팅된 경험과 제어 경험 사이를 이동할 수 있습니다.

백분율이 활동 중간에 조정되지 않으면 처음에 컨트롤을 본 방문자가 항상 컨트롤로 전송됩니다. 타겟팅된 경험으로 전송된 방문자는 항상 타겟팅된 경험으로 전송됩니다.

* 트래픽의 타겟팅된 &quot;버킷&quot;에 있었던 방문자는 머신 러닝 모델에서 다른 경험이 새 방문과 관련이 있다고 판단되면 방문자가 방문과는 다른 경험으로 보내질 수 있습니다.
* 트래픽의 제어 &quot;버킷&quot;에 할당된 후 경험 할당은 방문자의 visitorId의 결정론적 의사 무작위 해시를 기반으로 하므로 방문자는 항상 동일한 경험을 보게 됩니다.

+++

+++ 자동 할당 활동의 최적화 목표로 세그먼트가 있는 이항 Analytics 지표

세그먼트가 적용된 [!DNL Analytics] 지표는 **[!UICONTROL 자동 할당]** 활동에서 최적화 목표로 사용할 수 없습니다. 해결 방법으로, 동일한 목표를 달성하는 사용자 지정 이벤트를 정의하고 최적화 목표 지표로 사용합니다.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
