There are three types of mocks available:

 * _[[Normal mocks|Normal Mocks]]_ (or simply _mocks_) define the behavior for every method you expect to interact
   with. If you test interacts with any method other than what you have explicitly stated an
   exception will be thrown.

 * _[[Nice mocks|Nice Mocks]]_ work like the original object where if you don't specify a given action for a method
   it will perform as if the mock didn't exist (pass through to the original method).

 * _[[Partial mocks|Partial Mocks]]_ create a mock from an already existing object. This means you can add customer
   rules to an object that already contains some arbitrary state.