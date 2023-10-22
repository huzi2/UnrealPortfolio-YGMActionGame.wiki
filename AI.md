# AI

## 목차

- [AI 구현](#AI-구현)

- [비헤이비어 트리](#비헤이비어-트리)

- [블랙보드](#블랙보드)

- [태스크](#태스크)

- [데코레이터](#데코레이터)

- [PawnSensingComponent](#PawnSensingComponent)

---

## AI 구현

- YGMActionGame에서 적 캐릭터의 구현 설명

1. 기본 상태는 Idle로 시작

2. 타겟(플레이어)이 PawnSensingComponent를 통해서 시야에 들어오면 타겟으로 설정하고 Check 상태로 변경

3. Check에서 타겟과의 거리를 잰다.

    1. 타겟이 최대 공격 사거리 밖에 있으면 Dash 상태로 변경

        1. Dash 상태에서는 타겟으로 최소 공격 사거리 ~ 최대 공격 사거리 반경 안으로 랜덤 값으로 이동

    2. 타겟이 최소 공격 사거리 ~ 최대 공격 사거리 안에 있으면 타겟과의 방향을 확인

        1. 공격 사거리와 공격 방향을 기준으로 사용할 공격 애니메이션을 결정

        2. 만약 타겟이 정면이라면 바로 Attack 상태로 변경하고 공격 수행

        3. 그 외의 방향이라면 해당 방향 공격 애니메이션이 있는 지 확인하고 50% 확률로 수행. 없으면 Rotate 상태로 변경하고 타겟 쪽으로 회전

4. 모든 상태는 끝나고 Check로 다시 돌아간다.

5. 타겟이 인식 거리 밖으로 나가면 Idle로 변경

<details>
<summary>CharacterTypes.h</summary>

```c++
// 적 캐릭터는 EnemyState Enum을 기준으로 행동한다.
UENUM(BlueprintType)
enum class EEnemyState : uint8
{
	EES_NoState UMETA(DisplayName = "NoState"),
	EES_Dead UMETA(DisplayName = "Dead"),
	EES_Idle UMETA(DisplayName = "Idle"),
	EES_Check UMETA(DisplayName = "Check"),
	EES_Rotate UMETA(DisplayName = "Rotate"),
	EES_Dash UMETA(DisplayName = "Dash"),
	EES_Attack UMETA(DisplayName = "Attack")
};
```

</details>

<details>
<summary>EnemyAIController.h</summary>

```c++
// AI에 필요한 변수는 AI 컨트롤러로 블랙보드에서 얻어온다.
class YGMACTIONGAME_API AEnemyAIController : public AAIController
{
...
private:
	// 공격 대상으로 삼는 타겟 액터
	UPROPERTY(EditAnywhere, Category = "AI")
	FName TargetActorKeyName;

	// 현재 적 캐릭터의 EnemyState
	UPROPERTY(EditAnywhere, Category = "AI")
	FName EnemyStateKeyName;

	// 공격 최소 사거리
	UPROPERTY(EditAnywhere, Category = "AI")
	FName MinAttackRagneKeyName;

	// 공격 최대 사거리
	UPROPERTY(EditAnywhere, Category = "AI")
	FName MaxAttackRagneKeyName;
};
```

</details>

<details>
<summary>EnemyCharacter.h</summary>

```c++
// 적 캐릭터가 가지는 공격 애니메이션을 결정할 변수들
// 최소 공격 사거리와 최대 공격 사거리, 공격 확률을 통해 공격 애니메이션을 결정한다.
USTRUCT()
struct FEnemyAttackRangeMontage
{
	GENERATED_USTRUCT_BODY()

public:
	UPROPERTY(EditAnywhere)
	UAnimMontage* AttackMontage;

	UPROPERTY(EditAnywhere)
	float MinAttackRange;

	UPROPERTY(EditAnywhere)
	float MaxAttackRange;

	UPROPERTY(EditAnywhere)
	int32 AttackPercentage = 100;
};

class YGMACTIONGAME_API AEnemyCharacter : public ABaseCharacter
{
...
	// 공격 방향에 따라 사용할 공격 애니메이션들을 저장
	UPROPERTY(EditAnywhere, Category = "Animations")
	TMap<EDir, FEnemyAttackRangeMontageArray> EnemyAttackMontages;

	// AI. 사용할 비헤이비어 트리 에셋
	UPROPERTY(EditDefaultsOnly, Category = "AI")
	UBehaviorTree* BehaviorTree

	// 타겟을 인식하는 거리. 벗어나면 타겟 해제
	UPROPERTY(EditAnywhere, Category = "AI")
	float SightRange;

	// 최대 공격 사거리
	UPROPERTY(EditAnywhere, Category = "AI")
	float MaxAttackRange;

	// 최소 공격 사거리
	UPROPERTY(EditAnywhere, Category = "AI")
	float MinAttackRange;
...
};
```

</details>

<details>
<summary>EnemyCharacter.cpp</summary>

```c++
// 적 캐릭터가 타겟(플레이어)을 보면 타겟 액터로 설정하고 Check 상태로 변경
void AEnemyCharacter::PawnSee(APawn* SeenPawn)
{
	if (!SeenPawn) return;
	if (!EnemyAIController) return;
	if (EnemyAIController->GetTargetActor() == SeenPawn) return;
	if (CharacterAnimInstance && CharacterAnimInstance->Montage_IsPlaying(SpawnMontage)) return;

	EnemyAIController->SetTargetActor(SeenPawn);
	SetEnemyState(EEnemyState::EES_Check);
}

// 적 캐릭터의 상태 변경 함수
void AEnemyCharacter::CheckNextState()
{
	if (!EnemyAIController) return;

	AActor* TargetActor = EnemyAIController->GetTargetActor();
	// 타겟이 없으면 계속 Idle 상태
	if (!TargetActor)
	{
		SetEnemyState(EEnemyState::EES_Idle);
		return;
	}

	const float DistanceToTarget = UYGMActionGameLibrary::GetDistance(GetActorLocation(), TargetActor->GetActorLocation());

	// 적이 인식 거리 밖이면 타겟 해제 후 Idle
	if (DistanceToTarget > SightRange)
	{
		EnemyAIController->SetTargetActor(nullptr);
		SetEnemyState(EEnemyState::EES_Idle);
		return;
	}

	switch (static_cast<EEnemyState>(EnemyAIController->GetEnemyState()))
	{
	case EEnemyState::EES_Check: // 적이 인식 거리 안에 있어서 다음 행동을 준비
		// 이전 공격 정보 초기화
		NextAttackMontage = nullptr;
		// 적이 최대 공격 사거리를 벗어나 있다면
		if (DistanceToTarget > MaxAttackRange)
		{
			// 최소 공격 사거리와 최대 공격 사거리 사이의 범위로 적에게 돌진
			SetEnemyState(EEnemyState::EES_Dash);
		}
		// 적이 최대 공격 사거리 안에 있다면
		else
		{
			const EDir DirectionToTarget = UYGMActionGameLibrary::GetDirection(this, TargetActor->GetActorLocation());
			// 공격 상태에서 사용할 공격 애니메이션 확인
			NextAttackMontage = GetAttackMontage(DistanceToTarget, DirectionToTarget);

			// 설정된 공격이 없거나 확률로 공격이 정해지지 않았으면 이동
			if (!NextAttackMontage)
			{
				SetEnemyState(EEnemyState::EES_Dash);
			}
			else
			{
				// 정면이면 바로 공격
				if (DirectionToTarget == EDir::ED_Front)
				{
					SetEnemyState(EEnemyState::EES_Attack);
				}
				else
				{
					// 회전 혹은 회전이 포함된 공격 몽타주 실행. 공격 몽타주가 있다면 50% 확률로 발동
					if (UYGMActionGameLibrary::CheckPercentage(50) && NextAttackMontage)
					{
						SetEnemyState(EEnemyState::EES_Attack);
					}
					else
					{
						SetEnemyState(EEnemyState::EES_Rotate);
					}
				}
			}
		}
		break;
	case EEnemyState::EES_Rotate: // 적이 정면이 아니라 회전해야함
	case EEnemyState::EES_Dash: // 적에게 다가간다
	case EEnemyState::EES_Attack: // 사거리와 방향이 모두 적절하면 공격 수행
		// 위 행동들은 비헤이비어 트리에서 수행. 이후에 체크로 다시 변경
		SetEnemyState(EEnemyState::EES_Check);
		break;
	default:
		break;
	}
}
```

</details>

---

## 비헤이비어 트리

- AI를 구현하기 위한 행동 트리

- 적 캐릭터의 AI를 구현

<details>
<summary>EnemyCharacter.cpp</summary>

```c++
// 적 캐릭터에 비헤이비어 트리 변수를 설정
class YGMACTIONGAME_API AEnemyCharacter : public ABaseCharacter
{
	UPROPERTY(EditDefaultsOnly, Category = "AI")
	UBehaviorTree* BehaviorTree;
};
```

</details>

<details>
<summary>EnemyAIController.cpp</summary>

```c++
void AEnemyAIController::OnPossess(APawn* InPawn)
{
...
	// AI 컨트롤러에서 비헤이비어 트리 실행
	AEnemyCharacter* EnemyCharacter = Cast<AEnemyCharacter>(InPawn);
	if (EnemyCharacter)
	{
		RunBehaviorTree(EnemyCharacter->GetBehaviorTree());
	}
}
```

</details>

<details>
<summary>Image</summary>
<img width="1281" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/3cbd6825-3c5d-4299-a5e4-f4bdabccd185">

- 비헤이비어 트리 에셋

- 적 캐릭터의 EnemyState에 따라 행동을 결정

- EnemyState::Check : 현재 State와 타겟(플레이어)의 상태에 따라 다음 State를 결정(Attack이면 공격 애니메이션도 결정)

- EnemyState::Rotate : 타겟 위치로 캐릭터를 천천히 회전

- EnemyState::Dash : 타겟 위치로 캐릭터를 랜덤 간격으로 이동

- EnemyState::Attack : Check에서 결정된 공격 애니메이션을 수행
</details>

---

## 블랙보드

- 비헤이비어 트리의 뇌 역할을 하는 에셋으로 비헤이비어 트리의 행동을 정할 변수를 키로 저장

- 타겟 액터, 나의 상태, 공격 사거리 등을 확인하면서 비헤이비어 트리의 행동을 정한다.

<details>
<summary>EnemyAIController.cpp</summary>

```c++
// AI 컨트롤러에서 블랙보드에 값 설정
void AEnemyAIController::SetEnemyState(const uint8 EnmeyState)
{
	if (!GetBlackboardComponent()) return;
	GetBlackboardComponent()->SetValueAsEnum(EnemyStateKeyName, EnmeyState);
}

// AI 컨트롤러에서 블랙보드 값 가져오기
uint8 AEnemyAIController::GetEnemyState() const
{
	if (!GetBlackboardComponent()) return 0;
	return GetBlackboardComponent()->GetValueAsEnum(EnemyStateKeyName);
}
```

</details>

<details>
<summary>Image</summary>
<img width="123" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/a18d14a6-e7a8-4dbd-a2e6-c9d84e4b4b1c">

- 블랙보드 에셋에서 사용 중인 키

- SelfActor : 자신 액터

- TargetActor : 공격할 타겟 액터

- EnemyState : 현재 캐릭터의 상태 Enum

- MinAttackRange : 최소 공격 거리

- MaxAttackRange : 최대 공격 거리

</details>

---

## 태스크

- AI가 하는 작업을 수행하는 노드

- 기존 태스크 노드 외에도 커스텀 태스크 노드를 만들어 AI의 행동을 수행

<details>
<summary>BTTask_RotateToTarget.h</summary>

```c++
// UBTTaskNode를 상속받아서 커스텀 태스크 클래스 생성(타겟으로 캐릭터를 회전시키는 태스크)
class YGMACTIONGAME_API UBTTask_RotateToTarget : public UBTTaskNode
{
	GENERATED_BODY()
	
private:
	UBTTask_RotateToTarget();

private:
	virtual EBTNodeResult::Type ExecuteTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory) final;
	virtual void TickTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds) final;
	virtual FString GetStaticDescription() const final;

private:
	// 회전 타겟으로 삼을 블랙보드 키
	UPROPERTY(EditAnywhere, Category = "Blackboard")
	FBlackboardKeySelector TargetActorKey;

	// 회전이 완료될 각도
	UPROPERTY(EditAnywhere)
	float AcceptanceAngle;
...
};
```

</details>

<details>
<summary>BTTask_RotateToTarget.cpp</summary>

```c++
// 생성자에서 기본값 설정
UBTTask_RotateToTarget::UBTTask_RotateToTarget()
	: AcceptanceAngle(15.f)
{
	NodeName = TEXT("Rotate To Target");
	bNotifyTick = true;

	// 블랙보드 키값의 이름과 AActor 타입의 클래스만 설정할 수 있도록 함
	TargetActorKey.SelectedKeyName = TEXT("TargetActor");
	TargetActorKey.AddObjectFilter(this, GET_MEMBER_NAME_CHECKED(UBTTask_RotateToTarget, TargetActorKey), AActor::StaticClass());
}

// 비헤이비어 트리에서 보이는 설명 설정
FString UBTTask_RotateToTarget::GetStaticDescription() const
{
	FString KeyDesc("invalid");
	if (TargetActorKey.SelectedKeyType == UBlackboardKeyType_Object::StaticClass())
	{
		KeyDesc = TargetActorKey.SelectedKeyName.ToString();
	}
	return FString::Printf(TEXT("%s: %s"), *Super::GetStaticDescription(), *KeyDesc);
}

// 태스크 수행 함수. 블랙보드에 설정된 값을 확인해서 해당 액터로 회전하도록 Focus 설정
EBTNodeResult::Type UBTTask_RotateToTarget::ExecuteTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory)
{
...
	// 블랙보드에서 키 값을 바탕으로 타겟으로 삼을 액터를 가져옴
	TargetActor = Cast<AActor>(BlackboardComp->GetValueAsObject(TargetActorKey.SelectedKeyName));
	if (!TargetActor) return EBTNodeResult::Failed;

	MainActor = AIController->GetPawn();
	if (!MainActor) return EBTNodeResult::Failed;

	// 타겟 액터를 SetFocus(). 캐릭터 무브먼트에 설정된 회전 속도대로 회전한다.
	AIController->SetFocus(TargetActor);

	// 타겟 액터로 회전을 진행 중이고, 완료되지는 않았으므로 InProgress
	return EBTNodeResult::InProgress;
}

void UBTTask_RotateToTarget::TickTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds)
{
...
	// 타겟 액터쪽으로 AcceptanceAngle 사이로 회전이 됬으면 태스크 완료(Succeeded)
	const float TargetToAngle = UYGMActionGameLibrary::GetAngleActorToActor(MainActor, TargetActor);
	if (TargetToAngle <= AcceptanceAngle)
	{
		AIController->ClearFocus(EAIFocusPriority::Gameplay);
		FinishLatentTask(OwnerComp, EBTNodeResult::Succeeded);
	}
}
```

</details>

<details>
<summary>Image</summary>
<img width="164" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/03e983c7-b011-4fda-b0d6-c1cd599bf7fe">

<img width="342" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/d5471688-260a-432d-8a18-2b8c2fb7f865">

- Rotate To Target 태스크 노드

- 클래스에서 설정한 설명이 표시되고, 블랙보드 키와 각도를 수정할 수 있다.

</details>

---

## 데코레이터

- 트리의 노드를 실행할 지 여부를 확인

- 기존 데코레이터 노드 외에도 커스텀 데코레이터 노드를 만들어 AI의 행동을 결정

<details>
<summary>BTDecorator_EnemyState.h</summary>

```c++
// UBTDecorator를 상속받아서 커스텀 데코레이터 클래스 생성(현재 캐릭터의 EnemyState Enum을 체크하는 커스텀 데코레이터)
class YGMACTIONGAME_API UBTDecorator_EnemyState : public UBTDecorator
{
	GENERATED_BODY()

private:
	UBTDecorator_EnemyState();

private:
	virtual bool CalculateRawConditionValue(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory) const final;
	virtual FString GetStaticDescription() const final;

private:
	// 체크할 EnemyState 타입
	UPROPERTY(EditAnywhere)
	EEnemyState CheckEnemyState;
};
```

</details>

<details>
<summary>BTDecorator_EnemyState.cpp</summary>

```c++
// Enum 값을 FString으로 바꿔서 노드 설명란에 보이도록 설정
FString UBTDecorator_EnemyState::GetStaticDescription() const
{
	const UEnum* EnumPtr = FindObject<UEnum>(ANY_PACKAGE, TEXT("EEnemyState"), true);
	if (!EnumPtr) return FString("Invalid");
	const FString EnumString = EnumPtr->GetDisplayNameTextByIndex(static_cast<int32>(CheckEnemyState)).ToString();
	return FString::Printf(TEXT("%s: %s"), *Super::GetStaticDescription(), *EnumString);
}

// 블랙보드에 저장된 EnemyState를 확인해서 데코레이터 체크
bool UBTDecorator_EnemyState::CalculateRawConditionValue(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory) const
{
	UBlackboardComponent* BlackboardComp = OwnerComp.GetBlackboardComponent();
	if (!BlackboardComp) return false;

	EEnemyState State = static_cast<EEnemyState>(BlackboardComp->GetValueAsEnum(TEXT("EnemyState")));

	return CheckEnemyState == State ? true : false;
}
```

</details>

<details>
<summary>Image</summary>
<img width="129" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/47ddc68f-4445-4b89-accd-e47677136acb">

<img width="332" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/089d9dd6-e294-4636-bed7-c35010fd2dde">

- Enemy State 체크하는 데코레이터 노드

- 클래스에서 설정한 설명이 표시되고, 블랙보드 값을 수정할 수 있다.

</details>

---

## PawnSensingComponent

- 액터의 시각과 청각을 구현하는 컴포넌트

- 적 액터에게 시각을 주어서 타겟을 포착하면 AI 행동을 수행하도록 구현

<details>
<summary>EnemyCharacter.h</summary>

```c++
// 적 캐릭터에 UPawnSensingComponent 추가
class YGMACTIONGAME_API AEnemyCharacter : public ABaseCharacter
{
...
private:
	// Components
	UPROPERTY(VisibleAnywhere, Category = "Components")
	UPawnSensingComponent* PawnSensingComponent;
...
};
```

</details>

<details>
<summary>EnemyCharacter.cpp</summary>

```c++
// UPawnSensingComponent의 OnSeePawn 델리게이트에 캐릭터의 시야에 타겟이 들어왔을 때 수행할 함수를 연결
void AEnemyCharacter::BeginPlay()
{
...
	if (PawnSensingComponent)
	{
		PawnSensingComponent->OnSeePawn.AddDynamic(this, &AEnemyCharacter::PawnSee);
		// 시야 범위를 설정
		PawnSensingComponent->SightRadius = SightRange;
	}
...
}

// 적 캐릭터의 시야에 Pawn이 들어오면 SeenPawn에 저장
void AEnemyCharacter::PawnSee(APawn* SeenPawn)
{
	if (!SeenPawn) return;
	if (!EnemyAIController) return;
	// 중복 타겟 예외처리
	if (EnemyAIController->GetTargetActor() == SeenPawn) return;
	if (CharacterAnimInstance && CharacterAnimInstance->Montage_IsPlaying(SpawnMontage)) return;

	// AI 컨트롤러에 타겟으로 설정(블랙보드에 저장)하고 EnemyState를 Check로 변경하여 AI 수행을 시작
	EnemyAIController->SetTargetActor(SeenPawn);
	SetEnemyState(EEnemyState::EES_Check);
}
```

</details>

<details>
<summary>Image</summary>

<img width="317" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/44dcacb9-35ba-4b08-b419-21c034dce311">

- PawnSensingComponent의 변수값

<img width="684" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/6205e2cd-a659-401d-a3f3-8077939dfd72">

- 에디터에서 보이는 적 캐릭터의 시야각

</details>

---