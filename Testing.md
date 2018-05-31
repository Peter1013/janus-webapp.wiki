![Revature](https://github.com/pjw6193/caliber/blob/master/images/rev-brand.png) 

## Testing
In order to have the application scale, it is necessary that testing is implemented. Every ts file should have an associated .spec.ts file for testing the application. Currently there are many components, services, etc that have not been properly tested. If you are editing a feature you should ensure that when you are done there is sufficient test coverage.

## Jasmine/Karma Testing
Jasmine is a testing framework that allows us to write tests that are entirely separate from our project code that can be run to make sure that any new changes to the Angular code do not cause the tests to fail. Karma is another testing framework that allows us to automatically run all of the Jasmine tests that are created in the project. Utilizing both Karma and Jasmine allows us to have a ready-to-run test suite that can help future programmers. 

## Jasmine/Protractor Testing

Protractor is an end-to-end test framework for Angular and AngularJS applications. Protractor runs tests against your application running in a real browser, interacting with it as a normal user would. Protractor was utilized to test the user experience making sure it fell in line with our user stories. Users should be able to navigate to trainer page, create a new trainer row, have all data filled properly represented properly.
Issues ranging from the duration of a page load, to the RGB values of any button can be tested utilizing Protractor.
Initial attempts were made to utilize Grunt in order to end-to-end testing, however time constraints made this unfeasible.

## Running Jasmine tests.
In order to run the tests all you need to do is run _ng test_ from the command line.


<br/><br/><br/>
&copy; 2017 Revature. All rights reserved.