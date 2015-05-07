#Partial batch M2M transformation

This page provides a summary for the partial batch transformation.

##Introduction

The partial batch transformation performs an initial, complete transformation for the model. Then, the changes of the source CyberPhysicalSystem model are traced and collected using a change monitor. Upon re-transforming the model, the transformation runs for only the changed parts of the model.

##How does it work

This transformation uses the Event-driven Virtual Machine (EVM) feature of EMF-IncQuery. Registrations of changes are triggered by an appearing or disappearing EMF-IncQuery pattern match. Based on the appearance, disappearance or update of a model element since the last transformation, actions are to be taken when the transformation is initiated again.

The EMF-IncQuery query definitions used for the transformation of the model elements are detailed below.

* *hostInstances*
 * finds all host instances who have host type assigned
 * used for transforming host instances to deployment hosts

* *appTypes*
 * returns all application types in the cyber physical system model
 * used for creating behaviors for deployment applications of certain types

* *appInstances*
 * finds all application instance which have application type
 * used for creating deployment applications

* *stateMachines*
 * gets the state machines assigned to any application type
 * used for creating behaviors of deployment applicaitons

* *states*
 * returns states that are part of a state machine
 * used for the creation of deployment behavior states

* *transitions*
 * gets all transitions that are outgoing transitions of a state
 * based on the matches of this pattern behavior transitions and triggers between them are created

##Handling of 1-to-n mappings
The 1-to-n mappings are handled within a separate method called `addTraceOneToN`. This is required for transforming state machines, states and transitions. Deletions occur, then the corresponding mappings are found using an IncQuery matcher, then removed by hand.
 
## Class of the transformation
The implementation of the transformation can be found in the following class:
`CPS2DeploymentPartialBatchTransformationEiq.xtend`, which is located in the `org.eclipse.incquery.examples.cps.xform.m2m.incr.aggr` package.

##Summary
This transformation has almost the same memory footprint as the batch IncQuery transformation. The first transformation time is about the same, however, the time needed to transform the changes in the initial model is half the time needed for the batch IncQuery.