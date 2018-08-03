# Syntax

The following example demonstrates the syntax of the WEMF language:
```
system Fastcars;

package com.gearsofcode.fastcars {

	class Client {
		name : EString;
		phone : EString;
		mail : EString;
		sendOffer(offer: EString);
	}
	
	class Car {
		used : EBoolean;
		year : EInt;
		model : EString;
		maker : EString;
		store : Store;
		price : EDouble;
		soldTo: Client;
		dateSold : EDate;
		
		sell(client: Client);
	}
	
	class Store {
		name:EString;
		phone:EString;
		
		addToInventory (car: Car);
		transfer(car: Car, to: Store);
		getSales(from : EDate, to : EDate):EDouble;
	}
}
```
### System name
The first element of a .wemf file must be the system name declaration. It is used, for example, to generate global elements such as `FastcarsConstants.java`.

### Package declaration
The second element of a .wemf file must be the package declaration. It basically defines the "root package" of your project. Although the WEMF-MDA may be used to generate code in any language, it was designed thinking of Java projects. So, not only the classes will have the corresponding package, but also file generation will follow the Java standards of creating a folder for each package (according to the dot notation).

### Class declaration
A class declaration must be made inside a package declaration. A class may declare attributes and operations.

An attribute declaration is in the form `attributeName : attributeType`.

An operation declaration is in the form of `operationName : (operationArgs) : returnType`. If the return type is `void`, it may be omitted.

### Attribute types
An attribute type may be one of the [EMF Java Language Types](http://download.eclipse.org/modeling/emf/emf/javadoc/2.9.0/org/eclipse/emf/ecore/package-summary.html#details), or a user declared class:
* EBoolean
* EByte
* EChar
* EDouble
* EFloat
* EInt
* ELong
* EShort
* EString
* EBooleanObject
* EByteObject
* ECharacterObject
* EDoubleObject
* EFloatObjectt
* EIntegerObject
* ELongObject
* EShortObject
* EByteArray
