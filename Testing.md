![Revature](https://github.com/pjw6193/caliber/blob/master/images/rev-brand.png) 

## Testing
In order to have the application scale, it is necessary that testing is implemented. Every ts file should have an associated .spec.ts file for testing the application. Currently there are many components, services, etc that have not been properly tested. If you are editing a feature you should ensure that when you are done there is sufficient test coverage.

## Jasmine/Karma Testing
Jasmine is a testing framework that allows us to write tests that are entirely separate from our project code that can be run to make sure that any new changes to the Angular code do not cause the tests to fail. Karma is another testing framework that allows us to automatically run all of the Jasmine tests that are created in the project. Utilizing both Karma and Jasmine allows us to have a ready-to-run test suite that can help future programmers. 

## Running Jasmine tests.
In order to run the tests all you need to do is run _ng test_ from the command line.


<br/><br/><br/>
&copy; 2017 Revature. All rights reserved.