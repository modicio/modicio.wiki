## Usage

Scala is to large parts compatible with Java, but when it comes to the standard library, there are some major differences. However, we tried to develop modicio as Java-friendly as possible. In consequence, you can use modicio directly in your Java project by just taking care of a few details.

## Project Setup

The project setup for Java usage requires a build system to add the scala-sdk to the classpath, such as maven or gradle. **A gradle starter project is provided as a separate repository [here](https://github.com/modicio/gradle-starter)**.

Make sure to include the Scala SDK of the current modicio version (build.gradle)

```
dependencies {
  
    implementation group: 'org.scala-lang', name: 'scala-library', version: '2.13.9'

}
```

## Framework Usage

With this setup in place, you can start using the Scala framework!

The only remaining problem is the coversion of Scala specific standard classes which are used:

* Future
* Option
* Seq
* Set
* Map

If modicio returns one of the before classes you may need to convert them to their Java counterpart, especially in case of Futures. Therefore, modicio provides the static ``J`` class with converter methods for each of the above mentioned classes.

* ``J.convert(Future) = java CompletableFuture`` (alias ``J.future()``is also provided)
* ``J.convert(Option) = java Optional``
* ``J.convert(Seq) = java List``
* ``J.convert(Set) = java Set``
* ``J.convert(Map) = java Map``

Those conversions are overloaded and also work vice versa. Just see the example below.

## Example

```Java
       
        /*
         * SETUP - ONLY ONCE PER APPLICATION CONTEXT
         */

        DefinitionVerifier definitionVerifier = new SimpleDefinitionVerifier();
        ModelVerifier modelVerifier = new SimpleModelVerifier();

        TypeFactory typeFactory = new TypeFactory(definitionVerifier, modelVerifier);
        InstanceFactory instanceFactory = new InstanceFactory(definitionVerifier, modelVerifier);

        Registry registry = new SimpleMapRegistry(typeFactory, instanceFactory);

        typeFactory.setRegistry(registry);
        instanceFactory.setRegistry(registry);

        try {

            CompletableFuture<TypeHandle> root = J.future(typeFactory.newType(
                    ModelElement.ROOT_NAME(),
                    ModelElement.REFERENCE_IDENTITY(),
                    true,
                    J.convert(Optional.of(TimeIdentity.create()))));
            CompletableFuture<Object> typeFuture = J.future(registry.setType(root.get(), false));
            typeFuture.get();

        } catch (InterruptedException | ExecutionException e) {
            throw new RuntimeException(e);
        }

        /*
         * EXAMPLE USE CASE
         */

        try {

            String myType = "Todo";
            CompletableFuture<TypeHandle> todoType = J.future(typeFactory.newType(myType, ModelElement.REFERENCE_IDENTITY(), false, Option.empty()));
            J.future(registry.setType(todoType.get(), false)).get();

            CompletableFuture<DeepInstance> instanceFuture = J.future(instanceFactory.newInstance("Todo"));

            Optional<DeepInstance> savedInstanceOption = J.convert(J.future(registry.get(instanceFuture.get().instanceId())).get());

            if(savedInstanceOption.isPresent()) {
                DeepInstance myTodo = savedInstanceOption.get();
                System.out.println("Hooray!! id: " + myTodo.getInstanceId());
            }else{
                System.out.println("This did not work...");
            }

        } catch (InterruptedException | ExecutionException e) {
            throw new RuntimeException(e);
        }


```