# AI

## 목차

- [비헤이비어 트리](#비헤이비어-트리)

- [블랙보드](#블랙보드)

- [태스크](#태스크)

- [데코레이터](#데코레이터)

---

## 비헤이비어 트리

<details>
<summary>Code</summary>

```
// 적 캐릭터에 비헤이비어 트리 변수를 설정
class YGMACTIONGAME_API AEnemyCharacter : public ABaseCharacter
{
	UPROPERTY(EditDefaultsOnly, Category = "AI")
	UBehaviorTree* BehaviorTree;
};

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

---

## 태스크

---

## 데코레이터

---