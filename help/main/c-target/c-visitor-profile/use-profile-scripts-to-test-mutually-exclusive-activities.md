---
keywords: 프로필 스크립트;프로필 스크립트 속성;함께 수행할 수 없는 활동
description: 프로필 특성을 사용하여 여러 활동을 비교하지만 동일한 방문자가 각 활동에 참여하지 않도록 하는 테스트를 Adobe [!DNL Target]에서 설정하는 방법에 대해 알아봅니다.
title: 함께 수행할 수 없는 활동을 테스트하는 데 프로필 스크립트를 사용할 수 있습니까?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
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
source-wordcount: '750'
ht-degree: 22%
---
# 함께 수행할 수 없는 활동을 테스트하는 프로필 스크립트 사용 {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target]의 프로필 특성을 사용하여 각 활동에 동일한 방문자가 참여하지 않고 두 개 이상의 활동을 비교하는 테스트를 설정하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

상호 배타적인 활동 테스트에서는 한 활동의 방문자가 다른 활동에 대한 테스트 결과에 영향을 주지 않습니다. 방문자가 여러 활동에 참여하는 경우, 한 활동을 가진 방문자의 경험으로 인해 양수 또는 음수가 상승하는지 여부 또는 여러 활동 간의 상호 작용이 하나 이상의 활동 결과에 영향을 주는지 여부를 확인하기 어려울 수 있습니다.

예를 들어 전자 상거래 시스템의 두 가지 영역, 즉 &quot;장바구니에 추가&quot; 단추를 파란색이 아닌 빨간색으로 만들고 단계 수를 5단계에서 2단계로 줄이는 새로운 체크아웃 프로세스를 테스트할 수 있습니다. 두 활동 모두에 동일한 성공 이벤트(완료된 구매)가 있는 경우 빨간색 단추가 전환을 개선하는지 여부 또는 개선된 체크아웃 프로세스로 인해 동일한 전환이 증가했는지 여부를 확인하기 어려울 수 있습니다. 테스트를 상호 배타적인 활동으로 분리하여 각각의 변화를 독립적으로 테스트할 수 있다.

## 시작하기 전에 {#before-you-begin}

이러한 프로필 스크립트를 사용할 때는 다음 정보를 염두에 두십시오.

* 프로필 스크립트는 활동이 실행되기 전에 실행해야 하며, 스크립트는 활동 기간 동안 변경되지 않고 유지되어야 합니다.
* 이 기술은 활동의 트래픽 양을 줄여 활동을 더 오래 실행해야 할 수도 있습니다. 활동 기간을 추정할 때 이 사실을 고려하십시오.

## 두 개의 활동 설정 {#two-activities}

두 활동에 참여하는 방문자가 없도록, 각각이 다른 방문자 그룹을 보는 두 활동을 설정합니다.

1. 방문자를 각각 다른 활동을 보는 그룹으로 정렬하려면 프로필 속성을 만듭니다. 프로필 속성은 방문자를 둘 이상 그룹의 하나로 정렬할 수 있습니다. &quot;twogroups&quot;라는 프로필 속성을 설정하려면 다음 스크립트를 만드십시오.

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   다음 스크립트 행은 방문자의 그룹을 결정합니다.

   | 선 | 기능 |
   | --- | --- |
   | `if (!user.get('twogroups'))` | 현재 방문자에 대해 *twogroups* 프로필 특성이 설정되었는지 여부를 확인합니다. 속성이 이미 설정된 경우 추가 작업이 필요하지 않습니다. |
   | `var ran_number=Math.floor(Math.random() *100)` | ran_number라는 새 변수를 선언하고 해당 값을 0과 1 사이의 임의 소수로 설정한 다음 100을 곱하고 내림하여 100(0-100) 범위를 만듭니다. 이 범위는 활동을 보는 방문자의 비율을 지정하는 데 유용합니다. |
   | `if (ran_number <= 49)` | 방문자가 속한 그룹을 결정하는 루틴을 시작합니다. 반환된 숫자가 0-49이면 방문자가 GroupA에 할당됩니다. 숫자가 50-100이면 방문자가 GroupB에 할당됩니다. 그룹은 방문자에게 표시되는 활동을 결정합니다. |

1. 프로필 특성을 만든 후 사용자 프로필 매개 변수 `user.twogroups`이(가) GroupA에 대해 지정된 값과 일치하게 하여 원하는 모집단을 타깃팅하도록 첫 번째 활동을 설정하십시오.

   >[!NOTE]
   >
   >페이지의 앞부분에서 mbox를 선택하십시오. 이 코드는 방문자가 활동을 경험하는지 여부를 결정합니다. 브라우저가 mbox를 처음 발견하기만 하면 이 값을 설정하는 데 사용할 수 있습니다.

1. 사용자 프로필 매개 변수 `user.twogroups`이(가) GroupB에 대해 지정된 값과 일치하도록 두 번째 활동을 설정하십시오.

## 3개 이상의 활동 설정 {#three-or-more}

3개 이상의 함께 수행할 수 없는 활동을 설정하는 것은 2개를 설정하는 것과 비슷하지만, 프로필 속성 JavaScript을 변경하여 각 활동에 대한 별도의 그룹을 만들고 각 활동을 보는 사용자를 결정해야 합니다. 홀수 또는 짝수의 그룹 생성 여부에 따라 난수 생성이 달라진다.

예를 들어 그룹을 4개 만들려면 다음 JavaScript를 사용하십시오.

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

이 예에서 방문자를 그룹에 할당하는 난수 생성에 사용된 수학은 그룹이 2개인 경우와 동일합니다. 임의 소수가 생성된 다음 내림되어 정수를 만듭니다.

### 홀수 그룹 사용 {#odd-groups}

홀수의 그룹 또는 100이 균등하게 나누어지지 않는 숫자를 만들 경우 소수점 이하 정수를 반올림하지 마십시오. 소수를 반올림하지 않으면 정수가 아닌 범위를 지정할 수 있습니다. 이렇게 하려면 다음 줄을 변경합니다.

| | 선 |
| --- | --- |
| 바꾸기 | `var ran_number=Math.floor(Math.random()*100);` |
| 포함 | `var ran_number=Math.random()*100;` |

예를 들어 방문자를 동일한 그룹 3개에 배치하려면 다음 코드를 사용하십시오.

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}
