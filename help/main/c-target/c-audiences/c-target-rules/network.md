---
keywords: 타깃팅;네트워크;타겟 네트워크;isp;도메인 이름;연결 속도;타겟 isp;타겟 도메인 이름;타겟 연결 속도
description: 네트워크 세부 정보를 기반으로 하여 [!DNL Adobe Target]에서 대상자를 만드는 방법을 알아봅니다.
title: 네트워크 옵션에 따라 방문자를 타깃팅할 수 있습니까?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 0a479d6d-ca17-43b8-9a42-8e68f31d4d54
TQID: https://experienceleague.adobe.com/x6w2aeBu4enUJGJOFRIMidl2RaXRf-ZEwUErbB95yrY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 35%
---
# 네트워크 {#network}

>[!BEGINSHADEBOX]

**이 페이지에서:** ISP, 도메인 이름 및 연결 속도 등 네트워크 세부 사항을 기반으로 [!DNL Adobe Target]에서 대상을 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

대상 빌더의 [!UICONTROL 네트워크] 범주는 ISP, 도메인 이름 및 연결 속도와 같은 네트워크 세부 사항을 기준으로 방문자를 타깃팅합니다.

## 네트워크 세부 사항을 기반으로 대상자 만들기 {#create}

사이트에 액세스하는 데 사용하는 네트워크를 기반으로 방문자를 포함하거나 제외할 대상을 만듭니다.

1. [!DNL Target] 인터페이스에서 **[!UICONTROL 대상]** > **[!UICONTROL 대상 만들기]**&#x200B;를 클릭합니다.

1. 대상자의 이름을 지정하고 선택적 설명을 추가합니다.

1. **[!UICONTROL 네트워크]**&#x200B;를 대상 빌더 창으로 끌어다 놓습니다.

1. **[!UICONTROL 선택]**&#x200B;을 클릭한 후 다음 옵션 중 하나를 선택합니다. 자세한 내용은 [네트워크 옵션](#network-options)을 참조하세요.

   * **ISP:** 방문자에게 인터넷 액세스를 제공하는 조직입니다.
   * **도메인 이름:** 방문자의 IP 주소에 대한 도메인 이름입니다.
   * **연결 속도:** 방문자의 인터넷 연결 유형입니다.

1. (선택 사항) 대상에 대한 추가 규칙을 설정합니다.

1. **[!UICONTROL 완료를 클릭합니다]**.

다음 그림은 연결 속도가 **[!UICONTROL 모바일]**&#x200B;인 AT&amp;T를 사용하는 방문자를 타깃팅하는 대상을 보여줍니다.

![네트워크 타겟](assets/target_network.png)

## 네트워크 옵션 {#network-options}

### ISP {#isp}

ISP는 보통 월별 또는 연간 요금으로 해당 가입자에게 인터넷 액세스 권한을 제공하는 회사입니다. 많은 ISP에서 웹 호스팅이나 이메일과 같은 추가 서비스를 제공합니다. ISP 필드는 상업적인 ISP(예: Comcast, TimeWarner)나, 비즈니스 또는 교육 기관과 같은 엔티티입니다.

>[!NOTE]
>
>ISP를 기반으로 타깃팅할 때에는 일반 이름을 사용하지 말고 ISP 이름을 사용하십시오. 규칙이 대/소문자를 구분하지 않도록 작성되었는지 확인하거나 항상 소문자 형식을 사용하십시오.

ISP 및 도메인 이름 값을 테스트할 수 있습니다. [https://www.whoismyisp.org](https://www.whoismyisp.org)은(는) 타깃팅용으로 적합한 리소스입니다. 다음 표에 제공된 샘플 IP 주소를 사용하거나 다른 IP 주소를 입력하십시오. `mboxOverride.browserIp=` URL 매개 변수를 사용하여 해당 IP 주소를 모방하십시오.

다음은 미국에서 많이 이용하는 ISP들의 예입니다.

| 일반 이름 | ISP 이름 | 도메인 이름 | 샘플 IP 주소 |
|---|---|---|---|
| Cablevision | Cablevision Systems Corp. | &#42;.optonline.net | 68.196.130.239 |
| CenturyLink | Qwest Communications Company, LLC | &#42;.centurylink.net | 64.40.65.0 |
| Charter Communications | Charter Communications | &#42;.charter.com | 71.85.225.124 |
| Comcast | Comcast Cable Communications, Inc. | &#42;.comcast.net | 76.27.24.28 |
| Cox | Cox Communications Inc. | &#42;cox.net | 68.224.174.22 |
| Speakeasy | MegaPath Corporation | &#42;.speakeasy.net | 66.93.240.0 |
| Time Warner | Time Warner Cable Internet LLC | &#42;.res.rr.com | 72.229.28.185 |
| Verizon FiOS | MCI Communications Services, Inc. d/b/a Verizon Business | &#42;.fios.verizon.net | 173.68.112.34 |
| Vivint | Smartrove Inc. | &#42;.vivintwireless.net | 170.72.26.105 |
| AT&amp;T Wireless | AT | &#42;.mycingular.net |  |
| Sprint mobile | Sprint Personal Communications Systems | IP 주소 |  |
| T-Mobile | T-Mobile USA, Inc. | IP 주소 | 208.54.86.0 |
| Verizon Wireless | 셀코 파트너십 DBA Verizon Wireless | &#42;.myvzw.com | 70.195.74.199 |

### 도메인 이름 {#domain-name}

도메인 이름은 방문자의 IP 주소에 대한 도메인 이름입니다. [!DNL Target]에 사용되는 웹 사이트의 도메인 이름이 아닙니다. 이 도메인 이름은 방문자의 IP 주소와 관련이 있으며 호스트 이름이라고도 합니다. ISP 이름과 유사합니다. 호스트 이름이 도메인 이름이 아니라, ISP 이름을 새로이 브랜딩한 회사의 이전 이름을 참조하는 경우도 있습니다.

### 연결 속도 {#connection-speed}

연결 속도는 방문자와 인터넷 간의 연결 속도입니다. 옵션에는 광대역, 케이블, 전화 접속, 모바일, oc3, oc12, 위성, t1, t2, 무선 및 xdsl이 포함됩니다.

이 필드는 연결 유형을 기반으로 하며 실제 속도 자체는 아닙니다. [!DNL Target]은 연결의 정확한 연결 속도를 판별할 수 없습니다. 기타 연결 유형이 표시되지 않을 때 광대역 연결 유형이 사용되므로 특정 유형을 선택할 수 없습니다.

## 교육 비디오 {#training-video}

+++ 대상자 만들기

이 비디오에는 대상 카테고리 사용에 대한 정보가 포함되어 있습니다.

* 대상자 만들기
* 대상 카테고리 정의

>[!VIDEO](https://video.tv.adobe.com/v/3507775?captions=kor)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-network.md}}
