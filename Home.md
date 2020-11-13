# Application Protocol
The readme file contained the motivation for the implementation. This part contains the documentation on how to use it. 

This part is at work at the moment. Sorry for not being finished yet. 

# Emulated Interface
An emulated interface looks like the following:
```java
@Emulated
interface PriceCalculator {
	@Implementation(
			implementations = {
					BasePriceCalculator.class,
					EmployeeDiscountCalculator.class,
					VoucherDiscountCalculator.class
			})
    ApplicationProtocol<Money> price calculatePrice(Article article, ApplicationProtocol<Money> state);
}
```
It is an interface with no implementation in the system. 
A detailed description on how to emulate an interface look at the page: [Emulated Interfaces](EmulatedInterfaces)

The return value of the methods within the emulated interface must be of type Application Protocol. The intention of this framework is, that calculations can return more than the obvious result to satisfy the requirements of interwoven processes. This can only be accomplished with help of the application protocol. The be able to mention the original mentioned return type, the ApplicationProtocol is a schema. 

The next characteristic is, that the ApplicationProtocol is also an input parameter. This is necessary to be able to provide hidden information to the interwoven processes. 

The method may inspect the protocol and use information from it, it knows. Other information cannot be accessed, because you need to know the class to be able to extract this information (for better understanding, have a look at the page [ApplicationProtocol](ApplicationProtocol).

# Implementation classes
To implement the functionality required for the emulation you can provide implementation beans. The above diagram uses for example the beans BasePriceCalculator, EmployeeDiscountCalculator and VoucherDiscountCalculator. There are some rules to write implementations. For further information read the following page: [Implementations](Implementations)