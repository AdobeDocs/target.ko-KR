---
keywords: 고객 관계 관리;고객 레코드 서비스;crs;crm;mbox3rdpartyid;고객 속성;타깃팅;csv;crm;adobe experience cloud 사람
description: '[!DNL Adobe Target]에서 콘텐츠 타겟팅을 위해 CRM(고객 관계 관리) 데이터베이스에서 엔터프라이즈 고객 데이터를 사용하는 방법을 알아봅니다.'
title: 고객 속성이란 무엇이며 어떻게 사용해야 합니까?
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 14%
---
# 고객 속성 {#customer-attributes}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]에서 콘텐츠 타겟팅을 위해 CRM(고객 관계 관리) 데이터베이스에서 엔터프라이즈 고객 데이터를 사용하는 방법과 가장 자주 발생하는 문제를 해결하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

고객 특성 서비스를 사용하여 고객 관계 관리(CRM) 데이터베이스의 엔터프라이즈 고객 데이터를 [!DNL Adobe Target]의 콘텐츠 타겟팅에 사용할 수 있습니다.

여러 소스를 통해 수집되고 CRM 데이터베이스 내에 저장된 기업 고객 데이터는 [!DNL Target]에서 고객에게 가장 관련 있는 컨텐츠를 전략적으로 전달하고, 특히 재방문 고객에 중점을 두는 데 사용될 수 있습니다. 대상 및 고객 속성은 데이터 수집 및 분석과 테스트 및 최적화를 통합하여 데이터와 통찰력을 실용적으로 만듭니다.

## 고객 특성 작동 방식 {#overview}

[고객 특성](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=ko) 서비스는 [!DNL Adobe Experience Cloud]의 일부이며 엔터프라이즈가 고객 데이터를 [!DNL Experience Cloud] 플랫폼으로 푸시할 수 있는 도구를 제공합니다.

[!DNL Experience Cloud]로 온보딩되는 데이터는 모든 [!DNL Experience Cloud] 워크플로에 사용할 수 있습니다. [!DNL Target]은(는) 특성을 기준으로 재방문 고객을 타깃팅하기 위해 이 데이터를 사용합니다. [!DNL Adobe Analytics]은(는) 이러한 특성을 사용하며 분석 및 세그멘테이션에 사용할 수 있습니다.

![crs 예제](/help/main/c-target/c-visitor-profile/assets/crs.png)

## 시작하기 전에 {#before-you-begin}

고객 특성 및 [!DNL Target]을(를) 사용하여 작업할 때 다음 정보를 고려하십시오.

### 사전 요구 사항 및 업로드 {#prerequisites-uploads}

* **[!UICONTROL 고객 특성]** 서비스를 사용하기 전에 일부 전제 조건 요구 사항을 충족해야 합니다. 자세한 내용은 [고객 특성](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=ko#section_BD38693AFBF34926BA28E964963B4EA0)을 참조하세요.
* [고객 특성 데이터 파일 및 원본](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=ko-KR)에 설명된 대로 파일 업로드에 대한 제한 사항을 알아 두십시오. 모범 사례:

  * 하나의 대용량 파일을 업로드합니다([지정된 제한](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=ko-KR) 내). 작은 여러 파일보다 큰 단일 파일이 선호됩니다.
  * 업로드를 여러 파일로 분할해야 하는 경우 배치의 다음 파일을 제출하기 전에 배치의 각 파일이 완전히 처리되었는지 확인하십시오.

### 데이터 가용성 {#data-availability}

* [!DNL Adobe]은(는) CRM 데이터베이스의 고객 특성(방문자 프로필) 데이터 100%가 [!DNL Experience Cloud]에 온보딩되어 [!DNL Target]에서 타깃팅에 사용될 수 있다고 보장하지 않습니다. 현재 설계에서는 적은 비율의 데이터(대규모 프로덕션 배치의 최대 0.1%)가 온보딩되지 않을 수 있습니다.
* [!DNL Experience Cloud]에서 [!DNL Target]&#x200B;(으)로 가져온 고객 특성 데이터의 수명은 기본적으로 14일인 방문자 프로필의 수명에 따라 다릅니다. 자세한 내용은 [방문자 프로필 라이프타임](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime)을 참조하세요.

### 방문자 식별 {#visitor-identification}

* `vst.*` 매개 변수가 방문자를 식별하는 유일한 항목일 경우 `authState`이(가) UNAUTHENTICATED (0)이면 기존의 &quot;인증됨&quot; 프로필을 가져오지 않습니다. `authState`이(가) AUTHENTICATED (1)로 변경되는 경우에만 프로필이 재생됩니다.

  예를 들어 `vst.myDataSource.id` 매개 변수가 방문자를 식별하는 데 사용되고(`myDataSource`은(는) 데이터 소스 별칭임) MCID 또는 타사 ID가 없는 경우 매개 변수 `vst.myDataSource.authState=0`을(를) 사용하면 고객 특성 가져오기를 통해 작성되었을 수 있는 프로필을 가져오지 않습니다. 인증된 프로필을 가져오려면 `vst.myDataSource.authState`의 값이 1(AUTHENTICATED)이어야 합니다.

* `mbox3rdPartyID`에 더하기 기호(+)와 슬래시(/)를 보낼 수 없습니다.

## [!DNL Target]에서 CRM 데이터 사용 {#use-crm-data}

고객 데이터 파일을 [!DNL Customer Attributes] 서비스에 업로드하고 특성에 [!DNL Target]을(를) 구독하여 [!DNL Target]의 CRM 데이터를 사용합니다.

아래 그림과 같이 다음 단계를 완료하여 [!DNL Target]에서 CRM 데이터를 사용하십시오.

![crm 워크플로](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

다음 각 작업을 완료하는 데 필요한 자세한 지침은 [고객 특성 소스를 만들고 데이터 파일을 업로드](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=ko)에서 찾을 수 있습니다.

1. [!DNL Experience Cloud]에서 메뉴 아이콘(![메뉴 아이콘](/help/main/c-target/c-visitor-profile/assets/menu-icon.png))을 클릭한 다음 **[!UICONTROL 고객 특성]**&#x200B;을 클릭합니다.

   ![사람](/help/main/c-target/c-visitor-profile/assets/people.png)

1. 데이터 파일 만들기.

   CRM의 고객 데이터를 CSV 형식으로 내보내 .csv 파일을 만듭니다. 또는 업로드하기 위해 zip 또는 gzip 파일을 생성할 수 있습니다. CSV 파일의 첫 번째 행이 헤더이고 모든 행(고객 데이터)에 동일한 수의 항목이 있는지 확인합니다.

   다음 그림은 샘플 엔터프라이즈 고객 데이터 파일을 보여 줍니다.

   ![crs 샘플](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   다음 그림은 샘플 엔터프라이즈 고객 .csv 파일을 보여 줍니다.

   ![csv 샘플](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. 속성 소스를 만들고 데이터 파일 업로드.

   데이터 소스의 이름과 설명 및 별칭 ID를 지정합니다. 별칭 ID는 `VisitorAPI.js`의 고객 특성 코드에서 사용할 고유한 ID입니다.

   >[!IMPORTANT]
   >
   >데이터 소스 이름 및 속성 이름은 점을 포함할 수 없습니다.

   데이터 파일은 파일 업로드 요구 사항을 준수해야 하며 100MB를 초과할 수 없습니다. 파일이 너무 크거나, 데이터를 반복적으로 업로드해야 하는 경우, 대신 FTP를 통해 파일을 업로드할 수 있습니다.

   * **HTTPS:** .csv 데이터 파일을 끌어서 놓거나 **[!UICONTROL 찾아보기]**&#x200B;를 클릭하여 파일 시스템에서 업로드합니다.
   * **FTP:** FTP 링크를 클릭하여 [FTP를 통해 파일을 업로드](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=ko)합니다. 먼저 Adobe에서 제공한 FTP 서버의 암호를 입력합니다. 암호를 지정한 다음 **[!UICONTROL 완료]**&#x200B;를 클릭합니다.

   그런 다음 CSV, ZIP 또는 GZIP 파일을 FTP 서버에 전송합니다. 이 파일이 성공적으로 전송되면 동일한 이름과 `.fin` 확장명을 가진 파일을 만듭니다. 이 빈 파일을 서버로 전송합니다. 전송 종료를 나타내며 [!DNL Experience Cloud]에서 데이터 파일 처리를 시작합니다.

1. 스키마 유효성 검사.

   유효성 검사 프로세스를 통해 표시 이름 및 설명을 업로드된 속성(문자열, 정수, 숫자 등)에 매핑할 수 있습니다. 각 속성을 올바른 데이터 유형, 표시 이름 및 설명에 매핑합니다.

   스키마 유효성 검사가 완료되면 **[!UICONTROL 저장]**&#x200B;을 클릭합니다. 파일 업로드 시간은 크기에 따라 다릅니다.

   ![스키마 유효성 검사](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. 가입 구성 및 속성 소스 활성화.

   **[!UICONTROL 구독 추가]**&#x200B;를 클릭하고 이러한 속성을 가입할 솔루션을 선택합니다. [구독 구성](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=ko)은(는) [!DNL Experience Cloud]과(와) 솔루션 간에 데이터 흐름을 설정합니다. 속성 소스를 활성화하면 데이터가 구독 중인 솔루션으로 유입될 수 있습니다. 업로드된 고객 레코드는 웹 사이트 또는 애플리케이션에서 들어오는 ID 신호와 대조됩니다. 이 단계에 적용되는 제한에 대해서는 [제한](#limits)을 참조하십시오.

### 제한 {#limits}

데이터 파일을 업로드하고 특성을 구독할 때 다음 제한 사항에 유의하십시오.

| 제한 | 값 |
| --- | --- |
| HTTP 메서드를 사용하는 각 업로드의 최대 파일 크기 | 100MB |
| FTP 메서드를 사용하는 각 업로드의 최대 파일 크기 | 4GB |
| 가입이 허용되는 속성 수 | [!DNL Target Standard]의 경우 5개, [!DNL Target Premium]의 경우 200개 |

## [!DNL Target]에서 고객 특성 사용 {#use-in-target}

고객 특성은 다음과 같은 방법으로 [!DNL Target]에서 사용할 수 있습니다.

### 타깃팅 대상자 만들기 {#targeting-audiences}

대상을 만들 때 [!DNL Target]의 **[!UICONTROL 방문자 프로필]** 섹션에서 고객 특성을 선택합니다. 모든 고객 속성에는 목록에 &lt; data_source_name > 접두사가 있습니다. 필요에 따라 이러한 특성을 다른 데이터 특성과 결합하여 대상자를 구성합니다.

![Target 대상자](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### 토큰을 사용하여 프로필 스크립트 만들기 {#profile-scripts}

`crs.get('<Datasource Name>.<Attribute name>')` 형식을 사용하여 프로필 스크립트에서 고객 특성을 참조할 수 있습니다.

이 프로필 스크립트는 현재 방문자에 속하는 속성을 제공하기 위해 오퍼에서 직접 사용할 수 있습니다.

### 웹 사이트에서 mbox3rdPartyID 사용 {#mbox3rdpartyid}

성공적인 구현을 위해 `targetPageParams()` 메서드 내의 글로벌 mbox에 매개 변수로 `mbox3rdPartyId`을(를) 전달합니다. `mbox3rdPartyId` 값은 CSV 데이터 파일에 있는 고객 ID로 설정해야 합니다.

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### Experience Cloud ID 서비스 사용 {#experience-cloud-id}

Experience Cloud ID 서비스를 사용하는 경우 타깃팅에서 고객 특성을 사용하려면 고객 ID 및 인증 상태를 설정해야 합니다. 자세한 내용은 [고객 ID 및 인증 상태](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=ko)를 참조하십시오.

[!DNL Target]에서 고객 특성을 사용하는 방법에 대한 자세한 내용은 [고객 특성 데이터 만들기 및 업로드](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=ko)를 참조하십시오.

## 자주 발생하는 문제 {#issues}

고객 특성 및 [!DNL Target]을(를) 사용하여 작업할 때 다음 문제가 발생할 수 있습니다.

| 문제 | 세부 사항 |
| --- | --- |
| 프로필이 너무 커서 고객 속성이 제거됨 | 사용자 프로필의 특정 필드에는 문자 제한이 없지만 프로필이 64K보다 커지면 프로필이 다시 64K 미만이 될 때까지 가장 오래된 속성을 제거하여 잘립니다. |
| 며칠 후에도 [!DNL Target]의 대상 라이브러리에 특성이 나열되지 않음 | 일반적으로 파이프라인 연결 문제입니다. 고객 속성 팀에 피드를 다시 게시하도록 요청합니다. |
| 전달이 속성을 기준으로 작동하지 않음 | 프로필이 아직 에지에서 업데이트되지 않았습니다. 고객 속성 팀에 피드를 다시 게시하도록 요청합니다. |
| 구현 문제 | 방문자 ID가 올바르게 전달되지 않았거나(ID가 `setCustomerId` 대신 `mboxMCGVID`에서 전달됨), 방문자 ID가 올바르게 전달되었지만 AUTHENTICATION 상태가 인증됨으로 설정되지 않았거나, `mbox3rdPartyId`이(가) 올바르게 전달되지 않았습니다. |
| `mboxUpdate`이(가) 제대로 수행되지 않았습니다. | `mboxUpdate`이(가) `mbox3rdPartyId`(으)로 제대로 수행되지 않았습니다. |
| 고객 특성을 [!DNL Target]&#x200B;(으)로 가져오지 않습니다. | [!DNL Target]에서 고객 특성 데이터를 찾을 수 없는 경우 지난 *x*&#x200B;일 내에 가져오기가 발생했는지 확인하십시오. 여기서 *x*&#x200B;은(는) [!DNL Target] [방문자 프로필 라이프타임](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) 값(기본값 14일)입니다. |

## 교육 비디오 {#training-video}

+++ 고객 속성을 사용하여 오프라인 데이터 업로드

이 비디오는 오프라인 CRM, 헬프 데스크, POS 및 기타 마케팅 데이터를 [!DNL Customer Attributes] 서비스로 가져와서 알려진 ID를 사용하여 방문자와 연결하는 방법을 보여 줍니다.

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
