# Setting up the project locally for the first time

There are some basic elements you will need in order to successfully get yourself started into working on this project:

* An IDE. We use [VSCode](https://code.visualstudio.com/) but any IDE would work
  * Consider adding these extensions to VSCode: ESLint (Dirk Baeumer), Live Server (Ritwick Day), Jest (Orta)
* [Git](https://git-scm.com/) installed in your computer
* [NodeJS](https://nodejs.org/) version 14.x or higher
* (Optional) [yarn](https://yarnpkg.com/) or you can stick to using `npm` but our instructions will be based on yarn

## Setup the project locally

* In a directory where you plan to have the project set up, clone the repo: `$ git clone git@github.com:msoffredi/sudoku-board-for-teaching.git`
* Go into the new directory and try installing NodeJS modules and dependencies: `$ yarn install`
* Start the project locally in dev mode: `$ yarn start`

At this point, you should be redirected to your default browser with the app up and running.

## Running project's tests

* To run all tests: `$ yarn test`
* To run all tests with coverage report: `$ yarn coverage`. This will create a `/coverage` folder with the coverage report in it

