# Release Notes for the EMDW-MC compiler

## 2015.04
First version of the project structure is completed on the [EMDW-MC](https://github.com/IncQueryLabs/EMDW-MC) github repository.

## 2015.05
Within the May drop the EMDW-MC project's main new features are the following:

* The EMDW model compiler now supports the generation of 
 * attributes and method declaration with simple types for Classes.
* EMDW-MC was extended with 
 * an initial runtime query execution framework ([EMDW-Runtime](https://github.com/IncQueryLabs/EMDW-runtime)) that support basic navigation and attribute accesses.
 * An initial version of integrated model transformation based on MWE2 to support both incremental and batch transformation steps.
* The EMF-IncQuery framework was extended with a new type resolver for the IncQuery pattern languge (iqpl) to support other pattern languages (for the possible extension for Alf).

## 2015.06
Within the June drop the EMDW-MC project's main new features are the following:

* Easier installation using a composite [update site](http://static.incquerylabs.com/projects/ericsson/milestones/latest/). 
* The EMDW model compiler now supports the generation of  
 * simple associations between Classes
 * constructors and destructors for Classes
* Finalized the Runtime query execution framework and provided comparison between the different pattern matching execution algorithms. 
* Provided the first initial specification of the Ralf (reduced Alf) language based on Xtext.

## 2015.07
Within the July drop the EMDW-MC project's main new features are the following:

* Easier installation using a composite [update site](http://static.incquerylabs.com/projects/ericsson/milestones/latest/)  for both the MC and ME projects 
* The EMDW model compiler now support “one-push of a button” code generation for easier testing.
* The EMDW model compiler now supports the generation of  
 * Signal (Class Event) attributes and simple generalization
* The rAlf (reduced Alf) syntax was extended with complex statements and operation invocations
* The EMDW-MC feature was extended with built in example projects available through the Eclipse example mechanism.
