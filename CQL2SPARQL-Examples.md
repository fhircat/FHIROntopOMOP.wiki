
** Example 1

```txt

[Patient] A where A.active = true and A.gender = 'male'
QUERY(
	FILTER(
		ITERATE('Patient') as A,
		AND(
			EQUALS(
				FIELD(
					ALIAS_REF('A'),
					'active'
				),
				true
			),
			EQUALS(
				FIELD(
					ALIAS_REF('A'),
					'gender'
				),
				'male'
			)
		)
	),
	RETURN(ALIAS_REF('A'))
)



```