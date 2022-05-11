# Validate Data
Check whether data on a blueprint is correctly set in `IsDataValid`. If `EDataValidationResult::Invalid` is returned, the blueprint will fail to compile with an error specified in `ValidationErrors`

![image](https://user-images.githubusercontent.com/5272590/167805596-a30165e0-e04c-4249-a824-245a515c7bf2.png)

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