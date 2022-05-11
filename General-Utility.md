# Validate Data
Check whether data on a blueprint is correctly set in `IsDataValid`. If `EDataValidationResult::Invalid` is returned, the blueprint will fail to compile with an error specified in `ValidationErrors`

![image](https://user-images.githubusercontent.com/5272590/167805787-8ec72027-bb26-48f4-b2ef-a0b609ddb388.png)

Example snippet from above screenshot:

```
#if WITH_EDITOR
EDataValidationResult ULyraGamePhaseAbility::IsDataValid(TArray<FText>& ValidationErrors)
{
	EDataValidationResult Result = CombineDataValidationResults(Super::IsDataValid(ValidationErrors), EDataValidationResult::Valid);

	if (!GamePhaseTag.IsValid())
	{
		Result = EDataValidationResult::Invalid;
			ValidationErrors.Add(LOCTEXT("GamePhaseTagNotSet", "GamePhaseTag must be set to a tag representing the current phase."));
	}

	return Result;
}
#endif
```