Welcome to the wemf-mda wiki!

In this wiki you'll find instructions on how to use WEMF-MDA to generate code and improve productivity.

# Motivation
This project is motivated by my experience using [AndroMDA](http://andromda.sourceforge.net). Even though AndroMDA is a great tool, I think that it is hard to extend. AndroMDA is based on UML and the XMI file format. Working with visual tools and XMI is not very practical when having multiple developers working simultaneously on the same project.

# How it works
WEMF-MDA is not based on UML, it is based on the [Eclipse Modeling Framework](https://www.eclipse.org/modeling/emf/).
WEMF-MDA defines a language called WEMF. This language is used to describe the model for a given project in text format. A compiler then transforms the text into an EMF model in memory. And this EMF model is passed to [Thymeleaf](https://www.thymeleaf.org/) templates to generate code.

Thymeleaf templates are grouped into directories that are called modules. There are currently five modules:
* [Angular](AngularModule)
* [Java](JavaModule)
* [Javax](JavaxModule)
* [React](ReactModule)
* [Spring](SpringModule) 

# Thymeleaf
Thymeleaf is a templating engine just like [JSP](https://docs.oracle.com/javaee/5/tutorial/doc/bnagx.html), except that it does not need a container to run. And because it is a part of Spring, you may find extensive documentation on its [website](https://www.thymeleaf.org/).

Thymeleaf templates are used to generate code. The most basic use of a template is to "run it" against every class of the model. For example, suppose you have a model file _myecommerce.wemf_ that declares a class named _Product_. When you run that class against the _Entity.emft_ template, it will generate a _Product.java_ file. And if you run this file against the _Reposity.emft_ template, it will produce the _ProductRepository.java_ file, and so on.


# How to use it
* Model your system using [WEMF](WEMFSyntax)
* [Run](GeneratingCode) the code generation tool

# How to customize it
* Edit the existing [templates](ThymelefTemplates) or create new ones

