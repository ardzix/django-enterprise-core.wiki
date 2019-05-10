# Django Enterprise Core

Welcome to django enterprise core, _"A base core libraries and apps to build enterprise system using Django"_.

This dependency is actually a bunch of libraries, apps and structures that I always use in building web apps for my professional works.

Since it always be used by me and my fellow Django programmers, then comes an idea to make it available for another fellow Django programmers around the world.

The main focus of this project is to make a combined enterprise modules that mostly used by software engineers to build an enterprise system.

First of all, i would like to apologise if this work is not well documented and some of it not following best practice code writing.

# Features

This project contains work to build base structures of an enterprise system that includes:

### Notable libraries like:

- ProtectedMixin
  A library that handle your view permission based on django group of permission

- TrackerMixin
  A library that handle your visitor tracking in each view

- Rest Module base library
bunch of libraries that will useful if you want to build a rest api

### Base Apps that u will use in every development:

- Authentication
Don't worry about register, login, email verification etc. We handle it

- Tracker
App to track your visitor, a TrackerMixin viewer

- SuperUser
You want to manage another user inside your system? groups, permission, you name it. the super user app can handle it

### The Structures
Structure holds models and admins of django

- Authentication
- Common
- Integration
- Tracker