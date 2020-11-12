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

# Implementation classes
To implement the functionality required for the emulation you can provide implementation beans. The above diagram uses for example the beans BasePriceCalculator, EmployeeDiscountCalculator and VoucherDiscountCalculator. There are some rules to write implementations. For further information read the following page: [Implementations](Implementations)