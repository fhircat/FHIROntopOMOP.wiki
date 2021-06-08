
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