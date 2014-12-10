# Deployment change monitor

This component tracks changes in the deployment model and informs the code generator about the changes.

## How does it work
The implemetation relies on the IncQuery Event-driven Virtual Machine (EVM). There are rules defined for the Deployment, DeploymentHost, DeploymentApplication and DeploymentBehavior types using IncQuery patterns. These rules describe the connections and properties of model elements that are to be monitored, and the DeploymentChangeMonitor keeps track of these changes. This is done by separate registered jobs for appear, update and disappear events.

The monitor inside stores three sets separately for appeared, updated and disappeared DeploymentElements, and a boolean flag is the Deployment is changed.

The rules used for monitoring:
 * Deployment is changed iff
   * Lists of host changed OR
   * IP of a contained Host is changed
 * DeploymentHost is changed iff 
   * Its list of applications is changed OR
   * Its IP changed
 * DeploymentApplication is changed iff
   * Its ID changed OR
   * The current state of its DeploymentBehavior changed
 * DeploymentBehavior is changed iff
   * The list of its states changed OR
   * The list of its transitions changed OR
   * For any transition the list of triggered transitions are changed

## Usage
The implementation class for the monitor is the ```org.eclipse.incquery.examples.cps.xform.m2t.DeploymentChangeMonitor``` Java class. To use it, an IncQueryEngine and a Deployment needed. 
```
engine = IncQueryEngine.on(deployment);
monitor = new DeploymentChangeMonitor();
monitor.startMonitoring(deployment,engine);
```
To get the change detlas a DeploymentChangeDelta DTO is returned by the getDeltaSinceLastCheckpoint() method of the monitor.

To create a checkpoint in order to start collecting deltas to new empty collections the createCheckpoint() method can be used. This also returns a DeploymentChangeDelta containing all changes between the last two checkpoints.