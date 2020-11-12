# Implementations
This chapter describes how the implementation is done. 
# Possibilities for the implementation
## Spring Bean
A spring bean can be specified by the interface it implements (preferred way) or by the implementation class (e.g. if you did not provide an interface). The possibility to use spring beans enables the whole functionality of spring can be used to implement the bean. 

The advantage of using the interface of a bean is, that Spring weaves functionality to beans. Thus the Spring provided bean is not identical to the class provided by you, it is a subclass of it. 
## Another Emulated Interface
If the emulation is created during Spring startup, the application framework announces the bean by Spring. Therefore all these emulations are Spring beans. Providing the Emulated Interface as implementation therefore is clearly allowed. 

Another case is, that you can also dynamically create emulations. These emulations are not registered by themselves in the Spring context. These beans have to be managed by you. It is not possible to look them up by Spring. 

# What needs to be considered during implementation 
All implementations have to be reentrant. This implies that they should not use any class variables or static information. 

Since every emulated interface may be called in independent executions, class variables could raise conflicts. 