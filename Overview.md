# Overview

Using pitcher involves the following work flow

1.  writing [Modules](modules), analogous to the [amd](http://requirejs.org/docs/whyamd.html) or [commonjs](http://wiki.commonjs.org/wiki/Modules/1.1) concepts by the same name.  Modules declare the classes or functions that should be used to create your object graph's singletons.  They can also include, or override (in certain circumstances) each other to compose or mock your various environments.

2.  declaring [providers](providers) inside of your Modules.  Providers simply describe the "global" singletons and services that Modules can construct, using a simple naming convention.

3.   executing the [code generator](codegen) to produce new code capable of instantiating all of your singletons and provide them their dependencies.

4.  instantiating your [object graph](runtime) from your generated code and retrieving all of your app's singletons.

Further details on the concepts can be found on the [Dependency Injection Wikipedia article](https://en.wikipedia.org/wiki/Dependency_injection).