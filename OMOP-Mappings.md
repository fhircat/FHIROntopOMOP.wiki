
## person -> :Patient

```ttl

@prefix :       <http://hl7.org/fhir/> .
@prefix xsd:    <http://www.w3.org/2001/XMLSchema#> .
@prefix rr:     <http://www.w3.org/ns/r2rml#>.

[] # person -> :Patient
    rr:logicalTable        [rr:sqlQuery '''SELECT *,
		CASE 
			WHEN "gender_source_value" LIKE 'M' or "gender_source_value" LIKE 'male' THEN 'male'
	        WHEN "gender_source_value" LIKE 'F' or "gender_source_value" LIKE 'female' THEN 'female'
			ELSE 'other' 
		END AS gender
    FROM person''' ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/Patient/{person_id}" ] ;
    rr:predicateObjectMap [ a                  :Patient ;
                            :Resource.id       [ :value [ rr:column "person_id" ] ] ;
                            :Patient.gender    [ :value [ rr:column "gender" ] ] ;
                            :Patient.gender    [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                        rr:template "http://hl7.org/fhir/CodeableConcept.coding/{gender_concept_id}" ] ] ;
                            :Patient.birthDate [ :value [ rr:column   "birth_datetime" ;
                                                          rr:datatype xsd:dateTime ] ] ; # 0..1 The date of birth for the individual
                            :Patient.address [ rr:template "http://hl7.org/fhir/Location/{location_id}" ] ; #Address vs. location_id
                            :Patient.generalPractitioner [ rr:template "http://hl7.org/fhir/Practitioner/{provider_id}" ] ;
                            :Patient.generalPractitioner [ rr:template "http://hl7.org/fhir/PractitionerRole/{provider_id}" ] ;

                          ] .


```
* in OMOP, the value of the gender is a concept id (gender_concept_id). We need to consider a function that can covert concept id into code representation
* the datatype of the :Patient.address is Address. It maps to the Location reference. how to get values from a reference is a challenge.
* need to handle extensions - Race and Ethnicity




 
