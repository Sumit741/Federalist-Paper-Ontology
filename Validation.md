# Validation

Result tables below are transcribed from the corresponding CSV files in `QueryResults/`. Values, including full URIs, are preserved as recorded in the CSV files; blank cells mean no value was recorded in the CSV.

## Competency Question Name

**Competency Question:** "1. Which essays are credited to person P, and in which sources?"

**Bridged Datasets:** authorship_records.ttl, authorship_credits.ttl

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?essay ?McLeanNumber ?person ?source

WHERE {
	?record a/rdfs:subClassOf* fed:AuthorshipRecord;
  			fed:creditsPerson ?person;
     		fed:isAboutEssay ?essay;
       		fed:isRecordedIn ?source .
  	?essay fed:hasMcLeanNumber ?McLeanNumber .
}
ORDER BY DESC(?essay)
LIMIT 5
```

**Results:**

| essay | McLeanNumber | person | source |
| --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay9 | 9 | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/BensonList |
| https://w3id.org/federalist-paper-ontology/Essay9 | 9 | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/CorrectorList |
| https://w3id.org/federalist-paper-ontology/Essay9 | 9 | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/GideonEdition |
| https://w3id.org/federalist-paper-ontology/Essay9 | 9 | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/JeffersonList |
| https://w3id.org/federalist-paper-ontology/Essay9 | 9 | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/KentList |


## Competency Question Name

**Competency Question:** "2. Whom does source S credit as the author of essay E? "

**Bridged Datasets:** authorship_records.ttl, authorship_credits.ttl

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?source ?essay ?author
WHERE {
    VALUES ( ?essay) { ( fed:Essay1) }
    ?record a/rdfs:subClassOf* fed:AuthorshipRecord ;
            fed:creditsPerson ?author;
            fed:isAboutEssay ?essay ;
            fed:isRecordedIn ?source .
}
```

**Results:**

| source | author | essay |
| --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Essay1 |
| https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Essay1 |
| https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Essay1 |
| https://w3id.org/federalist-paper-ontology/JeffersonList | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Essay1 |
| https://w3id.org/federalist-paper-ontology/KentList | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Essay1 |


## Competency Question Name

**Competency Question:** "3. Which essays are disputed, and whom does each source credit?"

**Bridged Datasets:** "authorship_records.ttl, authorship_credits.ttl"

**SPARQL Query:**

```
PREFIX fed: https://w3id.org/federalist-paper-ontology/

SELECT DISTINCT ?essay ?person1 ?source1 ?person2 ?source2
WHERE {
    {
        SELECT DISTINCT ?essay ?person1 ?source1 ?person2 ?source2
        WHERE {
            VALUES ?essay { fed:Essay18 }

            ?record1 fed:isAboutEssay ?essay ;
                     fed:creditsPerson ?person1 ;
                     fed:isRecordedIn ?source1 .

            ?record2 fed:isAboutEssay ?essay ;
                     fed:creditsPerson ?person2 ;
                     fed:isRecordedIn ?source2 .

            FILTER(?source1 != ?source2)

            FILTER NOT EXISTS {
                ?record2 fed:creditsPerson ?person1 .
            }
        }
        ORDER BY ?source1 ?source2 ?person1 ?person2
        LIMIT 2
    }
    UNION
    {
        SELECT DISTINCT ?essay ?person1 ?source1 ?person2 ?source2
        WHERE {
            VALUES ?essay { fed:Essay54 }

            ?record1 fed:isAboutEssay ?essay ;
                     fed:creditsPerson ?person1 ;
                     fed:isRecordedIn ?source1 .

            ?record2 fed:isAboutEssay ?essay ;
                     fed:creditsPerson ?person2 ;
                     fed:isRecordedIn ?source2 .

            FILTER(?source1 != ?source2)

            FILTER NOT EXISTS {
                ?record2 fed:creditsPerson ?person1 .
            }
        }
        ORDER BY ?source1 ?source2 ?person1 ?person2
        LIMIT 2
    }
}
ORDER BY ?essay
```

**Results:**

| essay | person1 | source1 | person2 | source2 |
| --- | --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay18 | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/CorrectorList |
| https://w3id.org/federalist-paper-ontology/Essay18 | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/GideonEdition |
| https://w3id.org/federalist-paper-ontology/Essay54 | https://w3id.org/federalist-paper-ontology/Jay | https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/CorrectorList |
| https://w3id.org/federalist-paper-ontology/Essay54 | https://w3id.org/federalist-paper-ontology/Jay | https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/GideonEdition |
| https://w3id.org/federalist-paper-ontology/Essay54 | https://w3id.org/federalist-paper-ontology/Jay | https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/JeffersonList |


## Competency Question Name

**Competency Question:** "4. Which essays do all sources credit to the same person(s)?"

**Bridged Datasets:** "authorship_records.ttl, authorship_credits.ttl, essays.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT ?essay
       (SAMPLE(?person) AS ?author)
       (COUNT(DISTINCT ?source) AS ?sourceCount)
WHERE {
    ?record fed:isAboutEssay ?essay ;
            fed:creditsPerson ?person ;
            fed:isRecordedIn ?source .

    ?essay fed:hasMcLeanNumber ?number .
}
GROUP BY ?essay ?number
HAVING (COUNT(DISTINCT ?person) = 1)
ORDER BY ?number
LIMIT 5
```

**Results:**

| essay | author | sourceCount |
| --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay2 | https://w3id.org/federalist-paper-ontology/Jay | 8 |
| https://w3id.org/federalist-paper-ontology/Essay3 | https://w3id.org/federalist-paper-ontology/Jay | 8 |
| https://w3id.org/federalist-paper-ontology/Essay4 | https://w3id.org/federalist-paper-ontology/Jay | 8 |
| https://w3id.org/federalist-paper-ontology/Essay5 | https://w3id.org/federalist-paper-ontology/Jay | 8 |
| https://w3id.org/federalist-paper-ontology/Essay6 | https://w3id.org/federalist-paper-ontology/Hamilton | 8 |


## Competency Question Name

**Competency Question:** "5. Which essays have a joint claim, and whom does it credit?"

**Bridged Datasets:** "authorship_records.ttl, authorship_credits.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT ?essay ?source
    (GROUP_CONCAT(DISTINCT STRAFTER(STR(?person), STR(fed:)); SEPARATOR=", ") AS ?Authors)
WHERE {
    ?record a fed:JointRecord ;
            fed:isAboutEssay ?essay ;
            fed:creditsPerson ?person ;
            fed:isRecordedIn ?source .
}
GROUP BY ?essay ?source
ORDER BY ?number
LIMIT 5
```

**Results:**

| essay | source | Authors |
| --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay18 | https://w3id.org/federalist-paper-ontology/WashingtonCopyList | Hamilton, Jay, Madison |
| https://w3id.org/federalist-paper-ontology/Essay19 | https://w3id.org/federalist-paper-ontology/WashingtonCopyList | Hamilton, Jay, Madison |
| https://w3id.org/federalist-paper-ontology/Essay20 | https://w3id.org/federalist-paper-ontology/WashingtonCopyList | Hamilton, Jay, Madison |
| https://w3id.org/federalist-paper-ontology/Essay18 | https://w3id.org/federalist-paper-ontology/BensonList | Hamilton, Madison |
| https://w3id.org/federalist-paper-ontology/Essay18 | https://w3id.org/federalist-paper-ontology/KentList | Hamilton, Madison |


## Competency Question Name

**Competency Question:** "6. How many essays does each source credit to each person?"

**Bridged Datasets:** "authorship_records.ttl, authorship_credits.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT ?source ?person (COUNT(DISTINCT ?essay) AS ?essayCount)
WHERE {
    ?record fed:isAboutEssay ?essay ;
            fed:creditsPerson ?person ;
            fed:isRecordedIn ?source .
}
GROUP BY ?source ?person
ORDER BY ?source
LIMIT 6
```

**Results:**

| source | person | essayCount |
| --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Madison | 17 |
| https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Jay | 5 |
| https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Hamilton | 66 |
| https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/Madison | 30 |
| https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/Jay | 4 |
| https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/Hamilton | 51 |


## Competency Question Name

**Competency Question:** "7. For a given claim, what source records it, what type of source is it, and when was it created?"

**Bridged Datasets:** "sources.ttl, authorship_records.ttl"

**SPARQL Query:**

```
source is it, and when was it created?
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT
    ?claimant ?record ?source ?sourceType ?createdDate
WHERE {
    VALUES ?claimant { fed:Madison }

    ?record a/rdfs:subClassOf* fed:AuthorshipRecord ;
            fed:hasClaimant ?claimant ;
            fed:isRecordedIn ?source .

    ?source a ?sourceType .
    ?sourceType rdfs:subClassOf* fed:Source .

    OPTIONAL {
        ?source fed:hasCreatedDate ?createdDate .
    }
}
ORDER BY ?record ?source ?sourceType
LIMIT 5
```

**Results:**

| claimant | record | source | sourceType | createdDate |
| --- | --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/AR_Corrector_1 | https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/AuthorshipList |  |
| https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/AR_Corrector_1 | https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/Source |  |
| https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/AR_Corrector_10 | https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/AuthorshipList |  |
| https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/AR_Corrector_10 | https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/Source |  |
| https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/AR_Corrector_11 | https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/AuthorshipList |  |


## Competency Question Name

**Competency Question:** "8. For a given claim, who is the claimant, and is that different from the source’s writer?"

**Bridged Datasets:** "authorship_record.ttl, source.ttl, agent.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?record ?source ?claimant ?writer ?isDifferent
WHERE {
    {
        SELECT DISTINCT ?record ?source ?claimant ?writer ?isDifferent
        WHERE {
            ?record a/rdfs:subClassOf* fed:AuthorshipRecord ;
                    fed:hasClaimant ?claimant ;
                    fed:isRecordedIn ?source .

            ?source (fed:hasWriter|fed:hasSender) ?writer .

            BIND(?claimant != ?writer AS ?isDifferent)
            FILTER(?isDifferent = true)
        }
        ORDER BY ?source ?record
        LIMIT 3
    }
    UNION
    {
        SELECT DISTINCT ?record ?source ?claimant ?writer ?isDifferent
        WHERE {
            ?record a/rdfs:subClassOf* fed:AuthorshipRecord ;
                    fed:hasClaimant ?claimant ;
                    fed:isRecordedIn ?source .

            ?source (fed:hasWriter|fed:hasSender) ?writer .

            BIND(?claimant != ?writer AS ?isDifferent)
            FILTER(?isDifferent = false)
        }
        ORDER BY ?source ?record
        LIMIT 3
    }
}
ORDER BY DESC(?isDifferent) ?source ?record

```

**Results:**

| record | source | claimant | writer | isDifferent |
| --- | --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/AR_Gideon_1 | https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/JacobGideon | true |
| https://w3id.org/federalist-paper-ontology/AR_Gideon_10 | https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/JacobGideon | true |
| https://w3id.org/federalist-paper-ontology/AR_Gideon_11 | https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/JacobGideon | true |
| https://w3id.org/federalist-paper-ontology/AR_Benson_1 | https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Hamilton | false |
| https://w3id.org/federalist-paper-ontology/AR_Benson_10 | https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Hamilton | false |
| https://w3id.org/federalist-paper-ontology/AR_Benson_11 | https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Hamilton | false |


## Competency Question Name

**Competency Question:** "9. Which claims were made or endorsed by the credited author themselves?"

**Bridged Datasets:** "record_endorsements.ttl, authorship_records.ttl, authorship_credits.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT ?record ?claimant ?endorsingPerson ?creditedPerson
WHERE {
    {
        SELECT DISTINCT ?record ?claimant ?creditedPerson
        WHERE {
            ?record fed:creditsPerson ?creditedPerson ;
                    fed:hasClaimant ?claimant .

            FILTER(?claimant = ?creditedPerson)
        }
        ORDER BY ?record ?creditedPerson
        LIMIT 3
    }
    UNION
    {
        SELECT DISTINCT ?record ?endorsingPerson ?creditedPerson
        WHERE {
            ?record fed:creditsPerson ?creditedPerson ;
                    fed:endorsedBy ?endorsingPerson .

            FILTER(?endorsingPerson = ?creditedPerson)
        }
        ORDER BY ?record ?creditedPerson
        LIMIT 3
    }
}
ORDER BY ?record ?creditedPerson
```

**Results:**

| record | claimant | endorsingPerson | creditedPerson |
| --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/AR_Benson_1 | https://w3id.org/federalist-paper-ontology/Hamilton |  | https://w3id.org/federalist-paper-ontology/Hamilton |
| https://w3id.org/federalist-paper-ontology/AR_Benson_11 | https://w3id.org/federalist-paper-ontology/Hamilton |  | https://w3id.org/federalist-paper-ontology/Hamilton |
| https://w3id.org/federalist-paper-ontology/AR_Benson_12 | https://w3id.org/federalist-paper-ontology/Hamilton |  | https://w3id.org/federalist-paper-ontology/Hamilton |
| https://w3id.org/federalist-paper-ontology/AR_Gideon_10 |  | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/Madison |
| https://w3id.org/federalist-paper-ontology/AR_Gideon_14 |  | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/Madison |
| https://w3id.org/federalist-paper-ontology/AR_Gideon_18 |  | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/Madison |


## Competency Question Name

**Competency Question:** "10. Which sources were copied or derived from other sources?"

**Bridged Datasets:** "sources.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT ?source ?originalSource
WHERE {
    ?source fed:isDirectlyBasedOn ?originalSource .
}
ORDER BY ?source
```

**Results:**

| source | originalSource |
| --- | --- |
| https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/MadisonCopy |
| https://w3id.org/federalist-paper-ontology/JCHamiltonEdition | https://w3id.org/federalist-paper-ontology/HopkinsLetter1847 |
| https://w3id.org/federalist-paper-ontology/PortFolioList | https://w3id.org/federalist-paper-ontology/HamiltonCopy |
| https://w3id.org/federalist-paper-ontology/TieboutEdition | https://w3id.org/federalist-paper-ontology/McLeanEdition |


## Competency Question Name

**Competency Question:** "11. Which sources are lost, and which still survive, and where?"

**Bridged Datasets:** "sources.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT ?source ?status ?location
WHERE {
    ?source fed:hasSourceStatus ?status ;
            fed:hasLocation ?location .
}
ORDER BY ?status ?source
```

**Results:**

| source | status | location |
| --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/JeffersonList | https://w3id.org/federalist-paper-ontology/Surviving | Library of Congress, Rare Book Room |
| https://w3id.org/federalist-paper-ontology/KentList | https://w3id.org/federalist-paper-ontology/Surviving | Columbia University Libraries |
| https://w3id.org/federalist-paper-ontology/MadisonCopy | https://w3id.org/federalist-paper-ontology/Surviving | Library of Congress |
| https://w3id.org/federalist-paper-ontology/WashingtonCopyList | https://w3id.org/federalist-paper-ontology/Surviving | National Archives |


## Competency Question Name

**Competency Question:** "12. Which authorship claims come from letters, and who sent each letter, to whom, and when?"

**Bridged Datasets:** "authorship_records.ttl, sources.ttl, letter_senders.ttl ,letter_recipients.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT
    ?record ?claimant ?letter ?sender ?recipient ?date
WHERE {
    ?record fed:isRecordedIn ?letter .
    ?letter a fed:Letter .

    OPTIONAL { ?record fed:hasClaimant ?claimant . }
    OPTIONAL { ?letter fed:hasSender ?sender . }
    OPTIONAL { ?letter fed:hasRecipient ?recipient . }
    OPTIONAL { ?letter fed:hasCreatedDate ?date . }
}
ORDER BY ?letter ?record
```

**Results:**

| record | claimant | letter | sender | recipient | date |
| --- | --- | --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/AR_MadisonLetter_1787 | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/MadisonToRandolph1787 | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/Randolph | 1787-12-02 |


## Competency Question Name

**Competency Question:** "13. Which claims come from statistical studies, and do they agree with the historical sources?"

**Bridged Datasets:** "essays.ttl, authorship_records.ttl, sources.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT ?essay ?studySource ?studyAuthor
                ?historicalSource ?historicalAuthor ?agrees
WHERE {
    ?studyRecord fed:isAboutEssay ?essay ;
                 fed:isRecordedIn ?studySource ;
                 fed:creditsPerson ?studyAuthor .

    ?studySource a fed:Study .

    ?historicalRecord fed:isAboutEssay ?essay ;
                      fed:isRecordedIn ?historicalSource ;
                      fed:creditsPerson ?historicalAuthor .

    VALUES ?historicalType {
        fed:AuthorshipList
        fed:Edition
        fed:Letter
    }

    ?historicalSource a ?historicalType .

    BIND(?studyAuthor = ?historicalAuthor AS ?agrees)

    ?essay fed:hasMcLeanNumber ?number .
}
ORDER BY ?number ?historicalSource
LIMIT 5
```

**Results:**

| essay | studySource | studyAuthor | historicalSource | historicalAuthor | agrees |
| --- | --- | --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay49 | https://w3id.org/federalist-paper-ontology/MostellerWallace1964 | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/BensonList | https://w3id.org/federalist-paper-ontology/Hamilton | false |
| https://w3id.org/federalist-paper-ontology/Essay49 | https://w3id.org/federalist-paper-ontology/MostellerWallace1964 | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/CorrectorList | https://w3id.org/federalist-paper-ontology/Madison | true |
| https://w3id.org/federalist-paper-ontology/Essay49 | https://w3id.org/federalist-paper-ontology/MostellerWallace1964 | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Madison | true |
| https://w3id.org/federalist-paper-ontology/Essay49 | https://w3id.org/federalist-paper-ontology/MostellerWallace1964 | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/JeffersonList | https://w3id.org/federalist-paper-ontology/Madison | true |
| https://w3id.org/federalist-paper-ontology/Essay49 | https://w3id.org/federalist-paper-ontology/MostellerWallace1964 | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/KentList | https://w3id.org/federalist-paper-ontology/Madison | true |


## Competency Question Name

**Competency Question:** "14. In which publications did essay E appear, when, and under what number? Where did it first appear?"

**Bridged Datasets:** "essays.ttl, apperances.ttl, apperance_essays.ttl, publications.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT
    ?essay ?publication ?date ?publicationNumber ?firstPublishedOn
WHERE {


    ?appearance fed:ofEssay ?essay ;
                fed:inPublication ?publication ;
                fed:hasDate ?date .

    OPTIONAL {
        ?appearance fed:hasPrintedNumber ?publicationNumber .
    }

    {
        SELECT ?essay (MIN(?appearanceDate) AS ?firstDate)
        WHERE {
            ?datedAppearance fed:ofEssay ?essay ;
                             fed:hasDate ?appearanceDate .
        }
        GROUP BY ?essay
    }

    ?firstAppearance fed:ofEssay ?essay ;
                     fed:hasDate ?firstDate ;
                     fed:inPublication ?firstPublishedOn .
}
ORDER BY ?essayNumber ?essay ?date ?publicationNumber

LIMIT 6
```

**Results:**

| essay | publication | date | publicationNumber | firstPublishedOn |
| --- | --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay1 | https://w3id.org/federalist-paper-ontology/IndependentJournal | 1787-10-27 | 1 | https://w3id.org/federalist-paper-ontology/IndependentJournal |
| https://w3id.org/federalist-paper-ontology/Essay1 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-03-22 | 1 | https://w3id.org/federalist-paper-ontology/IndependentJournal |
| https://w3id.org/federalist-paper-ontology/Essay10 | https://w3id.org/federalist-paper-ontology/DailyAdvertiser | 1787-11-22 | 10 | https://w3id.org/federalist-paper-ontology/DailyAdvertiser |
| https://w3id.org/federalist-paper-ontology/Essay10 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-03-22 | 10 | https://w3id.org/federalist-paper-ontology/DailyAdvertiser |
| https://w3id.org/federalist-paper-ontology/Essay11 | https://w3id.org/federalist-paper-ontology/IndependentJournal | 1787-11-24 | 11 | https://w3id.org/federalist-paper-ontology/IndependentJournal |
| https://w3id.org/federalist-paper-ontology/Essay11 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-03-22 | 11 | https://w3id.org/federalist-paper-ontology/IndependentJournal |


## Competency Question Name

**Competency Question:** "15. Which essays first appeared in a book rather than a newspaper? "

**Bridged Datasets:** "appearance_essays.ttl, appearances.ttl, publications.ttl, essays.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?essay ?essayNumber ?edition ?firstDate
WHERE {
    {
        SELECT ?essay (MIN(?date) AS ?firstDate)
        WHERE {
            ?appearance fed:ofEssay ?essay ;
                        fed:hasDate ?date .
        }
        GROUP BY ?essay
    }

    ?firstAppearance fed:ofEssay ?essay ;
                     fed:hasDate ?firstDate ;
                     fed:inPublication ?edition .

    ?edition a fed:Edition .

    OPTIONAL {
        ?essay fed:hasMcLeanNumber ?essayNumber .
    }

    FILTER NOT EXISTS {
        ?newspaperAppearance fed:ofEssay ?essay ;
                             fed:hasDate ?firstDate ;
                             fed:inPublication ?newspaper .

        ?newspaper a fed:Newspaper .
    }
}
ORDER BY ?essayNumber ?essay
```

**Results:**

| essay | essayNumber | edition | firstDate |
| --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay78 | 78 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-05-28 |
| https://w3id.org/federalist-paper-ontology/Essay79 | 79 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-05-28 |
| https://w3id.org/federalist-paper-ontology/Essay80 | 80 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-05-28 |
| https://w3id.org/federalist-paper-ontology/Essay81 | 81 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-05-28 |
| https://w3id.org/federalist-paper-ontology/Essay82 | 82 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-05-28 |
| https://w3id.org/federalist-paper-ontology/Essay83 | 83 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-05-28 |
| https://w3id.org/federalist-paper-ontology/Essay84 | 84 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-05-28 |
| https://w3id.org/federalist-paper-ontology/Essay85 | 85 | https://w3id.org/federalist-paper-ontology/McLeanEdition | 1788-05-28 |


## Competency Question Name

**Competency Question:** "16. What number does essay E have in the newspapers, and what number in the McLean edition?"

**Bridged Datasets:** "appearance_essays.ttl, appearances.ttl, publications.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?essay ?newspaperNumber ?mcLeanNumber
WHERE {
    VALUES ?essay {
        fed:Essay1
        fed:Essay8
    	fed:Essay10
        fed:Essay29
        fed:Essay30
        fed:Essay33
    }

    ?mcLeanAppearance fed:ofEssay ?essay ;
                     fed:inPublication fed:McLeanEdition ;
                     fed:hasPrintedNumber ?mcLeanNumber .

    ?newspaperAppearance fed:ofEssay ?essay ;
                         fed:inPublication ?newspaper ;
                         fed:hasPrintedNumber ?newspaperNumber .

    ?newspaper a fed:Newspaper .
}
ORDER BY ?mcLeanNumber ?newspaper ?newspaperNumber
```

**Results:**

| essay | newspaperNumber | mcLeanNumber |
| --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay1 | 1 | 1 |
| https://w3id.org/federalist-paper-ontology/Essay8 | 8 | 8 |
| https://w3id.org/federalist-paper-ontology/Essay10 | 10 | 10 |
| https://w3id.org/federalist-paper-ontology/Essay29 | 35 | 29 |
| https://w3id.org/federalist-paper-ontology/Essay30 | 29 | 30 |
| https://w3id.org/federalist-paper-ontology/Essay33 | 31 | 33 |


## Competency Question Name

**Competency Question:** "17. Which McLean essays were split from, or moved within, the newspaper series?"

**Bridged Datasets:** ""

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT ?essay ?newspaperNumber ?mcLeanNumber
WHERE {
    ?bookAppearance fed:ofEssay ?essay ;
                    fed:inPublication fed:McLeanEdition ;
                    fed:hasPrintedNumber ?mcLeanNumber .

    ?newsAppearance fed:ofEssay ?essay ;
                    fed:inPublication ?newspaper ;
                    fed:hasPrintedNumber ?newspaperNumber .

    ?newspaper a fed:Newspaper .

    FILTER(?newspaperNumber != ?mcLeanNumber)
}
ORDER BY ?mcLeanNumber
LIMIT 10
```

**Results:**

| essay | newspaperNumber | mcLeanNumber |
| --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay29 | 35 | 29 |
| https://w3id.org/federalist-paper-ontology/Essay30 | 29 | 30 |
| https://w3id.org/federalist-paper-ontology/Essay31 | 30 | 31 |
| https://w3id.org/federalist-paper-ontology/Essay32 | 31 | 32 |
| https://w3id.org/federalist-paper-ontology/Essay33 | 31 | 33 |
| https://w3id.org/federalist-paper-ontology/Essay34 | 32 | 34 |
| https://w3id.org/federalist-paper-ontology/Essay35 | 33 | 35 |
| https://w3id.org/federalist-paper-ontology/Essay36 | 34 | 36 |
| https://w3id.org/federalist-paper-ontology/Essay37 | 36 | 37 |
| https://w3id.org/federalist-paper-ontology/Essay38 | 37 | 38 |


## Competency Question Name

**Competency Question:** "18. Which editions revised essay E’s text, and who made or approved the revisions?"

**Bridged Datasets:** "revision_records.ttl, record_endorsements.ttl, revision_makers.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT ?record ?essay ?edition ?person ?endorsingPerson ?approved
WHERE {
    ?record a fed:RevisionRecord ;
            fed:inEdition ?edition ;
            fed:madeBy ?person .

    OPTIONAL {
        ?record fed:isAboutEssay ?essay .
    }

    OPTIONAL {
        ?record fed:endorsedBy ?endorsingPerson .
    }

    OPTIONAL {
        ?record fed:wasApproved ?approved .
    }
}
ORDER BY ?edition
```

**Results:**

| record | essay | edition | person | endorsingPerson | approved |
| --- | --- | --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/RR_Gideon_Madison |  | https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Madison |  |  |
| https://w3id.org/federalist-paper-ontology/RR_Hopkins_Dawson |  | https://w3id.org/federalist-paper-ontology/HopkinsEdition | https://w3id.org/federalist-paper-ontology/Coleman |  | false |
| https://w3id.org/federalist-paper-ontology/RR_Hopkins_JCH |  | https://w3id.org/federalist-paper-ontology/HopkinsEdition | https://w3id.org/federalist-paper-ontology/Wells | https://w3id.org/federalist-paper-ontology/Hamilton | true |
| https://w3id.org/federalist-paper-ontology/RR_McLean_Hamilton |  | https://w3id.org/federalist-paper-ontology/McLeanEdition | https://w3id.org/federalist-paper-ontology/Hamilton |  |  |


## Competency Question Name

**Competency Question:** "19. Which edition first named the author of each essay?"

**Bridged Datasets:** "authorship_records.ttl, authorship_credits.ttl, sources.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT ?edition ?author ?essay  ?earliestDate
WHERE {
    ?record fed:isRecordedIn ?edition ;
            fed:isAboutEssay ?essay ;
            fed:creditsPerson ?author .

    ?edition a fed:Edition .

    OPTIONAL {
        ?edition fed:hasEarliestDate ?earliestDate .
    }
}
ORDER BY ?edition ?essay ?author
```

**Results:**

| edition | author | essay | earliestDate |
| --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Essay1 | 1818-01-01 |
| https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Madison | https://w3id.org/federalist-paper-ontology/Essay10 | 1818-01-01 |
| https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Essay11 | 1818-01-01 |
| https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Essay12 | 1818-01-01 |
| https://w3id.org/federalist-paper-ontology/GideonEdition | https://w3id.org/federalist-paper-ontology/Hamilton | https://w3id.org/federalist-paper-ontology/Essay13 | 1818-01-01 |


## Competency Question Name

**Competency Question:** "20. Which essays discuss topic T, and who is credited with them?"

**Bridged Datasets:** "essays.ttl, essay_topics.ttl, authorship_records.ttl, authorship_credits.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT ?essay ?topic ?record ?creditedPerson
WHERE {
    VALUES ?topic { fed:HouseOfRepresentatives }

    ?essay fed:hasTopic ?topic .

    ?record fed:isAboutEssay ?essay ;
            fed:creditsPerson ?creditedPerson .

    ?essay fed:hasMcLeanNumber ?number .
}
ORDER BY ?number ?creditedPerson
LIMIT 5
```

**Results:**

| essay | topic | record | creditedPerson |
| --- | --- | --- | --- |
| https://w3id.org/federalist-paper-ontology/Essay52 | https://w3id.org/federalist-paper-ontology/HouseOfRepresentatives | https://w3id.org/federalist-paper-ontology/AR_Benson_52 | https://w3id.org/federalist-paper-ontology/Hamilton |
| https://w3id.org/federalist-paper-ontology/Essay52 | https://w3id.org/federalist-paper-ontology/HouseOfRepresentatives | https://w3id.org/federalist-paper-ontology/AR_Kent_52 | https://w3id.org/federalist-paper-ontology/Hamilton |
| https://w3id.org/federalist-paper-ontology/Essay52 | https://w3id.org/federalist-paper-ontology/HouseOfRepresentatives | https://w3id.org/federalist-paper-ontology/AR_PortFolio_52 | https://w3id.org/federalist-paper-ontology/Hamilton |
| https://w3id.org/federalist-paper-ontology/Essay52 | https://w3id.org/federalist-paper-ontology/HouseOfRepresentatives | https://w3id.org/federalist-paper-ontology/AR_WashCopy_52 | https://w3id.org/federalist-paper-ontology/Hamilton |
| https://w3id.org/federalist-paper-ontology/Essay52 | https://w3id.org/federalist-paper-ontology/HouseOfRepresentatives | https://w3id.org/federalist-paper-ontology/AR_Corrector_52 | https://w3id.org/federalist-paper-ontology/Madison |

