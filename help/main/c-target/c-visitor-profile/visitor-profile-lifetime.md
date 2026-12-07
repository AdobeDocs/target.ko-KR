---
keywords: 개요 및 참조
description: Adobe Target에서 방문자 프로필이 만료되는 시기와 프로필 라이프타임을 확장하는 방법을 알아봅니다.
title: 방문자 프로필 라이프타임
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '150'
ht-degree: 35%
---
# 방문자 프로필 라이프타임 {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**이 페이지에서:** 방문자 프로필이 [!DNL Adobe Target]에 만료되는 시기와 프로필 라이프타임을 확장하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

기본적으로 [!DNL Adobe Target]의 방문자 프로필은 해당 방문자가 14일 동안 활동하지 않으면 만료됩니다. 이 프로필 라이프타임은 추가 비용 없이 최대 90일까지 연장할 수 있습니다. 이를 확장하려면 [Client Care 또는 Adobe 컨설턴트에게 문의](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)하십시오.

프로필 라이프타임을 연장하면 새 [!DNL Platform Web SDK] 파일 또는 at.js 파일을 다운로드할 필요가 없습니다.

기존 프로필에 대해 만료 날짜가 재설정되지 않습니다.

* 15일 동안 이전 방문자가 다시 방문하지 않는다면 이 프로필은 만료됩니다.
* 원래의 2주 프로필이 만료되기 전에 이전 방문자가 재방문하는 경우 프로필은 연장된 라이프타임으로 재설정됩니다.
* 모든 새 방문자 프로필은 연장된 프로필 라이프타임으로 설정됩니다.
