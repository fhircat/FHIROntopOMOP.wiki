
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
   * join query across person and concept tables
* the datatype of the :Patient.address is Address. It maps to the Location reference. how to get values from a reference is a challenge.
   * Patient.address [ rr:template "http://hl7.org/fhir/Location/{location_id}/Location.address" ]
* need to handle extensions - Race and Ethnicity


## # provider -> :Practitioner

```ttl
[] # provider -> :Practitioner
    rr:logicalTable       [ rr:tableName "provider" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/Practitioner/{provider_id}" ] ;
    rr:predicateObjectMap [ a                  :Paractitioner ;
                            :Resource.id       [ :value [ rr:column "provider_id" ] ] ;
                            :Practitioner.identifier [ :value [  rr:column "npi" ] ] ;
                            :Practitioner.name [ :value [  rr:column "name" ] ] ;
                            :Practitioner.gender    [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                        rr:template "http://hl7.org/fhir/CodeableConcept.coding/{gender_concept_id}" ] ] ;
                            :Practitioner.birthDate [ :value [ rr:column   "year_of_birth" ; ## only year of birth
                                                          rr:datatype xsd:dateTime ] ] ; # 0..1 The date of birth for the individual
                            :Practitioner.qualification [ :Practitioner.qualification.identifier [:Identifier.value [:value [rr:column "dea"]]]];
                          ] .


[] # provider -> :PractitionerRole
    rr:logicalTable       [ rr:tableName "provider" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/PractitionerRole/{provider_id}" ] ;
    rr:predicateObjectMap [ a                  :PactitionerRole ;
                            :Resource.id       [ :value [ rr:column "provider_id" ] ] ;
                            :PractitionerRole.speciality    [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                        rr:template "http://hl7.org/fhir/CodeableConcept.coding/{specialty_concept_id}" ] ] ;
                            :PractitionerRole.location [ rr:template "http://hl7.org/fhir/Location/{location_id}" ] ;
                            :PractitionerRole.practitioner [ rr:template "http://hl7.org/fhir/Practitioner/{provider_id}" ] ;
                          ] .



```
* the datatype of the Practitioner.identifier is Identifier. need to revise RDF
* in OMOP, the value of the gender is a concept id (gender_concept_id). We need to consider a function that can covert concept id into code representation
* only year_of_birth is available for :Practitioner.birthDate.

## care_site -> :Location

```ttl

] # care_site -> :Location
    rr:logicalTable       [ rr:tableName "care_site" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/Location/{care_site_id}" ] ;
    rr:predicateObjectMap [ a                  :Location ;
                            :Resource.id       [ :value [ rr:column "care_site_id" ] ] ;
                            :Location.name       [ :value [ rr:column "care_site_name" ] ] ;
                            :Location.type    [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                        rr:template "http://hl7.org/fhir/CodeableConcept.coding/{place_of_service_concept_id}" ] ] ;
                            :Location.partOf [ rr:template "http://hl7.org/fhir/Location/{location_id}" ] ; #Address vs. location_id
                          ] .


[] # care_site -> :Organization
    rr:logicalTable       [ rr:tableName "care_site" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/Organization/{care_site_id}" ] ;
    rr:predicateObjectMap [ a                  :Location ;
                            :Resource.id       [ :value [ rr:column "care_site_id" ] ] ;
                            :Organization.name       [ :value [ rr:column "care_site_name" ] ] ;
                            :Organization.type    [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                        rr:template "http://hl7.org/fhir/CodeableConcept.coding/{place_of_service_concept_id}" ] ] ;
                            :Organization.partOf [ rr:template "http://hl7.org/fhir/Location/{location_id}" ] ; #Address vs. location_id
                          ] .

```
* need to examine the semantics of :Location.partOf and :Organization.partOf
* Both Location and Organization have .address -> location reference

## location -> :Location

```ttl
[] # location -> :Location
    rr:logicalTable       [ rr:tableName "location" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/Location/{location_id}" ] ;
    rr:predicateObjectMap [ a                  :Location ;
                            :Resource.id       [ :value [ rr:column "location_id" ] ] ;
                            :Location.address       [ :Address.line [:value [ rr:column "address_1" ] ]  ;
                                                     :Address.line [:value [ rr:column "address_2" ] ]  ;
                                                     :Address.city [:value [ rr:column "city" ] ]  ;
                                                     :Address.state [:value [ rr:column "state" ] ]  ;
                                                     :Address.postalCode [:value [ rr:column "zip" ] ] ;
                                                     :Address.country [:value [ rr:column "country" ] ]  ;]
                                 
                          ] .

```

* an example of Address datatype. may need to fix the syntax.


## condition_occurrence -> :Condition
```ttl

[] # condition_occurrence -> :Condition
    rr:logicalTable       [ rr:tableName "condition_occurrence" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/Condition/{condition_occurrence_id}" ] ;
    rr:predicateObjectMap [ a                            :Condition ;
                            :Resource.id                 [ :value [ rr:column "condition_occurrence_id" ] ] ;
                            :Condition.code              [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{condition_concept_id}" ] ] ;
                            :Condition.category          [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{condition_type_concept_id}" ] ] ;
                            :Condition.subject           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Patient/{person_id}" ] ;
                            :Condition.encounter           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Encounter/{visit_occurrence_id}" ] ;
                            :Condition.onsetDateTime     [ :value [ rr:column   "condition_start_datetime" ;
                                                                    rr:datatype xsd:dateTime ] ] ;
                            :Condition.abatementDateTime [ :value [ rr:column   "condition_end_datetime" ;
                                                          rr:datatype xsd:dateTime ] ] ; 
                            ].
```

* may need to add Condition.clinicalStatus and Condition.verificationStatus in

## visit_occurrence -> :Encounter
```ttl

[] # visit_occurrence -> :Encounter
    rr:logicalTable       [ rr:tableName "visit_occurrence" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/Encounter/{visit_occurrence_id}" ] ;
    rr:predicateObjectMap [ a                            :Procedure ;
                            :Resource.id                 [ :value [ rr:column "visit_occurrence_id" ] ] ;
                            :Encounter.status            [ :value  "finished"  ] ; ## to be implemented
                            :Encounter.type              [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{visit_concept_id}" ] ] ;
                            :Encounter.class          [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{visit_type_concept_id}" ] ] ;
                            :Encounter.subject           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Patient/{person_id}" ] ;
                            :Encounter.period     [ :Period.start [:value [ rr:column   "visit_start_datetime" ;
                                                                   rr:datatype xsd:dateTime ] ]  ;
                                                   :Period.end [:value [ rr:column   "visit_end_datetime" ;
                                                                   rr:datatype xsd:dateTime ] ] ] ;                  
                             ] .
        

```
* Encounter.status is a predefined value

## procedure_occurrence -> :Procedure

```ttl
[] # procedure_occurrence -> :Procedure
    rr:logicalTable       [ rr:tableName "procedure_occurrence" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/Procedure/{procedure_occurrence_id}" ] ;
    rr:predicateObjectMap [ a                            :Procedure ;
                            :Resource.id                 [ :value [ rr:column "procedure_occurrence_id" ] ] ;
                            :Procedure.code              [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{procedure_concept_id}" ] ] ;
                            :Procedure.category          [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{procedure_type_concept_id}" ] ] ;
                            :Procedure.subject           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Patient/{person_id}" ] ;
                            :Procedure.encounter           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Encounter/{visit_occurrence_id}" ] ;
                            :Procedure.performedDateTime     [ :value [ rr:column   "procedure_datetime" ;
                                                                       rr:datatype xsd:dateTime ] ] ;                  
                            
                            
                             ] .


```

## drug_exposure -> :MedicationStatement

```ttl
[] # drug_exposure -> :MedicationStatement
    rr:logicalTable       [ rr:tableName "drug_exposure" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/MedicationStatement/{drug_exposure_id}" ] ;
    rr:predicateObjectMap [ a                            :Procedure ;
                            :Resource.id                 [ :value [ rr:column "drug_exposure_id" ] ] ;
                            :MedicationStatement.status            [ :value  "completed"  ] ; ## to be implemented
                            :MedicationStatement.statusReason      [ :value [ rr:column "stop_reason" ] ] ; ## expect codeableConcept but ...
                            :MedicationStatement.medicationCodeableConcept              [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{drug_concept_id}" ] ] ;
                            :MedicationStatement.category          [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{drug_type_concept_id}" ] ] ;
                            :MedicationStatement.subject           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Patient/{person_id}" ] ;
                            :MedicationStatement.context           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Encounter/{visit_occurrence_id}" ] ;
                            :MedicationStatement.context           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Patient/{person_id}" ] ;
                            :MedicationStatement.effectivePeriod     [ :Period.start [:value [ rr:column   "drug_exposure_start_datetime" ;
                                                                   rr:datatype xsd:dateTime ] ]  ;
                                                                      :Period.end [:value [ rr:column   "drug_exposure_end_datetime" ;
                                                                   rr:datatype xsd:dateTime ] ] ] 
                          ] .  
                          
          
```

* :MedicationStatement.status is a predefined value
* delete  :MedicationStatement.context           [ rr:termType rr:IRI ;
                                                 rr:template "http://hl7.org/fhir/Patient/{person_id}" ] ;
## measurement -> :Observation

```ttl

[] # measurement -> :Observation
    rr:logicalTable       [ rr:tableName "measurement" ] ;
    rr:subjectMap         [ rr:template "http://hl7.org/fhir/Observation/{measurement_id}" ] ;
    rr:predicateObjectMap [ a                            :Observation ;
                            :Resource.id                 [ :value [ rr:column "measurement_id" ] ] ;
                            :Observation.code              [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{measurement_concept_id}" ] ] ;
                            :Observation.category          [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                     rr:template "http://hl7.org/fhir/CodeableConcept.coding/{measurement_type_concept_id}" ] ] ;
                            :Observation.subject           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Patient/{person_id}" ] ;
                            :Observation.encounter           [ rr:termType rr:IRI ;
                                                           rr:template "http://hl7.org/fhir/Encounter/{visit_occurrence_id}" ] ;
                            :Observation.effectiveDateTime     [ :value [ rr:column   "measurement_datetime" ;
                                                                       rr:datatype xsd:dateTime ] ] ;                  
                            :Observation.valueCodeableConcept         [ :CodeableConcept.coding [ rr:termType rr:IRI ;
                                                                                                  rr:template "http://hl7.org/fhir/CodeableConcept.coding/{value_as_concept_id}" ] ] ;
                            :Observation.valueString         [ :value [ rr:column   "value_as_number" ;
                                                                       rr:datatype xsd:string ] ] ; 
                            :Observation.valueQuantity        [ :Quantity.value [:value [ rr:column   "value_as_number" ] ]  ;
                                                                    :Quantity.unit  [:value [ rr:column "unit_concept_id"   ] ] ] ; ## to be discussed
                            :Observation.referenceRange [ :Observation.referenceRange.low [:value [rr:column   "range_low" ] ]  ;  
                                                         :Observation.referenceRange.high [:value [rr:column   "range_high" ] ] ] ;                                                                      
                             ] .

```
* in :Observation.valueQuantity, unit_concept_id is a concept id. needs a function to convert concept id to a string.