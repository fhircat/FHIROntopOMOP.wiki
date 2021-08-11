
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


