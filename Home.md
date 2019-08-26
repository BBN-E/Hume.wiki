### 1. Overview

Hume is BBN's Machine Reading system developed under DARPA World Modelers program.

### 2. Output format (JSON-LD)

Hume's JSON-LD output format is described in the following tables. This format is developed jointly with University of Arizona, so the format is similar to https://github.com/clulab/eidos/wiki/JSON-LD. However, there are a couple of differences that we highlight in bold font.

#### JSON-LD element

|Name|Property|Type|Description|
|---|---|---|---|
|<a id="Corpus">Corpus</a>|@type|"Corpus"|A corpus is typed.|
||documents|[<a href="#Document">Document</a>]|It has a list of documents|
||extractions|[<a href="#Extraction">Extraction</a>]|and a set of mixed extractions.|
|<a id="Document">Document</a>|@type|"Document"|A document is typed|
||@id|IRI|and provided an ID.|
||location|string|a human-interpretable indication of where the text was found,|
||dct|<a href="#C">DCT</a>|a document creation time,|
||sentences|[<a href="#Sentence">Sentence</a>]|and a list of sentences.|
|<a id="DCT">DCT</a>|@type|"DCT"|A document creation time is typed|
||@id|IRI|and provided an ID.|
||text|string|It has a text.|
||start|string|It starts (in ISO-8601 format)|
||end|string|and ends (in ISO-8601 format).|
|<a id="Sentence">Sentence</a>|@type|"Sentence"|A sentence is typed|
||@id|IRI|and provided an ID.|
||text|string|It has a text,|
|<a id="Extraction">Extraction</a>|||Please look at <a href="#Extractionsubclass">Extraction</a>|
|<a id="Grounding">Grounding</a>|@type|"Grounding"|A grounding is typed.|
||name|"bbn"||
||ontologyConcept|string|It has an ontology concept. A path like string in WM ontology|
||value|string|and a matching value.|
|<a id="Provenance">Provenance</a>|@type|"Provenance"|A "provenance" is typed.|
||document|{@id(<a href="#Document">Document</a>)}|It has a document ID referring to a Document,|
||documentCharPositions|[<a href="#Interval">Interval</a>]|a set of intervals for characters within the document,|
||sentence|{@id(<a href="#Sentence">Sentence</a>)}|a sentence ID referring to a Sentence,|
||sentenceWordPositions|[<a href="#Interval">Interval</a>]|and a set of intervals for words within the sentence.|
|<a id="Interval">Interval</a>|@type|"Interval"|An interval is typed.|
||start|integer|For sentenceWordPositions, this is an inclusive, 1-based index of the first word of the interval in the sentence. For documentCharPositions, it is an inclusive, 0-based index of the first character of the interval in the document|
||end|integer|For sentenceWordPositions, this is an inclusive, 1-based index of the last word of the interval in the sentence. For documentCharPositions, it is an inclusive, 0-based index of the last character of the interval in the document.|
|<a id="State">State</a>|@type|"State"|A state is typed.|
||type|string|See <a href="#StateType">details</a> below.| 
||text|string|a text,|
|<a id="Trigger">Trigger</a>|@type|"Trigger"|A trigger is typed.|
||text|string|It has a text for the event|
||provenance|[<a href="#Provenance">Provenance</a>]|and a set of provenance values.|
||head text|string|It has a text for the head word|
|<a id="Argument">Argument</a>|@type|"Argument"|An argument is typed.|
||type|string|It has a description of type from the table below,|
||value|{@id(<a href="#Extraction">Extraction</a>)}|and an ID referring to the extraction.|
|<a id="TimeInterval">TimeInterval</a>|@type|"TimeInterval"|A time interval is typed|
||start|string|It starts (in ISO-8601 format)|
||end|string|and ends (in ISO-8601 format).|
|<a id="TimeValueMention">TimeValueMention</a>|@type|"TimeValueMention"||
||text|string||
||provenance|[Provenance]||
|<a id="Count">Count</a>|@type|"Count"|A count is typed|
||@id|IRI|and provided with an ID.|
||value|double|It has a numeric value,|
||modifier|"NoModifier", "Approximate", "Min", or "Max"|a required modifier,|
||unit|"Absolute", "Daily", "Weekly", "Monthly", or "Percentage"|and a required unit.|

#### Argument role type table

|<a id="ExtractionType">Extraction type</a>|<a id="ExtractionSubtype">Extraction subtype</a>|**Argument role types**|*Argument role subtypes*|Notes|
|---|---|---|---|---|
|"concept"||||This is just something being there.|
||"entity"||||
||**"event"**||||
|||**"has_actor"**|||
||||**"has_active_actor"**||
||||**"has_affected_actor"**||
|||**"has_location"**|||
||||**"has_origin_location"**||
||||**"has_destination_location"**||
||||**"has_intermediate_location"**||
|||**"has_time"**|||
||||**"has_start_time"**||
||||**"has_end_time"**||
||||**"has_duration"**||
|||**"has_artifact"**|||
|"relation"|||Link between concepts|
||"causation"||This is a directed relation.|
|||"source"|This source may appear multiple times.|
|||"destination"|This destination may appear multiple times.|
||"precondition"||The "source" concept must have occurred/begun for the "destination" concept to happen. This is a directed relation.|
|||"source"|This source may appear multiple times.|
|||"destination"|This destination may appear multiple times.|
||"catalyst"||The "source" concept increases the intensity of the "destination" concept, but does not cause the "destination" concept. This is a directed relation.|
|||"source"|This source may appear multiple times.|
|||"destination"|This destination may appear multiple times.|
||"mitigation"||The "source" concept decreases the intensity of the "destination" concept, but does not cause the "destination" concept. This is a directed relation.|
|||"source"|This source may appear multiple times.|
|||"destination"|This destination may appear multiple times.|
||"prevention"||The "source" concept will stop or prevent the 'destination' concept. This is a directed relation.|
|||"source"|This source may appear multiple times.|
|||"destination"|This destination may appear multiple times.|
||**"temporallyPrecedes"**||The "source" concept occurs before the 'destination' concept. This is a directed relation.|
|||"source"|This source may appear multiple times.|
|||"destination"|This destination may appear multiple times.|
||**"unification"**||This is a directed relation.|
|||"group"|The argument must appear only once.|
|||"member"|The argument must appear only once.|
||**"coreference"**||This is a directed relation.|
|||**"anchor"**|The argument must appear only once.|
|||**"reference"**|The argument must appear only once.|

|<a id="StateType">State type</a>|<a id="ValueType">Value type</a>|Notes|
|---|---|---|
|polarity||Negative when it is explicitly indicated that the Event did not occur. All other Events are Positive.|
|modality||Asserted when the author or speaker makes reference to it as though it were a real occurrence. All other Events are Other.|
|genericity||Specific if it is a singular occurrence at a particular place and time, or a finite set of such occurrences. All other Events are Generic.|
|tense|||
|direction_of_change|||

#### <a id="Extractionsubclass">Extraction subclass table</a>

| Extraction type 	| Extraction subtype                                                                          	| hume type          	| Property      	| Type                                                                                        	| Description                      	|
|-----------------	|---------------------------------------------------------------------------------------------	|--------------------	|---------------	|---------------------------------------------------------------------------------------------	|----------------------------------	|
| "concept"       	| "entity"                                                                                    	| EntityMention      	| @type         	| "Extraction"                                                                                	|                                  	|
|                 	|                                                                                             	|                    	| @id           	| IRI                                                                                         	|                                  	|
|                 	|                                                                                             	|                    	| type          	| "concept"                                                                                   	|                                  	|
|                 	|                                                                                             	|                    	| subtype       	| "entity"                                                                                    	|                                  	|
|                 	|                                                                                             	|                    	| labels        	| ["Entity"]                                                                                  	|                                  	|
|                 	|                                                                                             	|                    	| text          	| string                                                                                      	|                                  	|
|                 	|                                                                                             	|                    	| counts        	| [<a href="#Count">Count</a>]                                                                                     	| Optional                         	|
|                 	|                                                                                             	|                    	| geoname_id    	| string                                                                                      	| Optional                         	|
|                 	|                                                                                             	|                    	| canonicalName 	| string                                                                                      	| Optional                         	|
|                 	|                                                                                             	|                    	| grounding     	| [<a href="#Grounding">Grounding</a>]                                                                                 	|                                  	|
|                 	|                                                                                             	|                    	| provenance    	| [<a href="#Provenance">Provenance</a>]                                                                                	|                                  	|
| "relation"      	| "coreference"                                                                               	| Entity             	| @type         	| "Extraction"                                                                                	|                                  	|
|                 	|                                                                                             	|                    	| @id           	| IRI                                                                                         	|                                  	|
|                 	|                                                                                             	|                    	| type          	| "relation"                                                                                  	|                                  	|
|                 	|                                                                                             	|                    	| subtype       	| "coreference"                                                                               	|                                  	|
|                 	|                                                                                             	|                    	| labels        	| ["DirectedRelation"]                                                                        	|                                  	|
|                 	|                                                                                             	|                    	| arguments     	| [<a href="#Argument">Argument</a>]                                                                                  	|                                  	|
| "concept"       	| "event"                                                                                     	| EventGroup         	| @type         	| "Extraction"                                                                                	|                                  	|
|                 	|                                                                                             	|                    	| @id           	| IRI                                                                                         	|                                  	|
|                 	|                                                                                             	|                    	| type          	| "concept"                                                                                   	|                                  	|
|                 	|                                                                                             	|                    	| subtype       	| "event"                                                                                     	|                                  	|
|                 	|                                                                                             	|                    	| labels        	| ["EventGroup"]                                                                              	|                                  	|
|                 	|                                                                                             	|                    	| grounding     	| [<a href="#Grounding">Grounding</a>]                                                                                 	| Hard-coded to event group node   	|
| "relation"      	| "unification"                                                                               	| EventGroupToEvent  	| @type         	| "Extraction"                                                                                	|                                  	|
|                 	|                                                                                             	|                    	| @id           	| IRI                                                                                         	|                                  	|
|                 	|                                                                                             	|                    	| type          	| "relation"                                                                                  	|                                  	|
|                 	|                                                                                             	|                    	| subtype       	| "unification"                                                                               	|                                  	|
|                 	|                                                                                             	|                    	| arguments     	| [<a href="#Argument">Argument</a>]                                                                                  	|                                  	|
| "relation"      	| "causation"\|\|<br>"precondition"\|\|<br>"prevention"\|\|<br>"catalyst"\|\|<br>"mitigation",\|\|<br>"temporallyPrecedes"  	| EventEventRelation 	| @type         	| "Extraction"                                                                                	|                                  	|
|                 	|                                                                                             	|                    	| @id           	| IRI                                                                                         	|                                  	|
|                 	|                                                                                             	|                    	| type          	| "relation"                                                                                  	|                                  	|
|                 	|                                                                                             	|                    	| subtype       	| "causation"\|\|<br>"precondition"\|\|<br>"prevention"\|\|<br>"catalyst"\|\|<br>"mitigation",\|\|<br>"temporallyPrecedes" 	|                                  	|
|                 	|                                                                                             	|                    	| labels        	| ["DirectedRelation"]                                                                        	|                                  	|
|                 	|                                                                                             	|                    	| arguments     	| [<a href="#Argument">Argument</a>]                                                                                  	|                                  	|
|                 	|                                                                                             	|                    	| provenance    	| [Provenance]                                                                                	|                                  	|
| "concept"       	| "entity"                                                                                    	| TimeValueMention   	| @type         	| "Extraction"                                                                                	|                                  	|
|                 	|                                                                                             	|                    	| @id           	| IRI                                                                                         	|                                  	|
|                 	|                                                                                             	|                    	| type          	| "concept"                                                                                   	|                                  	|
|                 	|                                                                                             	|                    	| subtype       	| "entity"                                                                                    	|                                  	|
|                 	|                                                                                             	|                    	| labels        	| ["Entity"]                                                                                  	|                                  	|
|                 	|                                                                                             	|                    	| canonicalName 	| string                                                                                      	|                                  	|
|                 	|                                                                                             	|                    	| grounding     	| [<a href="#Grounding">Grounding</a>]                                                                                 	| Hard-coded to "/wm/concept/time" 	|
|                 	|                                                                                             	|                    	| text          	| string                                                                                      	|                                  	|
|                 	|                                                                                             	|                    	| mentions      	| [<a href="#TimeValueMention">TimeValueMention</a>]                                                                          	|                                  	|
|                 	|                                                                                             	|                    	| timeInterval  	| [<a href="#TimeInterval">TimeInterval</a>]                                                                              	| Optional                         	|
| "concept"       	| "event"                                                                                     	| EventMention       	| @type         	| "Extraction"                                                                                	|                                  	|
|                 	|                                                                                             	|                    	| @id           	| IRI                                                                                         	|                                  	|
|                 	|                                                                                             	|                    	| type          	| "concept"                                                                                   	|                                  	|
|                 	|                                                                                             	|                    	| subtype       	| "event"                                                                                     	|                                  	|
|                 	|                                                                                             	|                    	| labels        	| ["Event"]                                                                                   	|                                  	|
|                 	|                                                                                             	|                    	| trigger       	| Trigger                                                                                     	|                                  	|
|                 	|                                                                                             	|                    	| provenance    	| [<a href="#Provenance">Provenance</a>]                                                                                	|                                  	|
|                 	|                                                                                             	|                    	| arguments     	| [<a href="#Argument">Argument</a>]                                                                                  	|                                  	|
|                 	|                                                                                             	|                    	| states        	| [<a href="#State">State</a>]                                                                                     	|                                  	|
|                 	|                                                                                             	|                    	| text          	| string                                                                                      	|                                  	|
|                 	|                                                                                             	|                    	| canonicalName 	| string,same as text                                                                         	|                                  	|
|                 	|                                                                                             	|                    	| grounding     	| [<a href="#Grounding">Grounding</a>]                                                                                 	|                                  	|
|                 	|                                                                                             	|                    	| head text     	| string or "NA"                                                                              	|                                  	|

This example shows a valid JSON-LD, generated by running Hume over the sentence "Hunger caused displacement in South Sudan in 2018."

```JSONLD
{
  "@context" : {
    "Argument" : "https://w3id.org/wm/cag/argument",
    "Corpus" : "https://w3id.org/wm/cag/corpus",
    "Dependency" : "https://w3id.org/wm/cag/dependency",
    "Document" : "https://w3id.org/wm/cag/document",
    "Extraction" : "https://w3id.org/wm/cag/extraction",
    "Interval" : "https://w3id.org/wm/cag/interval",
    "Modifier" : "https://w3id.org/wm/cag/modifier",
    "Provenance" : "https://w3id.org/wm/cag/provenance",
    "Sentence" : "https://w3id.org/wm/cag/sentence",
    "State" : "https://w3id.org/wm/cag/state",
    "Trigger" : "https://w3id.org/wm/cag/trigger",
    "Word" : "https://w3id.org/wm/cag/word"
  },
  "@type" : "Corpus",
  "documents" : [ {
    "@type" : "Document",
    "@id" : "_:Document_1",
    "title" : "Example Document",
    "sentences" : [ {
      "@type" : "Sentence",
      "@id" : "_:Sentence_1",
      "text" : "Hello, world!",
      "words" : [ {
        "@type" : "Word",
        "@id" : "_:Word_1",
        "text" : "Hello",
        "tag" : "UH",
        "entity" : "O",
        "startOffset": 0,
        "endOffset" : 5,
        "lemma" : "hello",
        "chunk" : "B-ADVP"
      }, {
        "@type" : "Word",
        "@id" : "_:Word_2",
        "text" : ",",
        "tag" : ",",
        "entity" : "O",
        "startOffset" : 5,
        "endOffset" : 6,
        "lemma" : ",",
        "chunk" : "O"
      }, {
        "@type" : "Word",
        "@id" : "_:Word_3",
        "text" : "world",
        "tag" : "NN",
        "entity" : "O",
        "startOffset" : 7,
        "endOffset" : 12,
        "lemma" : "world",
        "chunk" : "B-NP"
      }, {
        "@type" : "Word",
        "@id" : "_:Word_4",
        "text" : "!",
        "tag" : ".",
        "entity" : "O",
        "startOffset" : 12,
        "endOffset" : 13,
        "lemma" : "!",
        "chunk" : "O"
      } ],
      "dependencies" : [ {
        "@type" : "Dependency",
        "source" : {
          "@id" : "_:Word_3"
        },
        "destination" : {
          "@id" : "_:Word_1"
        },
        "relation" : "discourse"
      }, {
        "@type" : "Dependency",
        "source" : {
          "@id" : "_:Word_3"
        },
        "destination" : {
          "@id" : "_:Word_2"
        },
        "relation" : "punct"
      } ]
    } ]
  } ],
  "extractions" : [ {
    "@type" : "Extraction",
    "@id" : "_:Extraction_1",
    "type" : "concept",
    "subtype" : "entity",
    "labels" : [ "NounPhrase", "Entity" ],
    "text" : "world",
    "rule" : "simple-np",
    "canonicalName" : "world",
    "grounding" : [ {
      "@type" : "Grounding",
      "ontologyConcept" : "/entities/human/livelihood",
      "value" : 0.47524851930210044
    }, {
      "@type" : "Grounding",
      "ontologyConcept" : "/entities/human/financial/economic/economy",
      "value" : 0.4713680118187502
    } ],
    "provenance" : [ {
      "@type" : "Provenance",
      "document" : {
        "@id" : "_:Document_1"
      },
      "sentence" : {
        "@id" : "_:Sentence_1"
      },
      "positions" : {
        "@type" : "Interval",
        "start" : 3,
        "end" : 3
      }
    } ],
    "states" : [ {
      "@type" : "State",
      "type" : "INC",
      "text" : "Hello",
      "modifiers" : [ {
        "@type" : "Modifier",
        "text" : "world",
        "intercept" : 0.6154,
        "mu" : 1.034E-5,
        "sigma" : -0.001123
      } ]
    } ]
  }, {
    "@type" : "Extraction",
    "@id" : "_:Extraction_2",
    "type" : "relation",
    "subtype" : "causation",
    "labels" : [ "Causal", "DirectedRelation", "EntityLinker", "Event" ],
    "text" : "Hello",
    "rule" : "dueToSyntax1-Causal",
    "canonicalName" : "hello",
    "provenance" : [ {
      "@type" : "Provenance",
      "document" : {
        "@id" : "_:Document_1"
      },
      "sentence" : {
        "@id" : "_:Sentence_1"
      },
      "positions" : {
        "@type" : "Interval",
        "start" : 1,
        "end" : 1
      }
    } ],
    "trigger" : {
      "@type" : "Trigger",
      "text" : "world",
      "provenance" : [ {
        "@type" : "Provenance",
        "document" : {
          "@id" : "_:Document_1"
        },
        "sentence" : {
          "@id" : "_:Sentence_1"
        },
        "positions" : {
          "@type" : "Interval",
          "start" :3,
          "end" : 3
        }
      } ]
    },
    "arguments" : [ {
      "@type" : "Argument",
      "type" : "source",
      "value" : {
        "@id" : "_:Extraction_1"
      }
    }, {
      "@type" : "Argument",  
      "type" : "destination",
      "value" : {
        "@id" : "_:Extraction_3"
      }
    } ]
  }, {
    "@type" : "Extraction",
    "@id" : "_:Extraction_3",
    "type" : "relation",
    "subtype" : "correlation",
    "labels" : [ "Correlation", "UndirectedRelation", "EntityLinker", "Event" ],
    "text" : "world",
    "rule" : "dueToSyntax1-Causal",
    "canonicalName" : "world",
    "provenance" : [ {
      "@type" : "Provenance",
      "document" : {
        "@id" : "_:Document_1"
      },
      "sentence" : {
        "@id" : "_:Sentence_1"
      },
      "positions" : {
        "@type" : "Interval",
        "start" : 3,
        "end" : 3
      }
    } ],
    "trigger" : {
      "@type" : "Trigger",
      "text" : "Hello",
      "provenance" : [ {
        "@type" : "Provenance",
        "document" : {
          "@id" : "_:Document_1"
        },
        "sentence" : {
          "@id" : "_:Sentence_1"
        },
        "positions" : {
          "@type" : "Interval",
          "start" : 1,
          "end" : 1
        }
      } ]
    },
    "arguments" : [ {
      "@type" : "Argument",
      "type" : "argument",
      "value" : {
        "@id" : "_:Extraction_2"
      }
    }, {
      "@type" : "Argument",
      "type" : "argument",
      "value" : {
        "@id" : "_:Extraction_1"
      }
    } ]
  } ]
}
```