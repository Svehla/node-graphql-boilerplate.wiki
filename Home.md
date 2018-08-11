## Introduction
This is a quick starting boilerplate for Node server, with newest technologies like GraphQL, Docker etc.
Get started in 10 minutes, really easy to setup & start using.
You can easily rewrite everything, but you dont need to.
Docker config, scripts, Relay structure, tests setup, jwt auth., typescript & tslint config - all included.

* [Getting Started](#getting-started)
* [Stack](#stack)
* [Features](#features)
* [Learn More](#learn-more)
* [Advanced Topics](#advanced-topics)
* [License](#license)
* [Todo](#todo)

## Getting started
### Requirements
* NodeJS - at least `8.9.3`
* Yarn
* Docker
* Postgres + pgAdmin - `NOT NECESSARY`

### Configuration
Copy `.env.example` -> Name as `.env` -> Configure variables to fit your needs

### Installation
* `yarn` or `npm install` -> install packages
* `yarn run docker-db-hard-init` -> to install dependencies, init db
* `yarn run docker-start` -> start the app and db

All set.

### Tests
* `docker-test` -> run tests
* `docker-test:watch` -> run tests in watch mode

### Production build
* `yarn build` -> builds static js files `!!NOT IMPLEMETED YET`

## Stack
These are the technologies & libraries we used, and we believe in.
* [NodeJS + Express](Stack#why-nodejs--express)
* [GraphQL + Relay](Stack#why-graphql--relay)
* [Docker](Stack#why-docker)
* [JWT, Passport, bcrypt](Stack#why-jwt)
* [PostgreSQL + Sequelize ORM](Stack#why-postgres--sequelize)
* [Typescript + TSLint](Stack#why-typescript--tslint)
* [Mocha + Chai, Sinon, Istanbul(nyc)](Stack#why-mocha--chai-sinon-istanbul)
* [Ramda + Ramda Adjunct](Stack#why-ramda--ramda-adjunct)
* [Nodemon, Yarn](Stack#why-nodemon-yarn)

## Features
* File structure
* Docker setup, Nodemon hot reloading
* Useful scripts
* Tests - Model, Integration, Coverage
* Authentication + Authorization (Check in mutations & queries with decorators in future)
* Relay Queries, Mutations - all well documented (Subscriptions in future)
* Dockerized PostgreSQL DB (production, development, test instances), best enum solution you've ever seen
* Sequelize models + corresponding Typescript interfaces
* GraphQL error handeling and Pagination - Cursor
* Basic CRUD
* Magic Ramda helper utils

## Learn
As we sometimes had a lot of troubles with Relay docs, we've decided to document and explain everything we've written.
* [`.env` and what it does](Learn#env-and-what-it-does).

## Advanced Topics
* Local vs Docker
* Production setup

## License
node-graphql-boilerplate is licensed under MIT license.

## Todo
* Subscriptions
* Custom decorators
* Require .env for testing without docker
* Dont remove prod db with clean script (cant remove db without warning)
* Deploy on server
* Build typescript
