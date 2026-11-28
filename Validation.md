# Validation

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |
| Result |

## Competency Question Name
**Competency Question:** "2. Whom does source S credit as the author of essay E?  "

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |
| Result |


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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |
| Result |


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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

## Competency Question Name
**Competency Question:** "15. Which essays first appeared in a book rather than a newspaper?  "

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |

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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |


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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |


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
| Header |
| :----: |
| Result |
| Result |
| Result |
| Result |x
| Result |


