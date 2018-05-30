## Testing

Protractor is an end-to-end test framework for Angular and AngularJS applications. Protractor runs tests against your application running in a real browser, interacting with it as a normal user would. Protractor was utilized to test the user experience making sure it fell in line with our user stories. Users should be able to navigate to trainer page, create a new trainer row, have all data filled properly represented properly.
Issues ranging from the duration of a page load, to the RGB values of any button can be tested utilizing Protractor.
Initial attempts were made to utilize Grunt in order to end-to-end testing, however time constraints made this unfeasible.

## Current Issues

An initial attempt was made to have end-to-end test coverage utilizing Grunt however, time constraints led to our testing team having to scrap that idea. This effort was made in order to facilitate testing with the Angular framework as testing with Protractor seems to break things.

If accessing any endpoints it is necessary to go through the url service referencing environment.ts. This is necessary in order to avoid having to duplicate endpoints and also to create one singular point of access. The Zuul endpoint is declared in environment.ts and is accessed through the url service.