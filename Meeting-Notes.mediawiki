==6/19/2015==

===3 pm Testing results review===
Charles-content
mocks-placeholder
docker is in process
chris-mocks

charles-content done by Monday
Chris'mocks-ongoing-give shawn a structure to go off of for tomorrow so Shawn & Chelsea to start on 
Qingru-prototype & start mobile prototype tomorrow; get it done before monday
Shawn will probably start based on prototypes

Services to fetch data
Routes and controllers
We can do directives and controllers-they need endpoints
backend web stuff
start on user stories-

===11 am Prototype review===
*Confirm/explain change in scope that occurred as a result of conversation later on 6/18
**we cut out personal history and reminders
*Figure out age/identifying info
*People won't scroll-combine/make blocks
*We can't store anything until they submit; could store at the point of effectiveness-get rid of continue; once they click face it goes to next page
*next one should be a done button
*Can we get encryption done if we store user data?
**Vik will encrypt data by deadline; anything that will tie back to identify user
**No need for zip; average recovery time
*Add showing image of drug
*What drug is used for may have to be crowd sourced
**research API for what data can be displayed in "Used for"
**side effects-our database vs. fda
**Used for section in API is not parseable
*Perhaps add icons for pregnancy safety, etc., causes death, cancer, controlled substance
*Number of people with side effects
**Total # of side effects; full page with full side effects; take it a layer deeper if there are side effects
**Icon or something to show what data source is; crowd sourced vs. fda
*show source of data-disclaimer-subtle
*reactions/side effects need clear labeling
*don't like click and close; need to find material design element to expand/slide
*how are we going to populate test data?
*put interactivity at top (drug event)
*reviews instead
*indications are "used for"
*add "was this useful?" for review
*taking out tips (or make crowd sourced)
*insurance - company and plan-design figures out list display- look for api
*Users info gathered-age, zip, insurance plan and gender, email
*karma points tied to you
**your karma points are higher when you view it
*we need a disclaimer
*part of checklist is security
*due by 5 pm-playbook chores
*Pivotal Tracker-Iva will help Chelsea and Chris learn it
*Write-wiki page on procedural stuff to send out
*every time we do new feature-pull request
*Using github issues to report bugs? Yes

===Tech team, 10:30 am===
Identifying bottle necks and hard deadlines
we don't have a lot of bottlenecks
Help with documentation-plain text file
Need to document
What fields we are putting out from aPI
Front end devs design around this
Iva give sample around fda stuff we get
Write up ndc number
System to verify that it works
Get on github and edit it


Iva-samples of data
Vik-working on backend API so front end guys can go at it; consuming fda api
Svemir-automation add api testing bit and some real tests; not that much code in to test right now; moose-setting up docker container; figure out how to build/host
Dags-facilitating; AWS or Heroku-reading up

Solutions outstanding? There will be more added-might add one more thing to infrastructure; proper caching.  Add that layer not hard; focus on meat of it first

Other things we could be working on

setting up dredd thing to test blueprint api
load testing-missing in general; mentioned in playbook
never properly did

deadline on the playbook review

Need to document more stuff
-what needs to be tested?

feature stories on pivotal-bugs/issues should be publicly; features
bugs in github

How will we arrange submission?  What does cohen need to submit -
anyone not working should be testing
Sam-find out legal issues/ramifications ex: zip code personally identifiable
hipaa compliance

wednesday cut off-
task for cohen to show me how to do ebuy
cohen out thursday & friday
show rough thing monday-drug page, finalized prototype; 
angular fake data
three screens


=6/18/2015=

Reviewing chosen sketch
Winning sketch: Qingru

What would it take to pull this off?  Are there amendments?

Obtaining insurance info: crowd source info for insurance
percent covered by insurance
too many different insurers/plans
% of people covered
zoc doc contains simplified insurance plan list so we could refer to this

fda data for matches of symptoms

Drug info to display:
-Perscription or OTC
-Overview
-Uses
-Reviews-effectiveness-user generated
-side effects from API
-Interactivity
-Success rate
-there is info about what it is used to treat
-add three aspects to area that currently has reviews-effectiveness, side effects, insurance covered
-Discussion about lack of clarity on how stats are represented: Is this showing commonness of them
-List of what info is needed: Iva will review API and consult with Qingru regarding how these should be formatted
-Side effect data will be investigated (Dave says in this is in Adverse Events/reactions list)
-Is there a summary? yes
-Used for-not sure if we have this
-Whether prescription or OTC
-Alternatives-other drugs in same class
-what does side effect look like?
-overall summary with click for more details
-suggested usage-what is there?
qshen.web.dev.symplicity.com/fda
-Interactivity info; what does this look like-not just other meds-can be foods, etc.
-Reviews section; need to add karma to vote up/down
-Demographic info
-sign up to manage account-email, password
-issues with collecting user data b/c it needs to be encryption is an issue
-take out the reminder piece
-can we do username, zip and password and no email, age, gender, insurance co
-get demographic information when you write a review
-timeline for medication
-history of medication use
-List view of all of drugs-show notifications new notice for drug-fda warnings, recalls, effectiveness has changed more than 10%
-get away from ongoing health management
-do we do logins?
-give them a reward-we will customize their data to them if they put in age, etc.

Next steps/schedule:
-prototypes amended by 11 am
-Iva looks at data now and gives it to Qingru
-Write out task for prototype for interview
-Testing Script-Chris
-During lunch-prototype testing 11-12 testing, 4 people
-11-2 interviews/reviews
-2:00 review results in group
-Have something working by Monday and give it to users
-give them badges for highly covered for generics
