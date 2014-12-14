The EMF-IncQuery [Viewers Framework](https://wiki.eclipse.org/EMFIncQuery/UserDocumentation/IncQuery_Viewers) is applied to create custom views for the CPS demonstrator.

The views are defined using declarative pattern annotations which specify items and edges in a view. The view may be a graph visualization, but simple UI elements, such as lists or tree views are also supported by the technology. In the CPS demonstrator, we created views using the [Zest](https://www.eclipse.org/gef/zest/) Graph Visualization framework.

![Deployment model viewer](https://raw.githubusercontent.com/IncQueryLabs/incquery-examples-cps/master/models/org.eclipse.incquery.examples.cps.instances/deployment_viewer.png)

The definition of the views can be found in the `cps.queries` project in the `model/viewer` and `deployment/viewer` packages.

## Viewer example

