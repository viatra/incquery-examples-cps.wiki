# Simple batch M2M transformation

This is a pure Xtend implementation for the example transformation described in [CPS to Deployment Transformation](https://github.com/IncQueryLabs/incquery-examples-cps/wiki/CPS-to-Deployment-Transformation).

## How does it work
The basic concept of this batched transformation is to transform a CPS model to a complete deployment model. This solution doesn't support incremental transformation, only the whole model can be transformed, and it uses the following steps:
 * It receives a root element for a mapping model which connects a CPS model root and a Deployment model root. The initialization step is to clear all traces from the mapping model and to delete all deployment hosts, if there is any.
 * Iterates over every HostInstance in the CPS model using foreach and transoforms each of them to DeploymentHosts. In every iteration DeploymentApplications are also created from ApplicationInstances (see next step) and added to the hosts' containments which are allocated to the host being processed.
 * For every ApplicationInstance a DeploymentApplication is created. If the type refers to a StateMachine, a BehaviorDescription is also added for the ApplicationInstance (see next step)
 * When an ApplicationType refers to a StateMachine, a DeploymentBehavior is added to the DeploymentApplication. BehaviorStates and BehaviorTransitions are added to each behavior (in this order) according to the States and Transitions located in the corresponding StateMachine. 

## Handling of 1-to-n mappings

## Creation of triggers

## Class of the transformation and example