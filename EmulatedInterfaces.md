# Emulated Interfaces
This feature enables the system composer to generate functionality that is based on different beans owned by probably different departments. With help of the implementation beans of those departments, they can implement their specific information flow. 

# How to create an Emulation
There are several possibilities to create an emulation.
## Manual within the configuration
```java
```

## With Annotations

## Programmatical
We have seen, that the structure can be established at startup time by spring. But in some cases, the calculation pipeline will probably depend on configuration data. In this case, it is not possible to set up the calculation pipeline during startup. Instead, you have to query your database and build the pipeline according to the configuration. 

For example, you run a company that compares offers of products of various suppliers you contracted. But the contracts are slightly different. One contractor provides a general discount on his products another supplier may give a discount if some yearly volume is reached. Other differences might be the way taxes are taken into account. One supplier announces prices with full taxes others provide the net price. Then the supplier may reside in different countries which again raises the need for different handling. To be able to compare the offers, you need to normalize the prices. This step enables the customer to make choices about the provided information. 

To implement such a process, the required calculation steps can be added dependent on configuration data. One can think about this schema as to build roads customer requests can run on. In this concrete example, you will have to do some preparation work, for example, to select the suppliers from which you will requests offers. Then there is a switch where the offers are collected independently from all selected suppliers. The individual supplier chains provide at the end normalized offers. The join then has simply combined the results. 

The advantage of this procedure, the system is not required to collect any configuration data while it is running. If contracts with suppliers change, you could build up the modified system and replace it with the existing one. Still, running requests will return, and then the old system can be disposed of. In the meantime, new requests can already use the updated system. 

### DaisyChainDispatcherFactory
The DaisyChainDispatcher is the Java InvocationHandler for the Java Proxy which is going to be created to implement the emulated interface. But the Dispatcher is not public usable. To function probably there are many dependencies. Therefore a clear workflow is required to set it up. The anchor point is the factory. During instantiation, the Spring ApplicationContext is required. 
```java
public DaisyChainDispatcherFactory(final ApplicationContext applicationContext);
```

Then the basic properties of the emulation have to be specified. At first, the interface to be emulated has to be specified. 
```java
public DaisyChainDispatcherFactory emulationInterface(final Class<?> anInterface);
```
Since the proxy is going to be specified programmatically there is no requirement for annotations at the emulated interface.

The next step is to define the implementations of the interface methods. Each method that will be called via the emulated interface is required to be specified this way. Methods for which no implementation is specified just return with a null return value. 
```java
public DaisyChainDispatcherFactory implementation(final MethodImplementation implementation);
```

Last but not least, the builder starts its work with the build method. The result is the required proxy implementing the emulated interface. 
```java
public <T> T build();
```

### MethodImplementation
For each emulated method within the emulated interface, an instance of this class is required. A list of BeanOperations may be assigned to implement the functionality. To provide a BeanOperation a builder is provided. The bean operation is immutable as the other objects, too. 
```java
public MethodImplementationBuilder MethodImplementation.builder();
```

With help of the builder, you can begin to provide the properties. At first, you can specify the method identifier. 
```java
public MethodImplementationBuilder  methodIdentifier(String methodIdentifier);
```
This way to select a method that is going to be implemented hinders to use of overloading. The method is selected only by its name, not by the parameter types. One could have used reflection Method objects, to identify the method. In this case, the use of the interface would have been much more complicated. For simplification, the method identifier was selected to identify the methods of the emulated interface. 

The next interface of the builder is the possibility to provide the bean operations. 
```java
public MethodImplementationBuilder  beanOperation (BeanOperation operation);
```
This operation may be called as often as many bean operations should reside on the calculation queue. Alternatively, you can provide a collection of 
bean operations with the call:
```java
public MethodImplementationBuilder  beanOperations (Collection<? extends BeanOperation> operations);
```

Last but not least, the builder starts its work with the build method. The result is the required method implementation. 
```java
public MethodImplementation  build();
```

### BeanOperation
BeanOperation is again an immutable class that is instantiated with help of a builder. The builder is provided as static method within the class. 
```java
public BeanOperationBuilder BeanOperation.builder();
```

