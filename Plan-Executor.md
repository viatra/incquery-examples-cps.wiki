# Description
PlanExecutor is a simple workflow engine which is able to execute plans. The plan is separated by phases which consist of Operations. The other input of the PlanExecutor is one of the `Initializer` interface implementation. `Initializer` shall initialize the Fragment object and it is able to store extra information for phases and operations. During the execution operations working on the shared object, called fragment. The output of the process is the fragment.
![PlanExecutor](images/planexecutor.png)

# Basic Usage
First step is to creat custom implementations of `IPlan`, `IPhase`, `IOperation`, `Initializer` interfaces and create the `Fragment` type like in the followings.

**MyFragment**:
```xtend
class MyFragment {
	SecretStore secretStore = "";

	def addSecretInformation(String info) {
		secretStore.add(info);
	}

	def encryptStore() {
		secretStore.encrypt;
	}
	
	def print() {
		secretStore.print;
	}
}
```
**MyInitializer**:
```xtend
class MyInitializer implements Initializer<MyFragment> {
	
	override getInitialFragment() {
		return new MyFragment();
	}
	
}
```

**MyPlan**:
```xtend
class MyPlan implements IPlan<MyFragment> {
	
	List<IPhase<MyFragment>> phases = Lists.newArrayList;
	
	override addPhase(IPhase<MyFragment> phase) {
		phases.add(phase);
	}
	
	override getPhases() {
		return phases;
	}
	
}
```

**MyPhase**:
```xtend
class MyPhase implements IPhase<MyFragment>{
	
	override getOperations(MyFragment fragment) {
		Lists.newArrayList(
                   new AddSecretOperation(),
                   new EncryptStoreOperation(),
                );
	}
	
}
```

**AddSecretOperation**:
```xtend
class AddSecretOperation implements IOperation<MyFragment> {
	
	override execute(MyFragment fragment) {
		fragment.addSecretInformation("My Secret Information");	
		return true;
	}
	
}
```

**EncryptStoreOperation**:
```xtend
class EncryptStoreOperation implements IOperation<MyFragment> {
	
	override execute(MyFragment fragment) {
		fragment.encryptStore;	
		return true;
	}
	
}
```

***


Second step is to build plan and the initializer.
```xtend
class Example {
	def static void main(String[] args) {
		var MyPlan plan = new MyPlan;
		plan.addPhase(new MyPhase());
		plan.addPhase(new MyOtherPhase());

		var MyInitializer initializer = new MyInitializer;
	}
}
```

***

The last step is to instantiate correct `PlanExecutor` and call the `process` method.
```xtend
class Example {
	def static void main(String[] args) {
		var MyPlan plan = new MyPlan;
		plan.addPhase(new MyPhase());
		plan.addPhase(new MyOtherPhase());

		var MyInitializer initializer = new MyInitializer;

		var PlanExecutor<MyFragment, MyInitializer> planExecutor = new PlanExecutor();
		var output = planExecutor.process(plan, initializer);

		output.print;
	}
}
```
