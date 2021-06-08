
## Example 1

### CQL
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

### SPARQL

```sparql

PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX fhir: <http://hl7.org/fhir/>

SELECT * WHERE {
  ?sub a fhir:Patient .
  ?sub fhir:Patient.active [fhir:value ?active ] .
  FILTER (str(?actie)='true')
  ?sub fhir:Patient.gender [fhir:value ?gender ] .
  FILTER (str(?gender)='male')
} 

```

## Example 2

### CQL

```txt

[Encounter] A where A.status = 'completed'

QUERY(
	FILTER(
		ITERATE('Encounter') as A,
		EQUALS(
			FIELD(
				ALIAS_REF('A'),
				'status'
			),
			'completed'
		)
	),
	RETURN(ALIAS_REF('A'))
)

```

## Example 3

### CQL

```txt

[Patient] A with [Observation] B such that B.code.text = 'Calcium' and B.valueQuantity > 10'mg' and B.subject = A
QUERY(
	FILTER(
		ITERATE('Patient') as A,
		EXISTS(
			ITERATE('Observation') as B,
			AND(
				EQUALS(
					FIELD(
						FIELD(
							ALIAS_REF('B'),
							'code'
						),
						'text'
					),
					'Calcium'
				),
				MORE(
					FIELD(
						ALIAS_REF('B'),
						'valueQuantity'
					),
					QUANTITY(
						10,
						'mg'
					)
				),
				EQUALS(
					FIELD(
						ALIAS_REF('B'),
						'subject'
					),
					ALIAS_REF('A')
				)
			)
		)
	),
	RETURN(ALIAS_REF('A'))
)

```

## Example 4

### CQL

```txt

[Patient] A with [Observation] B such that B.code.text = 'Calcium' and B.valueQuantity.value > 10 and B.subject = A
QUERY(
	FILTER(
		ITERATE('Patient') as A,
		EXISTS(
			ITERATE('Observation') as B,
			AND(
				EQUALS(
					FIELD(
						FIELD(
							ALIAS_REF('B'),
							'code'
						),
						'text'
					),
					'Calcium'
				),
				MORE(
					FIELD(
						FIELD(
							ALIAS_REF('B'),
							'valueQuantity'
						),
						'value'
					),
					10
				),
				EQUALS(
					FIELD(
						ALIAS_REF('B'),
						'subject'
					),
					ALIAS_REF('A')
				)
			)
		)
	),
	RETURN(ALIAS_REF('A'))
)

```

## Example 5

### CQL

```txt

[Patient] A with [Encounter] B such that B.subject = A
QUERY(
	FILTER(
		ITERATE('Patient') as A,
		EXISTS(
			ITERATE('Encounter') as B,
			EQUALS(
				FIELD(
					ALIAS_REF('B'),
					'subject'
				),
				ALIAS_REF('A')
			)
		)
	),
	RETURN(ALIAS_REF('A'))
)
```
