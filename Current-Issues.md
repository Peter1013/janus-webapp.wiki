## Global:
* Need consistent styling across the application
* Need consistent spacing from the navbar to dropdown on all pages
* The alerts seem a bit in-your-face, taking up too much screen space or persisting too long
* Implementation of charts should be more standard across all the components. Maybe a chart factory or something.
* Implement front end e2e testing with Grunt (e2e testing with Protractor does not work well with the Angular framework)

## Home:
* Clicking on bar-chart causes exceptions to arise, however they do not affect the data displayed.

## Manage Batch:

## Assess Batch: 
* Cannot add notes to new trainee. This can be fixed by creating a new note in the database if no existing note is found.
* Cannot add full-batch notes for each week.
* The transition after editing grades is not smooth (0’s flash for all trainees)
* Add "Flag Associate" feature

## Quality Audit:
* Constant ‘EXCEPTION: no QC batch note found. quality-feedback.component.ts:125 generating new note’ in the console
* Page has to be refreshed in order to type overall feedback after a status is selected
* Notes do not change when clicking the week tab; works only when clicking the name of the week.
* Selecting a face does not change to the color
* Week buttons need to be changed to orange

## Panel:
[Panel](https://github.com/1710-oct30-java/janus-webapp/wiki/Panel)

## Reports:
* PDF download improvements. Needs improvements in picture quality and image size.
* PDF for Charts + Feedback (second PDF button in reports toolbar) needs implementation (used in back-end).
* Some of the charts have inconsistent colors. Some have orange and blue others pink and blue. Original caliber had orange 
  and blue for most charts.
* Implement ngDestroy and unsubscribe toolbar subscriptions.
* How/when requests are sent should be looked at.
* Improve toolbar, make it responsive.
* Cumulative Scores occasionally throws 500s.
* Switching from a specified Trainee to All Trainees with Week All selected shows a 500 error, cannot get trainee with ID of 0 on batch-bar-overall-trainee.

## Settings:
* Dropdown will cause horizontal scrollbar to appear, because it extends the width of the page.
* Access to any endpoint must go through the url service which references environment.ts. This is used so we don't have to duplicate the endpoint and in order to create a single point of access. Zuul endpoint is declared in environment.ts and accessed through the url service.
* A user needs the ability to assign multiple buckets to specific skill type and also assign weights to this relationship. The structure is in place and merely needs to be implemented on both the client and server sides.
* Skill type does not allow bucket to be added to skill type.
* Skill type should not be allowed to be duplicated.

## Trainers:

## Locations:

## Categories:
