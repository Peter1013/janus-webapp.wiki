![Revature](https://github.com/pjw6193/caliber/blob/master/images/rev-brand.png) 

## Testing
In order to have the application scale, it is necessary that testing is implemented. Every ts file should have an associated .spec.ts file for testing the application. Currently there are many components, services, etc that have not been properly tested. If you are editing a feature you should ensure that when you are done there is sufficient test coverage.

## Jasmine/Karma Testing
Jasmine is a testing framework that allows us to write tests that are entirely separate from our project code that can be run to make sure that any new changes to the Angular code do not cause the tests to fail. Karma is another testing framework that allows us to automatically run all of the Jasmine tests that are created in the project. Utilizing both Karma and Jasmine allows us to have a ready-to-run test suite that can help future programmers.

Angular files and what was tested:  
    Components: how the methods affect the component's variables/properties  
    Services: do the services/http request return the expected value (use of jasmine spies)  
    Pipes: does the method give the expected output

## Jasmine/Protractor Testing

Protractor is an end-to-end test framework for Angular and AngularJS applications. Protractor runs tests against your application running in a real browser, interacting with it as a normal user would. Protractor was utilized to test the user experience making sure it fell in line with our user stories. Users should be able to navigate to trainer page, create a new trainer row, have all data filled properly represented properly.
Issues ranging from the duration of a page load, to the RGB values of any button can be tested utilizing Protractor.
Initial attempts were made to utilize Grunt in order to end-to-end testing, however time constraints made this unfeasible.

## Running Jasmine/Karma tests.
In order to run the tests all you need to do is run _ng test_ from the command line. In order to get the code coverage _ng test -cc_ and the code coverage can be found in an html file in the coverage folder. In order to run more focused testing be sure to attach the letter 'f' to the describe method in the spec.ts file for the test suite you want to focus on. From the default test suite you might want to keep the 'should create component' test as it will test your constructor, specifically if you have a parameterized constructor. Do not push any tests with the letters 'f' or 'x' to force or exclude any tests to your development branches. All Caliber testing dependencies are consolidated in the caliber.test.module.ts. Include all dependencies there and import the module into your test.spec.ts file an inject dependencies as needed.

## Running Jasmine/Protractor tests.
In order to run protractor tests,use the command _ng e2e_. A faster version of this requires the creation of two terminals. One will run _ng serve_, the other _ng e2e -s false_.

## Test Coverage
* caliber-nav.component.ts : 100%
* quality.component.ts :     86.67%
* locations.component.ts :   75%
* gambit-skill.service.ts :  100%
* caliber.component.ts :     100%
* question.filter.ts :       91.30%
* question.component.ts :    73.03%
* question.service.ts :      100%
<br/><br/><br/>
&copy; 2017 Revature. All rights reserved.