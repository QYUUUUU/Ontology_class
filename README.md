# Conversation: modelizing a general phenomenom through a domain ontology



The :Structure class is defined as follows:

turtle
:Structure rdf:type owl:Class ;
    rdfs:comment "The rhetorical or organizational form of a turn (e.g., FormalEmail, IntroductionBodyConclusion)."@en .

This class represents how a Turn is organised. It captures the rhetorical or organizational shape of a communicative act, as opposed to what the turn says, which is the role of :Content, or the channel it travels through, which is the role of :Medium. It is a top-level class with no superclass, and it is not aligned with BFO, since it models a notion specific to the linguistic domain. A Structure is attached to a turn through the object property :hasStructure, whose domain is :Turn and whose range is :Structure. The :Turn class carries an existential restriction on this property (hasStructure some Structure), which means every turn must have at least one structure. The class is also declared disjoint from :Agent, :Content, :Role, :Medium, :SociolinguisticSetting and :Topic, so nothing can be both a Structure and one of those things.

Rather than creating subclasses, the ontology populates :Structure with named individuals, which act as a controlled vocabulary. :FormalEmail describes the organisation of a formal written message, :IntroductionBodyConclusion describes the classical three-part rhetorical organisation, and :NonVerbalBackchannel describes a minimal form, such as a nod or a short acknowledgement signal, which has almost no internal organisation but still counts as a turn.


The :Medium class is defined as follows:

turtle
:Medium rdf:type owl:Class ;
    rdfs:comment "A physical channel or modality used to convey information (e.g., Speech, Text, Gesture)."@en .

This class represents the modality through which a turn is conveyed. Like :Structure, it is a top-level class that is not aligned with BFO and is disjoint from the other main classes. It is linked to turn through the property :hasMedium, with domain :Turn and range :Medium. The restriction on :Turn (hasMedium some Medium) is existential, so every turn must be conveyed through at least one medium. A turn cannot exist in the ontology without a physical or technical way to express it.

The class is populated with three example individuals. :SpokenVoice stands for the vocal-acoustic channel, :FacialGesture for a visual, non-verbal channel, and :EmailChannel for a written, digital channel. The Role class

The :Role class is defined as follows:

turtle
:Role rdf:type owl:Class ;
    owl:equivalentClass bfo:BFO_0000023 ;
    rdfs:comment "An active communicative function performed during a turn (e.g., Speaker, ActiveListener), aligned directly with BFO role."@en .

This class represents the communicative function an agent performs during a turn. It differs from the two previous classes because it is explicitly anchored in the upper ontology. It is declared equivalent to the BFO class role (BFO_0000023), meaning the two classes have exactly the same extension, not just that one is a subclass of the other. In BFO, a role is a realizable entity grounded in a social or situational context, which fits the idea of a function that is realised only while a turn is being performed.

Roles are connected to turns through :hasRole, with domain :Turn and range :Role. The restriction on :Turn here is a maximum cardinality (hasRole max 1 Role), so a role is optional but limited to one per turn. This means a single turn cannot be performed as both Speaker and ActiveListener at the same time. The role is attached to the turn rather than directly to the agent, and since a turn has exactly one participant, the role is implicitly that agent's role within that turn. This is what makes roles turn-bound, as stated in the ontology's description: the same agent can be a Speaker in one turn and an ActiveListener in the next. The class is populated with two individuals, :Speaker, the agent who holds the floor and produces the main communicative act, and :ActiveListener, the agent who receives the turn and signals attention, typically through short backchannel or non verbal turns.
