## September 2022
<details>
<summary> September minutes </summary>
### 22/09/2022 - Mentor Meeting (Ms Baror)

18:30 - Start of meeting

Advice:
* Speak slowly
* What about architectural decisions
* The database choices and why 
* Speak less about project management 
* Why is our system so user friendly - content of the fourth lecture

### 20/09/2022 - Mentor Meeting (Mr Walker)

17:30 - Start of meeting

Updates:
* Showing metrics on admin system
* Filtering explanation

Advice for demo:
* Do not add more once app is stable 
* What is the problem the app is solving

17:53 - End of meeting

### 15/09/2022

16:35 - Start of meeting

To do:
* Limited profiles
* Change bid range to specific price
* The notifications are being fixed

* Can maybe use pinpoint for sentiment analysis
* We will start working on scripts next week

16:49 - end of meeting

### 15/09/2022 - Mentor Meeting (AWS)

Informing them of when we demo - 29 Sept 11:00, will send demo link

Updates:
* We redesigned the database
* Pull down to refresh is being implemented
* Showing admin system - specifically metrics

Feedback:
* Try to zero the chart - have 0 axis visible

### 13/09/2022 - Mentor Meeting (Mr Walker)

11:30 - Start of meeting

* Looking to have MVP by Sunday 
* Meeting with Mrs Baror 22 September
* Richard working on admin system
* Redesigned our database
* Showing our app metrics

11:43 - End of meeting

### 07/09/2022 - Mentor Meeting (Ms Baror)

17:40 - Start of meeting

Demo advice:
* Tell them why we made a certain decision
* Could do some text summarization and sentiment analysis
* Good goal for demo 4 is visualization on admin system

Richard gave metric ideas and Ms Baror liked it

18:06 - end of meeting

### 06/09/2022 - Mentor Meeting (Mr Walker)

11:30 - Start of meeting

Updates:
* We have an activity stream that works
* Profile photo can be uploaded
* Showing payment system and explaining conversation with Mrs Baror - she suggested a mock payment system

Going forward:
* Admin system
* Linking
* Sentiment analysis

Questions from our side:
* What are they interested in: what it does or HOW it does it? 
Combo of both. Explain the need of the system and then explain 
* Show unique pieces of functionality without duplicating functionality
* Consider showing the lifecycle of a bid 

11:50 - end of meeting

### 01/09/2022 - Mentor Meeting (AWS)

13:30 - Start of meeting

09/01 Start of meeting 13:30

* Payment gateway issues to be discussed with Ms Baror 

Notifications:
* Able to make queries with lambda to appsync
* Wondering about our implementation 

* AWS pinpoints for user metrics
* Sacrifice storage for efficiency 
* Can talk to someone about Cognito so that Richard is well-prepared for the demo

13:44 end of meeting 
</details>
## August 2022
### 30/08/2022 - Mentor Meeting (Mr Walker)

11:30 - Start of meeting

Meeting with Mrs Baror:
* Had to do in-app payments
* Sentiment analysis on chat app
* More statistics

For the demo: should we mention the issues? 
* Demo in way that flaws aren’t exposed. Only mention is asked 
* Frame it in the most positive way

11:41 - End of meeting

### 24/08/2022 - Mentor Meeting (Ms Baror)

17:41 - Start of meeting

* Explaining highlights of our app

Wow-factor in mind:
* Create a system to score the advert based on certain criteria

Admin system - what does it do?
* reviewing adverts
* reviewing bids
* reviewing reviews

Sentiment analysis:
* Natural language processing. 
* Text summarisation/classification
* Being able to see from the admin side
* Admin should also use messages people are sending (could be useful)

Tips for demoing:
* Keep away from too specific words
* Explain WHY

See again in two weeks, explaining system more lively

18:11 end of meeting

### 23/08/2022 - Mentor Meeting (Mr Walker)

11:30 - Start of meeting
* Telling him where we are
* Meeting with Ms Baror tomorrow
* Speaking about subsystems should be explained
* Discussing wow factor

11:40 - End of meeting

### 16/08/2022 - Mentor Meeting (Mr Walker)

11:30 - Start of meeting

Where can we improve:
* No specific area necessarily to need improvement
* Git contributions do not look bad, try to be as consistent as possible

* Talking about automatic login and social sign in

* Demo 4 will be online

Deployment:
* Just be able to access online
* Have a distribution means set up where the APK can be downloaded, create a website for that. 
* Maybe check on github pages - free static website

### 11/08/2022 - Mentor Meeting (AWS)

13:30 - Start of meeting

* Matthew not joining today
* Meeting with James next week 14:00-15:00
* Potentially reinhardt or matthew flying up for demo day
* How will admin work? Separate page on application 
* Discussing final wow factors

13:42 - end of meeting 

### 08/08/2022

11:00 - Start of meeting
* Notifications UI, consumer Profile
* Michael busy with notifications backend. Scoring adverts
* Cara is fixing appBar UI, quotes PDF
* Richard got force refresh to work. Need a way to hide the facebook and google client secrets, then will finish social sign in. try start doing admins backend
* Will find something for Alex this week
* Leaving hashing for now

11:11 - End of meeting

### 04/08/2022

13:30 - Start of meeting

Testing:
* Locally call lambda functions for testing
* Codepipeline is an option

UI:
* A flow for quotes
* Make a bid + upload a quote at your leisure

Approved ideas:
* Scoring for an advert
* Auto flagging for admin system, auto-cleaning 

Other ideas:
* Image recognition, might be too expensive 

### 03/08/2022 - Mentor meeting (Arne)

16:30 - Start of meeting

Wow-factor: 
* Admin system - flagging
* Something that happens without human intervention 
* Other idea: scoring system for an advert. Quantitative scoring for quality
* What happens if there are a lot of adverts - explaining filtering
* Wow factor should just round app off

* Some recommendations could be displayed, through historical data
* Quantitative scoring for the quality
* On admin side, might be too much work. Auto cleaning, as a self-management element
* Try to keep it simple but attributive to current functionality

UI: 
* Make widgets more rich, make rounding more slight


## July 2022
### 30/07/2022

14:00 - Start of meeting

* Filtering for tradesman - UI and backend
* Hashing
* Refactoring
* Sign in with google/facebook
* Wow factor to be discussed

14:20 - End of meeting

### 28/07/2022 - Mentor Meeting (AWS)

13:30 - Start of meeting 

Chat app:
* Demo of what we have
* Discussion of archiving in future

Rating:
* Showed UI
* Backend to be implemented

* Future profile ideas discussed
* showed location

* Logging in with Google will be done
* Apple ID sign in should be removed
* Look into special icons that cannot be cut off

Database:
* encrypting user detail, maybe chat encryption as well
* no plaintext in database

13:50 - End of meeting

### 27/07/2022 

19:15 - Start of meeting

* Final bugs identified and fixed
* Final UI issues identified and fixed
* Integration tests

23:00 - End of meeting

### 26/07/2022 - Mentor Meeting (Mr Walker)

12:00 - Start of meeting

* Demo of what we currently have
* Recommended to implement in-app chat functionality
* Think about how re-bidding works
* Review system

For Demo 3:
* Also show backend and what is impressive there
* Show integration testing
* Explain what each person did on an individual basis

Goals for Demo 4:
* Wow factor - locations, special loaders for UI etc
* Redux pattern explained in-depth

Documentation questions:
* Installation manual
* Deployment model

### 23/07/2022 

09:30 - Start of meeting

Filtering:
* Fixing the UI
* Implementing logic

* editing/deleting logic should be connected next
* loading icons and error messages
* think about how we will close the entire job off
* Lists in GraphQL explained among backend team

Quotes:
* materials
* labour
* misc
* link to website ?

09:55 - End of meeting

### 18/07/2022 - Mentor Meeting (Mr Schreuder)

16:30 - Start of meeting

* We confirmed that there is not currently an issue we need help with
* Discussion of how far we think we are
* Looking at Project Board
* Confirmed we will be able to demo from main branch. Look at version bumping
* Deployment will count in our favour. Further discussion about what exaclty deployment entails. Important to be able to demo from a phone.
* Cloudformation counts as part of infrastructure as code

16:58 - End of meeting

### 14/07/2022 - Mentor Meeting (AWS)

13:30 - Start of meeting

What should be editable in profile:
* Name
* Number
* Email will not be editable

Other:
* Push notifications
* Filtering will be worked on next 

13:39 - End of meeting

### 06/07/2022

21:00 - Start of meeting

* Richard figured out Google API for location searching
* Week plan is to start implementing notifications
* Figure out push notifications, and notification overlay for UI
* Reconfigure sign-up for different users 

21:12 - End of meeting

## June 2022
### 30/06/2022

13:26 - Start of meeting

* No AWS mentor meeting for today
* Secrets Manager
* Add to the project board
* Discussed use cases for next week

13:46 - End of meeting

### 27/06/2022

19:30 - Start of meeting

* Google Fonts will be used
* Google API for Location
* Some UI clarification
* A Loading Screen must be made

19:47 - End of meeting

### 23/06/2022 - Mentor Meeting (AWS)

13:29 - Start of meeting

* UI Assistance scheduled for next week
* Sign in with Google options
* Naming conventions - "consumer" = "client" and "tradesman" = "contractor"

13:39 - End of meeting

### 19/06/2022 

18:00 - Start of meeting

* Showed newest UI
* There was issues with Cloudformation that was fixed

For the next week:
* Geolocation and User Profiles
* Popups
* Further UI additions like a navbar

18:25 - End of meeting

### 15/06/2022 - Mentor Meeting (AWS)

11:30 - Start of meeting
* Demo Tips for the future
* Discussed architecture
* SRS Document 
* Frontend - a focus on UX this demo
* Went through use cases for the demo

11:55 - End of meeting

### 13/06/2022 - Mentor Meeting (Mr Walker)

10:00 - Start of meeting
Discussions of architectural diagrams:
* Made technology neutral
* Make communications a bit clearer - add descriptions
* Discussed technology and reasons for technology

### 12/06/2022
18:00 - Start of meeting

Meetings:
* 10:30 Monday with Mr Walker to discuss architecture
* Monday, Richard and Michael will meet with AWS Mentors to discuss database

This week:
* Rewrite lambda functions 
* Setup Cognito
* Sign in with Google/Apple/Facebook
* Place a bid UI
* Add fonts
* Navigation

Possible use cases discussed for Demo 3.

18:13 - End of meeting
### 09/06/2022 - Mentor Meeting (AWS)
14:30 - Start of meeting

Bids:
* Consider not downloading quotes, but displaying info in app
* Change bid names

Git:
* Management might be discussed
* Explaining what went wrong with pull request

SRS Document will be sent when done 

Michael and Richard will meet with Reinhardt on Monday to discuss database again.

14:55 - End of meeting
### 08/06/2022 - Mentor Meeting (Mr Walker)
10:00 - Start of meeting
* App demo shown
* Clarification given on architecture for SRS
* Clarification given on service contracts
* Additional ideas given for future demos

10:16 - End of meeting

### 07/06/2022
17:00 - Start of meeting
Current issues:
* Login OTP
* Async

Current use cases:
* Viewing a bid
* Creating a bid
* Shortlist a bid
* Accept a bid
* Viewing jobs as a tradesman

17:15 - End of meeting
### 06/06/2022 
16:30 - Start of meeting
Database:
* Richard explained the NoSQL Database and how it works
* Members were shown how to create items in the database

API:
* Michael demonstrated API calls
* Frontend will interact with store and models

17:00 - End of meeting

### 05/06/2022
20:30 - Start of meeting
* Database will be explained to all members on 06/06/2022
Deadlines:
* Code by Wednesday
* Thursday to clean everything up and add comments to explain
SRS Document:
* Charlotte: User stories and User characteristics
* Cara: Use cases
* Michael: FR and architectural structure
* Richard: Class diagrams
* Alex: Code deployment
* Service contracts need to be figured out


### 02/06/2022 - Mentor Meeting (AWS)
13:30 - Start of meeting
* Lambda
* Will not have to verify cell numbers, only emails at this point
* Do not make S3 buckets public
* AWS Lambda recommended for Code Deployment
* Permissions will be altered
* APK over AppBundle, but maybe both. 
* Use Chrome Emulator for now
* Help with cloud formation error

14:10 - End of meeting 

### 01/06/2022
19:00 - Start of meeting
Setting of deadlines for Demo 3

19:14 - End of meeting

## May 2022
### 26/05/2022 - Mentor Meeting (AWS)

### 25/05/2022
22:00 - Start of meeting
Database:
* Richard and Michael had meeting with AWS mentors about database. 
* Access patterns identified for NoSQL database.

UI:
* Working on popups next

22:43 - End of meeting

### 25/05/2022 - Mentor Meeting (Mr Walker)
12:00 - Start of meeting
* Use cases discussed - will be shown in next meeting.
* Class diagram feedback: include frontend and backend
* AWS code pipeline to github code pipeline issues. Email sent to all relevant parties by Alexander.

12:25 - End of meeting

### 22/05/2022
20:10 - Start of meeting

Updates:
* Login/signup library will be created
* Shared widgets are being worked on
* Database is being altered to reflect newest schema

20:20 - End of meeting

### 20/05/2022
19:00 - Start of meeting

Updates:
* Cara and Charlotte are looking into shared widgets
* Alexander is busy with code pipeline
* Richard and Michael have set up AWS Cognito

Add to SRS doc

19:20 - End of meeting

### 17/05/2022
19:13 - Start of meeting

Designs:
* Add email address to tradesman bids
* Showed current designs

Current research:
* Richard for Cognito
* Alexander on pipeline

19:23 - End of meeting

### 15/05/2022
18:05 - Start of meeting

* Alexander will continue with code pipeline
* Richard will start figuring out AWS Cognito
* Michael and Richard will revise database as we go

Use cases:
* Placing a bid as a tradesman (Cara and Alexander)
* Choosing a bid as a consumer (Charlotte and Michael)
* Viewing bids (Charlotte and Michael) 
* Rating a tradesman (Cara and Michael)
* Closing a bid (Charlotte and Michael)
* Login/Signup (Cara and Richard) 
Optional use cases:
* Profiles

Assume cash payments for the moment

18:28 - End of meeting
### 13/05/2022
19:30 - Start of meeting

We will work in frontend and backend pairs for better workflow

Look into Flutter themes

19:40 - End of meeting
### 12/05/2022 - Mentor Meeting (AWS)
13:30 - Start of meeting

Designs:
* Not final at the moment
* Will update them with prototypes, colour palettes etc

Secrets Manager for API Keys

Demo:
* Demo of our latest code was approved
* Github best practices will be shared

13:50 - End of meeting

### 11/05/2022
20:30 - Start of meeting

Redux:
* Changed to async_redux
* Fixes were made to the code to accommodate this

Amplify:
* Amplify is set up. Everyone should log in.

Demo:
* Charlotte will do user stories
* Michael will discuss branching
* Either Alex or Cara will discuss functional requirements
* Richard and Alex will discuss unit testing
* Actual demo will be split up

21:05 - End of meeting

### 11/05/2022 - Mentor Meeting (Mr Walker) 
14:00 - Start of meeting
* Use cases were shown and explained
* Our use of Amplify does not seem to be an issue

14:26 - End of meeting

### 09/05/2022
21:15 - Start of meeting

Progress updates:
* Alex has finished code coverage
* Michael and Richard will start with Amplify tonight
* Linking and unit tests this week
* Cara and Charlotte would like to finish widgets tomorrow

Demo will be recorded Wednesday evening

21:20 - End of meeting

### 08/05/2022
17:00 - Start of meeting

Progress updates:
* Richard has been assisting Cara and Charlotte with UI

To do:
* User stories
* Unit tests
* Setting up Amplify
* Record demo

17:11 - End of meeting

### 07/05/2022
12:30 - Start of meeting

Progress updates:
* Widgets are coming together
* Richard will assist with Flutter over the weekend
* AWS setup will happen Monday

Fixing of consumer and tradesman branches

13:10 - End of meeting

### 06/05/2022
13:30 - Start of meeting

Progress Updates:

Charlotte:
* Worked locally on consumer page
* Will add local work to consumer branch

Cara:
* Created consumer and tradesman branches
* Will work on tradesman pages on the tradesman branch

Richard:
* Will create database branch and start on integration

Alexander:
* Worked on caching
* Will work on code coverage

Michael:
* Working on Amplify
* Will create readme branch
* Worked on redux

A longer meeting will be held on 07/05/2022 @ 12:00/12:30

13:40 - End of meeting

### 05/05/2022
17:15 - Start of meeting

Progress Updates:

Cara and Charlotte:
* Done with wireframes and identifying components
* Busy with components UI - Currently login
* Biggest impediment is learning Flutter while coding

Richard:
* Learned how DynamoDB works
* Will integrate DynamoDB with out Flutter application 
* Trying to get Flutter working on mac, having problem with developer permissions

Alexander:
* Coverage and libraries research
* Will start coding tonight

Michael:
* Communicated with clients and researched AWS CloudFormation

Remember to make issues yourself

17:22 - End of meeting

### 04/05/2022
20:00 - Start of meeting

Commits not showing:
* Do not work on fork

From UI side:
* Are customers also reviewing? This is an optional requirement
* We need a logo
* Planned components were described
* Cara and Charlotte will correspond with Richard on what is in the database
* Wireframes are created for Demo 1

Redux:
* Store - Holds the data, immutable
* Reducer - Can change the store. 
* Actions - Initiate reducers

To do:
* What AWS services do we need?

Weekly meetings are set for Thursday 13:30. No meeting on 05/05/2022 as we already had a meeting this week.

20:40 - End of meeting

### 03/05/2022
18:00 - Start of meeting

Creation of Slack Accounts
* Alexander must still create and join

Explanation of how to set up directory and pull

Guide on how to set up modules in Flutter with nx
(https://developer.school/tutorials/create-flutter-apps-using-nx-workspaces)

Meetings with mentors:
* First suggestion - Thursday 13:30
* Second suggestion - Tuesday 11:30 

18:40 - End of meeting

### 03/05/2022: Mentor Meeting (AWS)
13:30 - Start of meeting

Introductions from Matthew and Reinhardt

David Walker was present to give clarifications to mentors

Doc oriented meetings:
* Write doc beforehand and discuss in meetings (https://www.justingarrison.com/blog/2021-03-15-the-document-culture-of-amazon/)

Technology Stack:
* Change made, Flutter will be used over Ionic
* Nx as monorepo tool
* No issues from client on these changes

Mrs Baror joined meeting:
* More clarifications for mentors
* No questions from mentors
* Question from students on Amazon Amplify. She advised to be careful using it

Technology Stack continued:
* Matthew and Reinhardt will get clarification from Mrs Baror on Amazon Amplify
* Michael explained the alternatives we had in mind
* Michael explained to mentors that we are not allowed to use Cognito.
* JWT Tokens, salt and encryption of passwords
* Mentors asked about the Admin panel. It was clarified that we have added it in the SRS document

CI/CD:
* Look into Amazon pipeline

AWS Account:
* Internal account will be set up for us with restrictions
* We will need to tell them what services we need access to, and how they integrate with other services

Future meetings:
* Weekly meetings
* A proposed time will be sent to them today

Our questions to mentors:
* Scope of admin account: For now, moderation of reviews. Functionality can be added e.g. deactivating accounts
* Will the app take commissions: Factor this in once payment is being setup.
* Design requirements for UI: Modern, simplistic, usable. Consider AWS colours

To do:
* Find out if Matthew and Reinhardt can get access on github
* Setup slack channel for ease of communication
* Confirm weekly meetings

### 02/05/2022
18:00 - Start of meeting

Monorepo:
* Repository will be created tonight
* Flutter will be used
* Layer-first structure will be used over feature-first structure

Meeting with industry partner:
* Currently waiting for industry partner to confirm a time
* AWS Account setup will be confirmed with them. A member might have to register with their credit card
* General idea of the app will be confirmed with them
* Group members did not have any other questions they wanted to be discussed

Sprint timeline:
* Looking at two sprints between each demo, excluding the first demo.
* Google Calendar was created with provisional sprint dates

Diagrams:
* Add "bid lost" to use case diagram
* Discussion of where end-to-end encryption should be on traceability matrix and use case diagrams
* More class diagrams necessary

SRS Document:
* Essentially done. 
* Group confirmed that they are happy. Charlotte and Richard are assigned to editing

To do:
* Charlotte, Cara and Alexander must set up android emulators ASAP
* Adobe XD vs Figma - decision will be made based on what works best with Flutter
* Look at redux pattern
* Resources shared on Flutter
* Michael will explain nx with Flutter

Outline for coming two weeks:
Start programming on Tuesday (03/05/2022) and finish Sunday (07/05/2022).
Monday (08/05/2022) to Thursday (12/05/2022) will be for fixes.
This outline is also dependent on the CI/CD pipeline.

18:46 - End of meeting 

### 01/05/2022
12:30 - Start of meeting

Progress updates:
* Michael having issues with monorepo 
* System requirements are done by Michael
* Flutter vs Ionic - ongoing to find which will work
* Charlotte and Cara will discuss file structure separately
* Cara will start with use cases today
* Alexander discussed system decomposition- his diagram was confirmed
* Richard continues with class diagrams

SRS finalization:
* Michael will do acceptance criteria
* Charlotte will finish user characteristics

12:39 - End of meeting

Next meeting 02/05/2022 @ 18:00/19:00

## April 2022

### 30/04/2022
08:00 - Start of meeting

Michael asked for progress updates:
* Charlotte discussed the start of introduction
* Cara discussed research on Flutter file structure
* Richard presented current class diagram structure
* Alexander made comment on progress for repository badges

Class diagram discussion:
* Different class diagram options mentioned
* Whether they should be split for certain profiles, etc.

Use case diagrams discussion:
* Three main use case diagrams - Whole system, Consumer side, Tradesman side

08:14 - End of meeting

Next session provisionally 05/01/2022 @ 12:00

### 29/04/2022
12:00 - Start of Meeting

Michael discussed issues:
* Issues regarding ionic were mentioned
* Potential change to flutter was suggested
* Discussed switching to nx from bazel

SRS:
* Sections were divided amongst members of the group
* Charlotte - Introduction
* Michael - Quality Requirements

08:14 - End of meeting
Next session provisionally 04/30/2022 @ 08:00

### 28/04/2022
21:30 - Start of Meeting

Project Board
* Board was created
* Jobs were given out to various members

Demo 1
* Was discussed and an overview of what needs to be done was given
* Deadlines were set for various jobs and an overall deadline for when everything regarding demo 1 must be done

Structure
* Versioning was discussed and decided upon
* Branching strategy decision was given to Michael
* Various other things were discussed such as pull request structure

22:30 - End of meeting
Next session provisionally 04/29/2022 @ 12:00