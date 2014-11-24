#Simple Xtend and IncQuery M2M transformation

This page shall contain the documentation of the batch model transformation using Xtend and EMF-IncQuery.

## How does it work

The transformation can be separated into 2 distinct steps. Building the deployment model itself and, wherever required, setting the relationships of the model elements.

To build the model, the transformation walks through the CPS model in the following hierarchy:
* HostInstance
    * ApplicationInstance
        * StateMachine
             * State
             * Transition

The transformation is described by the following steps.

1. The first step is to iterate through each HostInstance and create the DeploymentHost representing it, set its IP address and add it to the Deployment model.
    1. For each ApplicationInstance inside the HostInstance a DeploymentInstance is created, its id is set to be the same as the ApplicationInstance's and is added to the proper DeploymentHost.
        1. If the ApplicationInstance's type has a StateMachine specified a DeploymentBehavior representing it is created,  its description is set and is added to the proper ApplicationInstance.
            1. For each State in the StateMachine a BehaviorState based on the original State is created, its description is set and is added to the proper DeploymentBehavior.
            2. For each State's each Transition a BehaviorTransition is created, its description is set and is added to both the proper DeploymentBehavior and as an outgoing transition of the BehaviorState. At this point using the Transition's target state, the BehaviorTransition's to reference can be set.
            3. The DeploymentBehavior's current state is set to the corresponding StateMachine's initial state.
2. At this point, the triggers are set as specified by the transformation. This is done via getting the Transition for each BehaviorTransition. If the Transition has a send action, the directly reachable hosts are checked for Transitions under the correct ApplicationType's StateMachine, and if any are found, their BehaviorTransition counterparts are added.

Each time a new element of the deployment model is created, the traceability model gets modified as required.

## Handling of 1-to-n mappings

Since the transformation is done via walking the CPS model hierarchy, the 1-to-n mappings are mostly created automatically. (Since each ApplicationInstance is checked whether it's type has a StateMachine...) The most important thing to consider is the nature of the traceability model. Since for example each State can have multiple corresponding BehaviorStates, when searching for a specific DeploymentApplication's BehaviorState using the traceability model, the correct one should be filtered.

## Creation of triggers

The creation of the triggers was mostly done leveraging the power of EMF-IncQuery.

The main pattern used is the one named "triggerPair". This pattern returns the BehaviorTransition for every Tansition with wait action corresponding to the specified Transition with send action.

The other important pattern is "communicatingAppInstances". This pattern searches for every ApplicationInstance pair allocated to hosts that can communicate (only directly) with each other.

## Class of the transformation
`CPS2DeploymentBatchTransformationEiq.xtend`