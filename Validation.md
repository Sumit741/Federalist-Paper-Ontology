# Validation

Result tables below are transcribed from the corresponding CSV files in `QueryResults/`. Ontology URIs in result tables are displayed using their local names (for example, Hamilton and Essay9); blank cells mean no value was recorded in the CSV.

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
| Essay9 | 9 | Hamilton | BensonList |
| Essay9 | 9 | Hamilton | CorrectorList |
| Essay9 | 9 | Hamilton | GideonEdition |
| Essay9 | 9 | Hamilton | JeffersonList |
| Essay9 | 9 | Hamilton | KentList |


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
| BensonList | Hamilton | Essay1 |
| CorrectorList | Hamilton | Essay1 |
| GideonEdition | Hamilton | Essay1 |
| JeffersonList | Hamilton | Essay1 |
| KentList | Hamilton | Essay1 |


## Competency Question Name

**Competency Question:** "3. Which essays are disputed, and whom does each source credit?"

**Bridged Datasets:** "authorship_records.ttl, authorship_credits.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT ?essay ?person1 ?source1 ?person2 ?source2
WHERE {
    ?record1 fed:isAboutEssay ?essay ;
             fed:creditsPerson ?person1 ;
             fed:isRecordedIn ?source1 .

    ?record2 fed:isAboutEssay ?essay ;
             fed:creditsPerson ?person2 ;
             fed:isRecordedIn ?source2 .

    FILTER(?source1 != ?source2)

    FILTER NOT EXISTS {
        ?otherRecord fed:isAboutEssay ?essay ;
                     fed:isRecordedIn ?source2 ;
                     fed:creditsPerson ?person1 .
    }
}
ORDER BY ?essay ?source1 ?source2 ?person1 ?person2
LIMIT 6
```

**Results:**

| essay | person1 | source1 | person2 | source2 |
| --- | --- | --- | --- | --- |
| Essay1 | Hamilton | BensonList | Jay | WashingtonCopyList |
| Essay1 | Hamilton | CorrectorList | Jay | WashingtonCopyList |
| Essay1 | Hamilton | GideonEdition | Jay | WashingtonCopyList |
| Essay1 | Hamilton | JeffersonList | Jay | WashingtonCopyList |
| Essay1 | Hamilton | KentList | Jay | WashingtonCopyList |
| Essay1 | Hamilton | PortFolioList | Jay | WashingtonCopyList |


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
| Essay2 | Jay | 8 |
| Essay3 | Jay | 8 |
| Essay4 | Jay | 8 |
| Essay5 | Jay | 8 |
| Essay6 | Hamilton | 8 |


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
| Essay18 | WashingtonCopyList | Hamilton, Jay, Madison |
| Essay19 | WashingtonCopyList | Hamilton, Jay, Madison |
| Essay20 | WashingtonCopyList | Hamilton, Jay, Madison |
| Essay18 | BensonList | Hamilton, Madison |
| Essay18 | KentList | Hamilton, Madison |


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
| BensonList | Madison | 17 |
| BensonList | Jay | 5 |
| BensonList | Hamilton | 66 |
| CorrectorList | Madison | 30 |
| CorrectorList | Jay | 4 |
| CorrectorList | Hamilton | 51 |


## Competency Question Name

**Competency Question:** "7. For a given claim, what source records it, what type of source is it, and when was it created?"

**Bridged Datasets:** "sources.ttl, authorship_records.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?record ?source ?sourceType
    ?sourceCreatedDate ?sourceEarliestDate ?sourceLatestDate
    ?sourcePublishedDate ?recordEarliestDate ?recordLatestDate
WHERE {
    VALUES ?record {
        fed:AR_Benson_51
        fed:AR_Kent_51
        fed:AR_MadisonLetter_1787
        fed:AR_Gideon_51
    }

    ?record a/rdfs:subClassOf* fed:AuthorshipRecord ;
            fed:isRecordedIn ?source .

    ?source a ?sourceType .
    ?sourceType rdfs:subClassOf* fed:Source .
    FILTER(?sourceType != fed:Source)

    OPTIONAL { ?source fed:hasCreatedDate ?sourceCreatedDate . }
    OPTIONAL { ?source fed:hasEarliestDate ?sourceEarliestDate . }
    OPTIONAL { ?source fed:hasLatestDate ?sourceLatestDate . }
    OPTIONAL { ?source fed:hasPublishedDate ?sourcePublishedDate . }
    OPTIONAL { ?record fed:hasEarliestDate ?recordEarliestDate . }
    OPTIONAL { ?record fed:hasLatestDate ?recordLatestDate . }
}
ORDER BY ?record ?source ?sourceType
```

**Results:**

| record | source | sourceType | sourceCreatedDate | sourceEarliestDate | sourceLatestDate | sourcePublishedDate | recordEarliestDate | recordLatestDate |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AR_Benson_51 | BensonList | AuthorshipList |  | 1804-01-01 | 1804-07-12 | 1817-03-25 |  |  |
| AR_Gideon_51 | GideonEdition | Edition |  | 1818-01-01 | 1818-12-31 |  |  |  |
| AR_Kent_51 | KentList | AuthorshipList |  |  | 1804-07-12 |  | 1800-01-01 | 1804-07-12 |
| AR_MadisonLetter_1787 | MadisonToRandolph1787 | Letter | 1787-12-02 |  |  |  |  |  |

These results were generated from the local `schema.ttl`, `sources.ttl`, and `authorship_records.ttl`. Dates on the source and dates on the claim record are shown separately. Publication dates and date-range bounds are not treated as exact creation dates. Blank cells mean the property is not recorded.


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
| AR_Gideon_1 | GideonEdition | Madison | JacobGideon | true |
| AR_Gideon_10 | GideonEdition | Madison | JacobGideon | true |
| AR_Gideon_11 | GideonEdition | Madison | JacobGideon | true |
| AR_Benson_1 | BensonList | Hamilton | Hamilton | false |
| AR_Benson_10 | BensonList | Hamilton | Hamilton | false |
| AR_Benson_11 | BensonList | Hamilton | Hamilton | false |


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
| AR_Benson_1 | Hamilton |  | Hamilton |
| AR_Benson_11 | Hamilton |  | Hamilton |
| AR_Benson_12 | Hamilton |  | Hamilton |
| AR_Gideon_10 |  | Madison | Madison |
| AR_Gideon_14 |  | Madison | Madison |
| AR_Gideon_18 |  | Madison | Madison |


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
| GideonEdition | MadisonCopy |
| JCHamiltonEdition | HopkinsLetter1847 |
| PortFolioList | HamiltonCopy |
| TieboutEdition | McLeanEdition |


## Competency Question Name

**Competency Question:** "11. Which sources are lost, and which still survive, and where?"

**Bridged Datasets:** "sources.ttl"

**SPARQL Query:**

```
PREFIX fed: <https://w3id.org/federalist-paper-ontology/>

SELECT DISTINCT ?source ?status ?location
WHERE {
    ?source fed:hasSourceStatus ?status .

    OPTIONAL {
        ?source fed:hasLocation ?location .
    }
}
ORDER BY ?status ?source
LIMIT 10
```

**Results:**

| source | status | location |
| --- | --- | --- |
| BensonList | Lost |  |
| HamiltonCopy | Lost |  |
| CorrectorList | Surviving |  |
| DawsonEdition | Surviving |  |
| GideonEdition | Surviving |  |
| HopkinsEdition | Surviving |  |
| JCHamiltonEdition | Surviving |  |
| JeffersonList | Surviving | Library of Congress, Rare Book Room |
| KentList | Surviving | Columbia University Libraries |
| MadisonCopy | Surviving | Library of Congress |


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
| AR_MadisonLetter_1787 | Madison | MadisonToRandolph1787 | Madison | Randolph | 1787-12-02 |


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
| Essay49 | MostellerWallace1964 | Madison | BensonList | Hamilton | false |
| Essay49 | MostellerWallace1964 | Madison | CorrectorList | Madison | true |
| Essay49 | MostellerWallace1964 | Madison | GideonEdition | Madison | true |
| Essay49 | MostellerWallace1964 | Madison | JeffersonList | Madison | true |
| Essay49 | MostellerWallace1964 | Madison | KentList | Madison | true |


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
| Essay1 | IndependentJournal | 1787-10-27 | 1 | IndependentJournal |
| Essay1 | McLeanEdition | 1788-03-22 | 1 | IndependentJournal |
| Essay10 | DailyAdvertiser | 1787-11-22 | 10 | DailyAdvertiser |
| Essay10 | McLeanEdition | 1788-03-22 | 10 | DailyAdvertiser |
| Essay11 | IndependentJournal | 1787-11-24 | 11 | IndependentJournal |
| Essay11 | McLeanEdition | 1788-03-22 | 11 | IndependentJournal |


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
| Essay78 | 78 | McLeanEdition | 1788-05-28 |
| Essay79 | 79 | McLeanEdition | 1788-05-28 |
| Essay80 | 80 | McLeanEdition | 1788-05-28 |
| Essay81 | 81 | McLeanEdition | 1788-05-28 |
| Essay82 | 82 | McLeanEdition | 1788-05-28 |
| Essay83 | 83 | McLeanEdition | 1788-05-28 |
| Essay84 | 84 | McLeanEdition | 1788-05-28 |
| Essay85 | 85 | McLeanEdition | 1788-05-28 |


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
| Essay1 | 1 | 1 |
| Essay8 | 8 | 8 |
| Essay10 | 10 | 10 |
| Essay29 | 35 | 29 |
| Essay30 | 29 | 30 |
| Essay33 | 31 | 33 |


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
| Essay29 | 35 | 29 |
| Essay30 | 29 | 30 |
| Essay31 | 30 | 31 |
| Essay32 | 31 | 32 |
| Essay33 | 31 | 33 |
| Essay34 | 32 | 34 |
| Essay35 | 33 | 35 |
| Essay36 | 34 | 36 |
| Essay37 | 36 | 37 |
| Essay38 | 37 | 38 |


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
| RR_Gideon_Madison |  | GideonEdition | Madison |  |  |
| RR_Hopkins_Dawson |  | HopkinsEdition | Coleman |  | false |
| RR_Hopkins_JCH |  | HopkinsEdition | Wells | Hamilton | true |
| RR_McLean_Hamilton |  | McLeanEdition | Hamilton |  |  |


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
| GideonEdition | Hamilton | Essay1 | 1818-01-01 |
| GideonEdition | Madison | Essay10 | 1818-01-01 |
| GideonEdition | Hamilton | Essay11 | 1818-01-01 |
| GideonEdition | Hamilton | Essay12 | 1818-01-01 |
| GideonEdition | Hamilton | Essay13 | 1818-01-01 |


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
| Essay52 | HouseOfRepresentatives | AR_Benson_52 | Hamilton |
| Essay52 | HouseOfRepresentatives | AR_Kent_52 | Hamilton |
| Essay52 | HouseOfRepresentatives | AR_PortFolio_52 | Hamilton |
| Essay52 | HouseOfRepresentatives | AR_WashCopy_52 | Hamilton |
| Essay52 | HouseOfRepresentatives | AR_Corrector_52 | Madison |

