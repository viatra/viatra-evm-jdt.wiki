This page contains the specification of the synchronization between a Java project and a UML model.

### Java Project - UML Model

* The synchronization is established between a `Java Project` and a top-level `Model` object in the UML model.
* The `name` attribute of the model is the same as the name of the Java Project.

### Java Package - UML Package

* A `Java Package` in the project is mapped to a `Package` object in the UML model.
* In Java, only packages that contain leaf elements are represented in the DOM provided by JDT.
* In the UML model, the package hierarchy is represented completely, with all intermediate packages created separately even if they are empty.
* The `name` attribute of the Package is the same as the name of the Java Package.
* The `container` of the Package object is the same as:
  * the Package object synchronized with the Java Package that contains the Package
  * the Model object synchronized with the Java Project that contains the Package in case of the root Package

### Java Class - UML Class

* A `Java Class` in any package is mapped to a `Class` object in the UML model.
* The `name` attribute of the Class is the same as the name of the Java Class.
* The `container` of the Class object is the same as:
  * the Package object synchronized with the Java Package that contains the Class
  * the Class object synchronized with the Java Class that contains the Class in case of internal classes


### Java field - UML Association

* A `Java field` in any classifier is mapped to an `Association` object in the UML model.
* One end of the Association is a Property owned by the classifier object synchronized with the Java classifier that defines the field.
  * The `name` attribute of this property is the same as the name of the Java field
  * The `type` reference of this property refers to the target Type synchronized with the Java type that the field has as type
  * The `navigability` attribute of this end is set to true
* The other end is a Property owned by the Association object
  * The `name` attribute of this property is `<name>_opposite`, where `<name>` is the same as the name of the Java field
  * The `type` reference of this property refers to the container Type synchronized with the Java type that the defines the field
  * The `navigability` attribute of this end is set to false