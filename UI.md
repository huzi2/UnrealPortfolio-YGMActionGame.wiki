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
	if (AttributeComponent)
	{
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

---