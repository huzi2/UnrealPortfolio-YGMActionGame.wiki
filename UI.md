# UI

## 목차

- [게임 내 체력바](#게임-내-체력바)

---

## 게임 내 체력바

- 게임 내 캐릭터 위에 표시되는 체력바의 구현

<details>
<summary>HealthBar.h</summary>

```c++
// 체력바 위젯 클래스 생성
class YGMACTIONGAME_API UHealthBar : public UUserWidget
{
	GENERATED_BODY()
	
public:
	UPROPERTY(meta = (BindWidget))
	UProgressBar* HealthBar;
};
```

</details>

<details>
<summary>HealthBarComponent.h</summary>

```c++
// 위 UHealthBar를 관리하는 컴포넌트 생성
class YGMACTIONGAME_API UHealthBarComponent : public UWidgetComponent
{
	GENERATED_BODY()
	
public:
	void SetHealthBarPercent(const float Percent);

private:
	UPROPERTY()
	UHealthBar* HealthBarWidget;
};
```

</details>

<details>
<summary>BaseCharacter.cpp</summary>

```c++
// 데미지를 입었을 때 HealthBarComponent를 통해서 체력바 갱신
float ABaseCharacter::TakeDamage(float DamageAmount, FDamageEvent const& DamageEvent, AController* EventInstigator, AActor* DamageCauser)
{
...
		AttributeComponent->ReceiveDamage(DamageAmount);

		if (HealthBarComponent)
		{
			// 체력은 AttributeComponent가 관리. AttributeComponent에서 체력을 얻어서 체력바 갱신
			HealthBarComponent->SetHealthBarPercent(AttributeComponent->GetHealthPercent());
		}
...
}
```

</details>

<details>
<summary>Image</summary>

<img width="178" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/8f8df716-3bab-4c07-8869-b2ca7c806719">
<img width="105" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/8ec0d2a0-6810-42ea-83db-b8c404f187c1">

- 체력바 UI 제작

<img width="409" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/0c002b18-62bc-4fb4-8c49-049f134c921c">

- 위젯 스페이스 타입을 스크린으로 지정(플레이어 화면 기준으로 보임)

</details>

<details>
<summary>Result</summary>

<img width="880" alt="image" src="https://github.com/huzi2/UnrealPortfolio-YGMActionGame/assets/31639085/5908c8de-5e57-4b04-97e2-982a740498a2">

</details>

---