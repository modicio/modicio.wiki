> 🚑 **Deprecated, explicit Java mappings are no longer supported. Instead, a guide how to use the pure scala framework from java will follow.**

## Usage

Scala is to large parts compatible with Java, however, when it comes to sophisticated structures and usecases, there are still differences. Including the scala-sdk as a dependency to your Java project is a first step making it compile but not really interoperable to your Java code. Therefore, we included a full Java wrapper for all relevant modicio classes directly into the framework!

In consequence, you can choose if you want to use the Scala class (as documented) or the corressponding Java wrapper class freely and interoperably.

**For each Scala class such as ``TypeHandle`` there is a corresponding Java wrapper named ``TypeHandleJ``. The class ``TypeHandleJ`` forwards all methods of the ``TypeHandle``but adds a mapping with suffix "J" for each relevant method directly using Java types and return values.**


Please not the we provide no separate JavaDoc for the lightweight Java wrappers. To get information, please use the [modicio package documentation](https://modicio.github.io/modicio-docs/) generated from the ScalaDoc. Because all namings are symmetric with suffix "J", there should be no hinderance.

## Project Setup

The project setup for Java usage requires a build system to add the scala-sdk to the classpath, such as maven or gradle. **A gradle starter project is provided as a seperate repository [here](https://github.com/modicio/gradle-starter)**.

## Example

```Java
        /*
         * SETUP - ONLY ONCE PER APPLICATION CONTEXT
         */

        DefinitionVerifierJ definitionVerifierJ = new SimpleDefinitionVerifierJ();
        ModelVerifierJ modelVerifierJ = new SimpleModelVerifierJ();

        TypeFactoryJ typeFactoryJ = new TypeFactoryJ(definitionVerifierJ, modelVerifierJ);
        InstanceFactoryJ instanceFactoryJ = new InstanceFactoryJ(definitionVerifierJ, modelVerifierJ);

        RegistryJ registryJ = new SimpleMapRegistryJ(typeFactoryJ, instanceFactoryJ);

        typeFactoryJ.setRegistryJ(registryJ);
        instanceFactoryJ.setRegistryJ(registryJ);

        /*
         * EXAMPLE USE CASE
         */

        try {

            String myType = "Todo";
            TypeHandleJ  todoType = typeFactoryJ.newTypeJ(myType, Fragment.REFERENCE_IDENTITY(), false);

            CompletableFuture<Object> typeFuture = registryJ.setType(todoType);
            CompletableFuture<DeepInstanceJ> instanceFuture = instanceFactoryJ.newInstanceJ("Todo");

            Optional<DeepInstanceJ> savedInstanceOption = typeFuture.thenCompose(res -> instanceFuture).thenCompose(instance ->
                    registryJ.getJ(instance.instanceId())).get();

            if(savedInstanceOption.isPresent()) {
                DeepInstanceJ myTodo = savedInstanceOption.get();
                System.out.println("Hooray!! id: " + myTodo.getInstanceIdJ());
            }else{
                System.out.println("This did not work...");
            }

        } catch (InterruptedException | ExecutionException e) {
            throw new RuntimeException(e);
        }

```