The following sections describe a number of SPIFe views and editors that can be combined (or omitted) depending on the needs of a particular planning application.

### The Timeline

One of the central components of the SPIFe framework is the timeline; which provides a traditional time-based representation of a plan. Activities appear as bars that vary in width according to when they are scheduled. Timeline rows are highly configurable and they can all be modified in a descriptor file for a given application.
All activities can be edited directly via drag-and-drop, and the timeline also provides several feature such as multiple selection, feedback during editing operations, and full support for multiple levels of Undo and Redo to allow users to freely explore multiple solutions. The goal of the SPIFe timeline is to capitalize on user familiarity with common visual editing paradigms where possible in order to remain approachable by non-experts.
Internal SPIFe constraint checkers as well as external systems can provide detailed temporal violations and have them displayed within the context of the timeline. Additional information such as violation culprits can be identified visually via activity borders. Tooltips can be enabled to show a configurable level of greater detail on violations or the activities themselves, as well as providing quick access to common fixes for temporal constraint violations or other schedule defects.

---
### The Table Editor

In addition to the timeline editor, SPIFe provides a tabular representation of the activities and groups in the plan. The Table Editor is useful for displaying a large number of activities, and is especially useful for plans that are sparsely populated (few events over long periods of time) where a timeline display would be mostly empty for a given time range. The Table Editor can be configured with columns representing each piece of activity metadata, including basic start time and duration information as well
as details of resource requirements or per-activity resource consumption predicts.
The majority of observed planning processes involve some form of plan integration so in order to facilitate this merging process, users can open as many plan fragments as needed and simply drag and drop or copy/paste from one editor to another. For more sophisticated merge operations that happen on a routine basis (such as integrating external partner inputs into a plan), automated merge and integrate capability can be developed.

---
### The Plan Advisor

One of the fundamental design principles of the SPIFe toolkit is that the user’s hand should not be forced by any integrated automated planning system. As a result, much of the feedback from the native constraint and resource engine as well as feedback from external systems is presented in a view called the Plan Advisor. The concept behind the Plan Advisor is that the human is in control of the plan, but he or she may selectively invoke help from automated systems.
In most cases feedback is presented to the user in realtime after each plan edit. If a violation is determined to be fixable, either by native code or an external engine, users are presented with a context menu containing common fixes. If more extensive reasoning or search is required, users can invoke the capabilities of external systems via ”Fix Violations” commands which are also invoked from the Advisor. In many cases violations are deemed acceptable, either due to a one-time exception, or more commonly an error or omission with the model or constraints themselves. In these cases, users can waive the violation and provide rationale. These waivers and rationale are persisted with plan data so an audit history is always preserved.

---
### Resource Modeling

SPIFe has the capability to display resource usage effects that are derived from the schedule and visualize resource modeling information of varying kinds from coarse approximations to extremely high resolution simulation data. It also supports a multitude of higher fidelity simulation engines to display things like power, geometry (e.g. position of sun relative to spacecraft), or data usage. The results of external modeling tools are transferred seamlessly to the SPIFe toolkit for display in the context of the planning session: alongside the timeline, in columns in the table editor, in fields in an inspector pane associated with each activity, and in the Plan Advisor if necessary. This allow users to immediately see the effect of plan changes within the same context and debug issues that potentially result from them.

---
### Activity Dictionary

The Activity Dictionary (also referred to as the eAD) is the basic method by which data is defined and manipulated in the SPIFe planning framework. The intent of the data modeling is to allow users to define metadata on data objects, as well as capture javascript formulas to define effects and constraints / requirements for any data element.

The definition of the eAD can be found in the gov.nasa.ensemble.dictionary plugin under /model/Dictionary.ecore. This model is effectively an extension of EMF's ecore meta-model. The fundamental modeled element in the Dictionary.ecore is the EActivityDef. This is an extension of EClass and adds some basic attributes like duration, description, category, as well as the more complex list of containment references such as effects (claimable, numeric, state, shared, etc) and requirements (numeric, state). The Dictionary.ecore is a metamodel which defines the types of things allowed by the model itself. Creating a model is akin to implementing the language provided and supplying a set of EActivityDef elements, each with a unique set of metadata to capture and persist data, as well as a set of effects and requirements that are processed in order to define the validity and/or impact of the activity on its environment. In other words, the Dictionary.ecore is NOT the actual model, but a metamodel that defines the things capable of being described by an Ensemble planning application natively without code changes / recompilation.

---
### The Europa Planner

The implementation of SPIFe was designed from the ground up with integration of external planning and scheduling systems in mind. While some capabilities exist natively within SPIFe, most domains that have been encountered utilize high fidelity simulation and automated planning engines. For that reason, we have adapted the Europa planner and wrapped it as a set of eclipse plugins to include with SPIFe as an out of the box alternative. The Europa plugins can be seen as a set of services that find temporal constraint violations, provide bounds for constrained move, and suggest strategies for resolving conflicts within the plan. However, integration with other external domain specific systems and high fidelity engines can be accomplished as well.