# ***IMPORTANT: THIS IS A PROTOTYPE AND MAY DELETE FILES IN THE WORKSPACE!!!***

*DO NOT IMPORT ANY CODE INTO THE DEMO WORKSPACE THAT IS NOT BACKED UP TO VERSION CONTROL OR TO ANOTHER LOCATION*

## Initial setup

1. Start a runtime workspace
1. Create a new Java Project or import the provided sample (TODO add link in repository)
  * Once again, you should run the transformation on your existing code only if it is a copy and not the single original (in any case, you should use version control even if you don't play with this tool)!
1. Create a new UML model in the same project

## Migrate existing Java code to UML model

1. Open the created UML model
  * Since the Model Explorer shows the model only when the Papyrus editor is visible, you should move the editor from the central editor area to another part of the workbench (e.g. next to the Outline or Properties)
1. Right click on the root `Model` element in the Model Explorer and select `Start code synchronization`
  * The transformation will read the source directories in the project and create the package hierarchy and classes in the UML model.
  * If you start the synchronization on a non-empty model, then the parts that are not also in Java are **not** deleted (the transformation *ensures* that the Java source files are created or updated).