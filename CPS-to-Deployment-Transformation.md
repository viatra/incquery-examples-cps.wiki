# Specification

## Input

* Cyber Physical System model

## Output

* Deployment model
* Traceability model between the CPS and Deployment models

## Rules

1. **Host mapping:** All host instances in the CPS are transformed into deployment hosts.
  * The IP address of the host instance is copied to the deployment model.
  * *Traceability:* A trace is created between each host instance and related deployment host (`1-to-1`).
1. **Application mapping:** All application instances allocated to a host instances in the CPS are transformed into deployment applications.
  * The identifier of the application instance is copied to the deployment model.
  * *Traceability:* A trace is created between each application instance and related deployment application (`1-to-1`).
1. **State machine mapping:** All deployment applications will contain a deployment behavior transformed from the state machine of their application type.
  * The identifier of the state machine is copied to the description of the deployment behavior.
  * *Traceability:* A trace is created for each state machine and it refers to all deployment behaviors mapped from that state machine (`1-to-n`).
1. **State mapping:** Each state of state machines are transformed as behavior states into all deployment behaviors for the given state machine.
  * The identifier of the state is copied to the description of the behavior state.
  * *Traceability:* A trace is created for each state and it refers to all behavior states mapped from that state (`1-to-n`).
1. **Transition mapping:** Each transition of state machines are transformed as behavior transitions into all deployment behaviors for the given state machine.
  * The identifier of the transition is copied to the description of the behavior transition.
  * *Traceability:* A trace is created for each transition and it refers to all behavior transition mapped from that transition (`1-to-n`).
1. **Action mapping:** The actions of transitions are transformed into trigger references between behavior transitions.
  * A behavior transition `SBT` related to a CPS transition `STr` with action `sendSignal(appTypeId,signalId)` will trigger all behavior transitions `WBT` related to CPS transitions `WTr` with action `waitForSignal(signalId)`, if:
    * The identifier of the application type that contains the state machine of `WTr` is `appTypeId`.
    * The application instance related to the deployment application containing `SBT` is allocated to host instance `H1`.
    * The application instance related to the deployment application containing `WBT` is allocated to host instance `H2`.
    * `H1` can communicate with `H2` transitively:
      1. `H1` and `H2` may be the same
      1. `H2` is included in the set of values of `communicatesWith` in `H1`

# Testing

The `xform.m2m.tests` projects specifies a high number of test cases that are independent of transformation implementations and are created for allowing Test Driven Development of transformations based on the specification.

## Run the tests

Simply right-click on the `xform.m2m.tests` project and select `Run as... -> JUnit Plugin Test`.

## Test case structure

All specification related tests extend the `CPS2DepTest` class, which defines some extension fields:

```xtend
class CPS2DepTest {
	protected extension Logger logger = Logger.getLogger("cps.xform.CPS2DepTest")
	protected extension CPSTransformationWrapper xform
	protected extension CPSModelBuilderUtil modelBuilder
```

A simple test case is structured as follows:

```xtend
@Test
def hostIncremental() {
 val testId = "hostIncremental"
 info("START TEST: " + testId)
 
 // use model builder to create initial model
 val cps2dep = prepareEmptyModel(testId) 
 		
 // use transformation wrapper to initialize (e.g. create rules)
 cps2dep.initializeTransformation
 // use transformation wrapper to execute
 executeTransformation
 
 // modify model
 val instance = cps2dep.prepareHostInstance
 // re-execute transformation (incremental usually ignores this call)
 executeTransformation
 
 // check results
 cps2dep.assertHostMapping(instance)
	
 info("END TEST: " + testId)
}
```

## Test with existing input model

If you would like to test the transformation on your own input CPS model, take a look at the `specificInputModel` test case in `InstanceModelTest.xtend` in the `<cps>.xform.m2m.tests.integration` package.

```xtend
@Ignore
@Test
def specificInputModel(){
  val testId = "specificInputModel"
  info("START TEST: " + testId)
  
  val cpsUri = "file://my-cps-git-location/models/org.eclipse.incquery.examples.cps.instances/example.cyberphysicalsystem"
  
  val cps2dep = prepareCPSModel(cpsUri)
  		
  cps2dep.initializeTransformation
  executeTransformation

  info("END TEST: " + testId)
}
```

Just change the resource URI to a full file path, remove or comment out the `@Ignore` and run the tests.

## Generator performance

Performance of the [[Generator|Model-Generator]] can be tested with predefined scenarios. Scenarios define scalable `ICPSConstraints`. The output of the generator is depending on the input of the scenario (scale).

### LowSynch Scenario
| Scale | EObjects | EReferences | Generating Time (ms) |
|-------|----------|-------------|----------------------|
|   1   |   2401   |     4042    |          659         |
|   8   |   21193  |    35580    |          627         |
|   16  |   37638  |    62993    |          411         |
|   32  |   85406  |    143807   |          788         |
|   64  |  150915  |    253494   |         1152         |
|  128  |  340656  |    574093   |         2701         |
|  256  |  606887  |   1025244   |         5502         |
|  512  |  1253827 |   2122556   |         15044        |
|  1024 |  2434477 |   4157629   |         37956        |

### SimpleScaling Scenario
| Scale | EObjects | EReferences | Generating Time (ms) |
|-------|----------|-------------|----------------------|
|   1   |    680   |     1196    |           9          |
|   8   |   5481   |    10094    |          39          |
|   16  |   9609   |    17773    |          66          |
|   32  |   22151  |    40538    |          161         |
|   64  |   39227  |    72476    |          287         |
|  128  |   88698  |    163228   |         1772         |
|  256  |  158506  |    290397   |         1990         |
|  512  |  327234  |    600214   |         3459         |
|  1024 |  642467  |   1171992   |         11969        |

### Client-Server Scenario
| Scale | EObjects | EReferences | Generating Time (ms) |
|-------|----------|-------------|----------------------|
|   1   |    196   |     329     |           5          |
|   8   |    976   |     1679    |          10          |
|   16  |   1876   |     3239    |          17          |
|   32  |   3646   |     6299    |          32          |
|   64  |   7196   |    12439    |          62          |
|  128  |   14266  |    24659    |          151         |
|  256  |   28396  |    49079    |          348         |
|  512  |   56616  |    97839    |         1836         |
|  1024 |  113036  |    195319   |         3088         |

### Publish-Subscribe Scenario
| Scale | EObjects | EReferences | Generating Time (ms) |
|-------|----------|-------------|----------------------|
|   1   |    196   |     329     |           4          |
|   8   |    976   |     1679    |           9          |
|   16  |   1876   |     3239    |          15          |
|   32  |   3646   |     6299    |          27          |
|   64  |   7196   |    12439    |          61          |
|  128  |   14266  |    24659    |          140         |
|  256  |   28396  |    49079    |          323         |
|  512  |   56616  |    97839    |         1144         |
|  1024 |  113036  |    195319   |         4231         |