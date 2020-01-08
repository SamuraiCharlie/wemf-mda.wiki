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

# How to use it
* Model your system using [WEMF](WEMFSyntax)
* [Run](GeneratingCode) the code generation tool

