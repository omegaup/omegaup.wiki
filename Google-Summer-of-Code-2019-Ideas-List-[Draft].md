## Table of Contents ##
* [Project Ideas List](https://github.com/omegaup/omegaup/wiki/Google-Summer-of-Code-2018-Ideas-List#ideas-list)
* [How to Ramp Up](https://github.com/omegaup/omegaup/wiki/Google-Summer-of-Code-2018-Ideas-List#how-to-ramp-up)
* [Our Mailing List and Slack Channel](https://github.com/omegaup/omegaup/wiki/Google-Summer-of-Code-2018-Ideas-List#our-mailing-list-and-slack-channel)
* [How to Write Your Application](https://github.com/omegaup/omegaup/wiki/Google-Summer-of-Code-2018-Ideas-List#how-to-write-your-application)
* [FAQs](https://github.com/omegaup/omegaup/wiki/Google-Summer-of-Code-2018-Ideas-List#frequently-asked-questions)

## Quality Contents: Capture and aggregate feedback from users who tried but didn’t solve the problem.


**Brief description**:

Recently we introduced the capability of gathering feedback from users about a problem right after they solve it. Explicitly, we ask for quality, difficulty and topics related to the task. We aggregate that feedback every night and show a measurement of quality and difficulty as well as a list of tags for each problem to users looking at the [problem list](https://omegaup.com/problem/?query=&language=all&order_by=difficulty&mode=desc). In this project we want to also collect feedback from users that attempted the problem but could not solve it and aggregate that data together with the feedback from users who did solve the problem.

**Expected results**:

After a user makes a number (TBD) pf unsuccessful attempts to solve a problem, they are asked for feedback about the problem. That feedback will directly influence the quality/difficulty/topics tags assigned to the problem.

**Preferred skills**:
  * PHP
  * SQL
  * Python

**Possible mentors**:

[heduenas](https://github.com/heduenas)
[tvanessa](https://github.com/tvanessa)

**Skill level**:

Medium

## Usage Growth and Quality Assurance Dashboards

**Brief description**:

Create a pipeline to display data on an existing dashboard engine (e.g. [Grafana](https://grafana.com/)) to monitor usage growth and quality assurance for our top priority features (omegaUp for Schools, Content Quality, Contests and Ephemeral Grader). Examples of analyses that should be displayed:
* User base growth rate
* Percentage of users giving feedback about problems.
* Number of coursers created on omegaUp for Schools.

**Expected results**:

Feature stakeholders will be able to access a dashboard where relevant information about their features is displayed. They will use this information to make decisions about future development at omegaUp.

**Preferred skills**:
  * Data Analysis
  * SQL
  * PHP

**Possible mentor**:

[tvanessa](https://github.com/tvanessa)
[yoniihdc](https://github.com/yoniihdc)

**Skill level**:

Medium

## Website Security and Penetration Testing

**Brief description**:

omegaUp is an online platform that handles confidential information about tens of thousands of users, and the source code responsible for securing that information is open for anyone in the world to see. That leaves omegaUp with no room for security mistakes.

**Expected results**:

A security and penetration testing plan should be proposed and performed. Vulnerabilities found should be promptly fixed and documented.

**Preferred skills**:
  * Computer systems security
  * PHP
  * Go

**Possible mentor**:

[heduenas](https://github.com/heduenas)

**Skill level**:

Medium

## User Badges

**Brief description**:

In order to foster motivation and competition between users we want to make it easier to introduce more achievement emblems. omegaUp would greatly benefit from a framework that makes it easy for someone to introduce a badge of their own by submitting a straightforward PR. As part of this project, the student should use their own framework to introduce some badges. Some badge ideas:
* "Hour of code" badge for users who solved at least 1 problem during the hour of code week.
* "Legacy user" badge for users who created their account within the first year after omegaUp launched.
* "Coder of the month" badge for users who were coder of the month at least once.

**Expected results**:

Anyone interested in introducing a new badge to omegaUp will be directed to the documentation for the framework. They will craft an straightforward PR and submit it for review to the omegaUp engineers. Once it's merged and deployed to production, it should go live.

**Preferred skills**:
  * PHP
  * SQL
  * Python

**Possible mentor**:

[heduenas](https://github.com/heduenas)

**Skill level**:

Medium / Hard

## omegaUp for Schools: Plagiarism Detector

**Brief description**:

Whenever there is an online contest/programming course, there is the risk of participants cheating by sharing their solution amongst themselves. This is currently done in a very ad-hoc way (by manually inspecting all submissions that have similar scores) and taking into account which students get along with which other students, which does not scale. It would be very beneficial to have a report of similarity that is generated at the end of each contest/course. This can be achieved by calling a service such as [MOSS](https://theory.stanford.edu/~aiken/moss/).

**Expected results**:

Build a service that manages a queue of plagiarism analysis requests. Each request is a set of code submissions that will be uploaded to the plagiarism analysis service. Once the analysis is finished, it should be transformed in a way that can be presented to the user.

**Preferred skills**:
  * PHP
  * SQL
  * Python

**Possible mentor**:

[heduenas](https://github.com/heduenas)

**Skill level**:

Medium

## omegaUp for Schools: Integrate an Online IDE

**Brief description**:

We currently have an online IDE of our own [](https://omegaup.com/grader/ephemeral/). In the near future it will be [https://github.com/omegaup/omegaup/pull/2298](displayed in our problem page for all problems). We would like to integrate a third-party so that we don't have to maintain [](https://omegaup.com/grader/ephemeral/).

**Expected results**:

Users see a functional IDE at [](https://omegaup.com/grader/ephemeral/) and at our problem page just below the problem description. omegaUp engineers maintain the integration of that IDE but not the IDE itself.

**Preferred skills**:
  * PHP
  * SQL

**Possible mentor**:

[heduenas](https://github.com/heduenas)

**Skill level**:

Easy / Medium

## User Experience: Redesign [](https://omegaup.com/arena) and [](https://omegaup.com/problem)

**Brief description**:

Improving the UX of omegaUp is one of our biggest challenges right now. There are currently undergoing efforts to redesign our homepage, which is our most visited page. `/arena` and `/problem` are our second and third most visited pages. Both existing and potential omegaUp users would greatly benefit from having the user experience of these two pages improved.

**Expected results**:

Returning and new users should find [https://omegaup.com/arena] and [https://omegaup.com/problem] engaging, functional and easy to use.

**Preferred skills**:
  * UX Design.
  * Vue
  * PHP
  * SQL

**Possible mentor**:

[yoniihdc](https://github.com/yoniihdc)

**Skill level**:

Medium

## User Experience: Redesign [https://omegaup.com/redaccion.php]

**Brief description**:

When a user wants to craft a new problem and add it to the omegaUp problem base, they use [https://omegaup.com/redaccion.php] to write the description. Right now it is a very basic tool that let's the user write the task description in markdown and shows them a preview of the text. Problem authors would greatly benefit from having a more complete tool to create/edit problem descriptions. Features that the tool should include: multi-language task description writing, upload/download zip file with markdown files, update images,  etc.

**Expected results**:

[https://omegaup.com/redaccion.php] will be a one-stop shop for problem authors.

**Preferred skills**:
  * UX Design.
  * Vue
  * PHP

**Possible mentor**:

[yoniihdc](https://github.com/yoniihdc)

**Skill level**:

Easy
