# VIATRA 3: A Reactive Model Transformation Platform (_Publication minipage_)

**Abstract.** Model-driven tools frequently rely on advanced technologies to support model queries, view maintenance, design rule validation, model transformations or design space exploration. Some of these
features are initiated explicitly by domain engineers (batch execution) while others are executed automatically when certain trigger events are detected (live execution). No matter how powerful the individual technologies are, their integration into a complex industrial modeling environment is difficult due to hidden interference and unspecified interaction between different features.
In this paper, we present a reactive, event-driven model transformation platform over EMF models, which captures tool features as model queries and transformations and provides a systematic and well-founded integration between a variety of such tool features. VIATRA 3 offers a family of internal DSLs (i.e. dedicated libraries) to specify advanced tool features built on top of existing languages like EMF-IncQuery and Xtend. Its main innovation is an execution scheme built on the reactive programming paradigm and supported by an event-driven virtual machine. To demonstrate the versatility of our approach, we describe a case study which combines various features of model-driven tools.

**Keywords:** event-driven transformation, virtual machine, reactive programming

**Submitted to:** ICMT 2015 (Exploratory paper)

## Case study metamodels
* [CPS metamodel](https://github.com/IncQueryLabs/incquery-examples-cps/tree/master/domains/org.eclipse.incquery.examples.cps.model)
* [Deployment metamodel](https://github.com/IncQueryLabs/incquery-examples-cps/tree/master/domains/org.eclipse.incquery.examples.cps.deployment)
* [Traceability metamodel](https://github.com/IncQueryLabs/incquery-examples-cps/tree/master/domains/org.eclipse.incquery.examples.cps.traceability)

## Batch transformations


## Event-driven transformations
* [Event-driven transformations with VIATRA3](https://github.com/IncQueryLabs/incquery-examples-cps/tree/master/transformations/org.eclipse.incquery.examples.cps.xform.m2m.incr.viatra)
 * [Transformation rule definitions](https://github.com/IncQueryLabs/incquery-examples-cps/blob/master/transformations/org.eclipse.incquery.examples.cps.xform.m2m.incr.viatra/src/org/eclipse/incquery/examples/cps/xform/m2m/incr/viatra/rules/RuleProvider.xtend) (by [Peter Lunk](https://github.com/lunkpeter))