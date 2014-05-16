The Activity Dictionary (also referred to as the eAD) is the basic method by which data is defined and manipulated in the SPIFe planning framework. The intent of the data modeling is to allow users to define metadata on data objects, as well as capture javascript formulas to define effects and constraints / requirements for any data element.

### The Metamodel
The definition of the Activity Dictionary can be found in the gov.nasa.ensemble.dictionary plugin under /model/Dictionary.ecore. This model is effectively an extension of EMF's ecore meta-model. The fundamental modeled element in the Dictionary.ecore is the EActivityDef. This is an extension of EClass and adds some basic attributes like duration, description, category, as well as the more complex list of containment references such as effects (claimable, numeric, state, shared, etc) and requirements (numeric, state). The Dictionary.ecore is a metamodel which defines the types of things allowed by the model itself. Creating a model is akin to implementing the language provided and supplying a set of EActivityDef elements, each with a unique set of metadata to capture and persist data, as well as a set of effects and requirements that are processed in order to define the validity and/or impact of the activity on its environment. In other words, the Dictionary.ecore is NOT the actual model, but a metamodel that defines the things capable of being described by an Ensemble planning application natively without code changes / recompilation.

>If you are not familiar with with modeling technologies, then you can think of a metamodel as a way of defining Java classes (that is, hierarchy relations, fields, method signatures, and so on).

----
###Implementing an Activity Dictionary (eAD)

Implementing a model using the Dictionary.ecore yields the meta-model for the plan itself. Thus, from the perspective of the Activity Dictionary, the Dictionary.ecore is a metamodel, but from the perspective of the plan, the Dictionary.ecore is a meta-meta-model. Regardless of the level of modeling, implementing an Activity Dictionary is highly domain specific. Defining WHAT EActivityDef elements are available and what their metadata / effects / requirements / constraints are is highly specified to the task that is being planned and scheduled for. This information is intended to be agnostic of the persistence mechanism used to store the data. Using EMF's ecore, the data can be modeled for use in any file file or database schema. Creating a model from the Dictionary.ecore is similar to creating a model based on EMF's ecore so it can be done using standard Eclipse EMF editors.

####ActivityDef
The main component of the activity dictionary is the ActivityDef object. It defines the metadata, resource effects and constraints in a static way. That means that for each ActivityDef defined, subsequent instantiation of those elements in the plan will statically contain the information defined. For example, a SLEEP Activity Definition will zero out all assigned crew member time resources for all scheduled instances of that activity definition in the plan.

Some of the most salient features of the activity definition are:

    **Parameters** - Either as a SimpleParameterType (int, double, boolean, etc) or ObjectParameterType (pointing to instances of ObjectDefs), they allow planners to specify the metadata of the activity
    **Requirements** - The activity specification of resource requirements to evaluate at runtime for potential violations
    **Effects** - The effect that the activity can have on resources (start and end effect)

####ObjectDef
The ObjectDef is a way to specify the additional objects in the planning scenario. CrewMembers are a great example in that they are complex objects that have time, claim and availability restrictions.

####Resource
Resources are defined as the environmental things we wish to track. They can either be in terms of discrete modes (StateResource) or numeric resources that have either a maximum capacity of one (IndividualResourceType) or a range of possible values (NumericResource).

####ContainerDef
The definition of the container metadata across OPTIMIS. Similar to ActivityDef, but simpler (no effects, requirements, etc)

----
###EPlan

All plan elements have a reference property called 'data' which holds onto any EMF object and makes it editable without the need for compilation. Note that this holds onto an EMF EClass and not necessarily an EActivityDef object. This allows for expanded association of Activities and the data that it can hold.