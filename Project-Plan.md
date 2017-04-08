## Purpose

The goal of this project is to make and publish a game with the purpose of:

* learning to work in a team in a game project.
* learning to plan, market, test and publish a game according to industry standard.
* having fun.

## Goals

### Development

* Each team member in development will create a separate tetris implementation in the Löve engine, with the purpose of individually learning löve and lua (the final tetris implementation may be constructed using the individual team contributions as a code base).
* Prior to the main development phase, each member of the development team will read through the Löve engine introduction at http://sheepolution.com/learn/book/contents.
* Create a prototype based on the specefications in the design document.

### Supervised testing

* Göra ett protokoll för testledarna att fylla i under övervakad testing
* Göra en urvalsgrupp för övervakad testing
* Perform one supervised test run with all the testing participants, after the prototype has been finalized.
* Create a list of changes to be made to the prototype, using the data and feedback from the supervised testing run.

### Unsupervised testing

* Compile a group of private beta testers.
* Create a test protocol for the private beta testers to fill in.
* Find a distribution channel for sending the beta product to the testing participants.
* Run a private beta test for a fixed period of time.
* Improve the final product by using the data and feedback from the unsupervised testing run.

### Marketing

* Publish the game on a third party platform

### Art

* The game will feature a 2D UI with custom sprites, as specified in the section "Graphical art style", in the game design document.
* The game will feature a number of music loops, for use in the game and in all menu-screens respectively.

## Team

### Roles and responsibilities

#### Internal Systems Manager
Responsibilities:
* Set up and maintain the communications- and project management systems that are in use by the team, this being primarily Github, Slack and the Skype conference.

#### Lead Artist
Responsibilities:
* Ensure that the game art- and sound being produced by the team members is on par with the Art Style section in the Game Design Document.
* Delegate the game art- and sound production to all team member who work in the art department.
* Ensure that game art- and sound production is coherent with the project timeline in the project plan, and that all milestones and deadlines are met.
* Communicate openly and efficiently with the project planner if any issues arise that will delay the game art- or sound production to the point where deadlines may be missed.

#### Lead programmer
Responsibilities:
* Ensure thrat the programming tasks worked upon by all team members are directly related to the Game Design Document, or in some way supporting future development or features.
* Delegate the upcoming programming tasks to all team member who work in the programming department.
* Ensure that game development and programming is coherent with the project timeline in the project plan, and that all milestones and deadlines are met.
* Communicate openly and efficiently with the project planner if any issues arise that will delay the game development or programming to the point where deadlines may be missed.

#### Marketing Manager
Responsibilities:
* Maintain social media channels, including the steam greenlight campaign, and regularily post updates that are relevant to the game development and of interest to the target audience.
* Maintain the product pages on the online marketplaces where the game is published, incuding the steam product page.

#### Project Planner
Responsibilities:
* Maintain the Github wiki along with the Project Plan and the Game Design Document.
* Set a project timeline with milestones and deadlines together with the managers of each department, and update this as neccessary.
* Ensure that the other team members are up to date with the project timeline.
* Respond to questions about design philosophy and project planning.
* Regularily review the latest bulid of the game and verify that the direction as specified in the Game Design Document is being maintained.

#### Purchasing Manager:
Responsibilities:
* Keep record of all purchases made on the game's behalf, including server hosting, publishing fees and promotional campaigns and material.
* Perform all purchases related the the project.
* Create, publish and maintain a project budget.
* Keep a record over all sources of income, as well as all monetary contributions by the team members.

#### Test Leader
Responsibilities:
* Create and maintain a test protocol, consisting of questions to be answered by the test conductors, and actions to be performed by the testers.
* Update the test protocol, if so is decided by the team.
* Maintain and communicate with a pool of outside testers.
* Schedule testing sessions with outside testers and test-conducting team members.
* Summarize test data into a results report, which is to be published. Present the test data during the weekly meetings, if decided by the team.

### Responsibility assignment

* **Team member:** Edvard Aldor - Test Leader
* **Team member:** Fawwaz Arshad - Lead Artist
* **Team member:** Alexander Hjelm - Project Planner
* **Team member:** Olof Sjödin - Lead Developer, Internal Systems Manager

### External connections

* Kajt - Expert, Art
* Stefan Berggren - Expert, game development (To be asked)
* Fabian Ström - Expert, C programming (To be asked)

## Work methodology

The initial prototyping phase will be characterized by an **individual learn-by-doing fashion**. Albeit the team members will be developing individually, they should promote **open communication** with each other through a predetermined medium. This way team members may share and discuss encountered problems and isights. During the initial prototyping phase, each member in the development team will develop their own tetris implementation in the same engine as the final product. Slack will be the main communication channel meanwhile.

Prior through the main development phase, all members of the development team are expected to have read through the official documentation for the game engine. In this phase, team members are **individually responsible for their learning** and understanding of the language and the game engine.

Communication should be carried out in an environment which promotes regular group conversations, as well as sporadic text conversations with individual team members and groups of team members via the use of channels.

## Resources

The following links may be utilized when topical problems are encountered, or when a team member is searching for a pre-existing solution.
 
### Develpment

#### Lua
* The lua language fourms at Corona Labs: https://forums.coronalabs.com/forum/522-lua-language/

#### LÖVE

* The official LÖVE wiki: https://love2d.org/wiki/Main_Page
* The official LÖVE forums: https://love2d.org/forums/

## Action Point List

## Time plan

## Documentation

### Working with Git

Any feature changes or larger changes to the code or project directory shall be entered into the dev branch from a separate fork via a pull request. The pull request should be subject to internal discussion during a conference or a physical meeting before being accepted into the dev branch.

Minor changes and bugfixes that have been previousely agreed upon by the team can be committed directly to the dev branch in the main fork.

### Naming-/Style conventions

#### Lua code

All code written in lua follows the lua-users formatting guide, available on: http://lua-users.org/wiki/LuaStyleGuide.`

#### Project files

#### Git commits

Git commits are to be written in imperative tense and with proper sentence construction. A git commit is descriptive of what will happen when a team member pulls a commit. The first letter of each sentence is capitalized.

Examples:
* "Create multiplayer.lua."
* "Remove uneccessary switch-statement."
* "Add matchmaking functionalty to mutliplayer mode."

#### Git branches

Standard, if branched from dev: **D"YY""MM"-descriptive-name**

where: "YY" is the current year without quotation marks, "MM" is the current month without quotation marks, and descriptive-name is a string value in lowercase, where individual words are separated by dashes.

Example: D1703-multiplayer-functionality, for a branch created in march, 2017, and whose main focus is multiplayer functionality.

## Communcation

#### Weekly meetings in skype

#### Slack

#### E-mail

#### Trello