# Conversation: modelizing a general phenomenom through a domain ontology



## :Structure

The :Structure class is defined as follows:

```turtle
:Structure rdf:type owl:Class ;
    rdfs:comment "The rhetorical or organizational form of a turn (e.g., FormalEmail, IntroductionBodyConclusion)."@en .
```

This class represents how a Turn is organised. It captures the rhetorical or organizational shape of a communicative act, as opposed to what the turn says, which is the role of :Content, or the channel it travels through, which is the role of :Medium. It is a top-level class with no superclass, and it is not aligned with BFO, since it models a notion specific to the linguistic domain. A Structure is attached to a turn through the object property :hasStructure, whose domain is :Turn and whose range is :Structure. The :Turn class carries an existential restriction on this property (hasStructure some Structure), which means every turn must have at least one structure. The class is also declared disjoint from :Agent, :Content, :Role, :Medium, :SociolinguisticSetting and :Topic, so nothing can be both a Structure and one of those things.

Rather than creating subclasses, the ontology populates :Structure with named individuals, which act as a controlled vocabulary. :FormalEmail describes the organisation of a formal written message, :IntroductionBodyConclusion describes the classical three-part rhetorical organisation, and :NonVerbalBackchannel describes a minimal form, such as a nod or a short acknowledgement signal, which has almost no internal organisation but still counts as a turn.


## :Medium

The :Medium class is defined as follows:

```turtle
:Medium rdf:type owl:Class ;
    rdfs:comment "A physical channel or modality used to convey information (e.g., Speech, Text, Gesture)."@en .
```

This class represents the modality through which a turn is conveyed. Like :Structure, it is a top-level class that is not aligned with BFO and is disjoint from the other main classes. It is linked to turn through the property :hasMedium, with domain :Turn and range :Medium. The restriction on :Turn (hasMedium some Medium) is existential, so every turn must be conveyed through at least one medium. A turn cannot exist in the ontology without a physical or technical way to express it.

The class is populated with three example individuals. :SpokenVoice stands for the vocal-acoustic channel, :FacialGesture for a visual, non-verbal channel, and :EmailChannel for a written, digital channel. The Role class

## :Role

The :Role class is defined as follows:

```turtle
:Role rdf:type owl:Class ;
    owl:equivalentClass bfo:BFO_0000023 ;
    rdfs:comment "An active communicative function performed during a turn (e.g., Speaker, ActiveListener), aligned directly with BFO role."@en .
```

This class represents the communicative function an agent performs during a turn. It differs from the two previous classes because it is explicitly anchored in the upper ontology. It is declared equivalent to the BFO class role (BFO_0000023), meaning the two classes have exactly the same extension, not just that one is a subclass of the other. In BFO, a role is a realizable entity grounded in a social or situational context, which fits the idea of a function that is realised only while a turn is being performed.

Roles are connected to turns through :hasRole, with domain :Turn and range :Role. The restriction on :Turn here is a maximum cardinality (hasRole max 1 Role), so a role is optional but limited to one per turn. This means a single turn cannot be performed as both Speaker and ActiveListener at the same time. The role is attached to the turn rather than directly to the agent, and since a turn has exactly one participant, the role is implicitly that agent's role within that turn. This is what makes roles turn-bound, as stated in the ontology's description: the same agent can be a Speaker in one turn and an ActiveListener in the next. The class is populated with two individuals, :Speaker, the agent who holds the floor and produces the main communicative act, and :ActiveListener, the agent who receives the turn and signals attention, typically through short backchannel or non verbal turns.


## :Agent

The :Agent class is defined as follows:

```turtle
:Agent rdf:type owl:Class ;
    rdfs:subClassOf bfo:BFO_0000040 ;
    rdfs:comment "A material entity capable of participating in a conversation and producing turns."@en .
```

This class represents an entity that can participate in a conversation and produce turns. It is a subclass of the BFO class material entity (BFO_0000040), meaning that an Agent is understood as a material entity. Agents are linked to Conversations and Turns through :hasParticipant, which is a subproperty of the BFO relation "has participant". The class is intentionally general and does not specify a particular type of agent.

## :Participant

The :Participant class is defined as follows:

```turtle
:Participant rdf:type owl:Class ;
    owl:equivalentClass [
        owl:intersectionOf (
            :Agent
            [ rdf:type owl:Restriction ;
              owl:onProperty :participatesIn ;
              owl:someValuesFrom :Conversation
            ]
        ) ;
        rdf:type owl:Class
    ] .
```

This is a defined class: it represents any Agent that participates in at least one Conversation. The restriction is existential, so an Agent only needs to participate in one or more Conversations to be considered a Participant. This class therefore identifies the Agents that actually take part in a Conversation.

## :Conversation

The :Conversation class is defined as follows:

```turtle
:Conversation rdf:type owl:Class ;
    rdfs:subClassOf bfo:BFO_0000015 ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasTurn ;
          owl:minQualifiedCardinality "2"^^xsd:nonNegativeInteger ;
          owl:onClass :Turn
        ] ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasParticipant ;
          owl:minQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
          owl:onClass :Agent
        ] ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasSociolinguisticSetting ;
          owl:someValuesFrom :SociolinguisticSetting
        ] .
```

This class represents a communicative process made up of turns. It is a subclass of the BFO class process (BFO_0000015), since a conversation unfolds over time. A Conversation must have at least two distinct Turns, at least one Agent, and at least one SociolinguisticSetting. These are minimum restrictions, so a Conversation can contain more turns and participants, and can be associated with more than one setting.

## :Dialogue

The :Dialogue class is defined as follows:

```turtle
:Dialogue rdf:type owl:Class ;
    owl:equivalentClass [
        owl:intersectionOf (
            :Conversation
            [ rdf:type owl:Restriction ;
              owl:onProperty :hasParticipant ;
              owl:qualifiedCardinality "2"^^xsd:nonNegativeInteger ;
              owl:onClass :Agent
            ]
        ) ;
        rdf:type owl:Class
    ] .
```

This is a defined subclass of :Conversation. It represents a Conversation involving exactly two distinct Agents. It therefore inherits the general restrictions of :Conversation, including the requirement of at least two Turns and a SociolinguisticSetting.

## :SelfTalk

The :SelfTalk class is defined as follows:

```turtle
:SelfTalk rdf:type owl:Class ;
    owl:equivalentClass [
        owl:intersectionOf (
            :Conversation
            [ rdf:type owl:Restriction ;
              owl:onProperty :hasParticipant ;
              owl:qualifiedCardinality "1"^^xsd:nonNegativeInteger ;
              owl:onClass :Agent
            ]
        ) ;
        rdf:type owl:Class
    ] .
```

This is another defined subclass of :Conversation. It represents a Conversation involving exactly one Agent. As a Conversation, it must still contain at least two distinct Turns and have a SociolinguisticSetting.

## :Turn

The :Turn class is defined as follows:

```turtle
:Turn rdf:type owl:Class ;
    rdfs:subClassOf bfo:BFO_0000015 ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasParticipant ;
          owl:qualifiedCardinality "1"^^xsd:nonNegativeInteger ;
          owl:onClass :Agent
        ] ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasMedium ;
          owl:someValuesFrom :Medium
        ] ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasStructure ;
          owl:someValuesFrom :Structure
        ] ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasContent ;
          owl:someValuesFrom :Content
        ] ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasDurationInSeconds ;
          owl:qualifiedCardinality "1"^^xsd:nonNegativeInteger ;
          owl:onDataRange xsd:decimal
        ] ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasRole ;
          owl:maxQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
          owl:onClass :Role
        ] .
```

This class represents a single communicative contribution within a Conversation. Like :Conversation, it is a subclass of the BFO class process (BFO_0000015). Each Turn must have exactly one Agent, at least one Medium, one Structure, one Content, and exactly one duration value. It can also have at most one Role, which means that the role is optional. The properties describe who performs the turn, how it is conveyed, how it is organised, what it communicates, and how long it lasts.

## :SociolinguisticSetting

The :SociolinguisticSetting class is defined as follows:

```turtle
:SociolinguisticSetting rdf:type owl:Class ;
    rdfs:comment "The social context and pragmatic rules that participants follow during a conversation."@en .
```

This class represents the social context and pragmatic rules of a Conversation. It is linked to :Conversation through :hasSociolinguisticSetting. Every Conversation must have at least one setting. The ontology provides examples such as :FormalContext, :UnformalContext, :MathClass and :MariageCeremony.

## :Content

The :Content class is defined as follows:

```turtle
:Content rdf:type owl:Class ;
    rdfs:subClassOf bfo:BFO_0000031 ,
        [ rdf:type owl:Restriction ;
          owl:onProperty :hasTopic ;
          owl:minQualifiedCardinality "1"^^xsd:nonNegativeInteger ;
          owl:onClass :Topic
        ] .
```

This class represents the informational substance of a Turn: what is being communicated. It is a subclass of the BFO class generically dependent continuant (BFO_0000031). Each Content must be linked to at least one Topic through :hasTopic, but it can be linked to several topics.

## :Topic

The :Topic class is defined as follows:

```turtle
:Topic rdf:type owl:Class ;
    rdfs:comment "A subject or theme addressed within turn content."@en .
```

This class represents the subject or theme addressed by a Content. It is linked to :Content through :hasTopic. The ontology also defines :discussesTopic as a property connecting a Conversation to the Topics of its Turns' Content. This relation can be inferred through the property chain :hasTurn, :hasContent and :hasTopic. The example individuals are :CakeRecipe, :CatchingUp, :Politics and :Technology.