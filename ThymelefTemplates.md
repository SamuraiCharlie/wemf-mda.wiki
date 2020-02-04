# Templates
WEMF-MDA templates are expected to be found at _src/main/resources/emft_. Subdirectories group templates into modules. Template files either have the _.emft_ or _.html_ extension. The _.emft_ files use Thymeleaf's [textual syntax](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#textual-syntax).

## Execution
**EMFTemplateProcessor** class is responsible for running the templates against the project model. Three variables are set into Thymeleaf's context:
* **model** is the whole EMF model, an instance of [EPackage](https://download.eclipse.org/modeling/emf/emf/javadoc/2.5.0/org/eclipse/emf/ecore/EPackage.html).
* **system** is the declared name of the project.
* **clazz** is the currently executing model, an instance of [EClassifier](https://download.eclipse.org/modeling/emf/emf/javadoc/2.5.0/org/eclipse/emf/ecore/EClassifier.html).

## Configuration
Because running every template against every class of the model is too limited, a WEMF-MDA template may contain extra configuration in the form of properties. These properties are declared as Thymeleaf comments. An example taken from _Entity.emft_ should clarify better:

```
/*[- */ fileNamePattern=%s.java /* -]*/
/*[- */ genfolder=java /* -]*/
/*[- */ subpackage=domain /* -]*/
/*[- */ appliesTo=Entity /* -]*/
```
Suppose this template is run against the _Product EClassifier_. These properties will tell the template processor that:
* the generated file name will be _Product.java_.
* the file will be saved at `src/main/java/%CLASS_PACKAGE%/domain`.
* this template will only be executed against classes marked with the `@Entity` annotation.

## Custom tags
WEMF-MDA extends Thymeleaf by declaring its own [dialect](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#extensibility). It uses the prefix **emft** and helps to perform many recurrent tasks when generating code.

For example, `[# emft:javaType="${attr}"/]` will invoke the class **JavaTypeTagProcessor** so that it can translate a EMFType into a proper Java type.

The **EMFTDialect** and the custom tags are found at the `com.gearsofcode.emft.thymeleaf` package.

