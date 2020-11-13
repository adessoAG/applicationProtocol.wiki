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

For example, you run a company that compares offers of products of various suppliers you contracted. But the contracts are slightly different. One contractor provides a general discount on his products another supplier may give a discount if some yearly volume is reached. Other differences might be the way taxes are taken into account. One supplier announces prices with full taxes others provide the net price. Then the supplier may reside in different countries which again raises the need of different handling. To be able to compare the offeres, you need to normalize the prices. This step enables the customer to make choices about the provided information. 

To implement such a process, the required calculation steps can be added dependent on configuration data. One can think about this schema as to build roads customer requests can run on. In this concrete example you will have  to do some preparation work, for example to select the suppliers from which you will requests offers. Than there is a switch where the offers are collected independently from all selected suppliers. The individual supplier chains provide at the end normalized offers. The join than has simply to combine the results. 

The advantage of this procedure, the system is not required to collect any configuration data while it is running. If contracts with suppliers change, you could build up the modified system and replace it with the existing one. Still running requests will return and then the old system can be disposed. In the meantime new requests can already use the updated system. 