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

See [[CPS-to-Deployment Unit Tests|CPS-to-Deployment-Unit-Tests]]