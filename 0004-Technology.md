## Introduction
Need to think carefully about the technology employed to build the system. Part of the USP must be the different technology used to build the system and what capabilities this allows us to do. (build quickly and cheaply using Agile methodologies) 

Further advice required to determine correct technology and architecture to employ.

## Advantages of using the latest Technology
With latest tech (Rails, Angular, ReactJS), can you build quickly an equivalent PAS system to systems that already exist? Can it be feature rich, with a beautiful interface and with a modern UI, cloud hosted solution, configurable, (but not too configurable that its hard to implement.) Utilise Automated testing.  Utilise prebuilt libraries, feature rich (but initial focus on the functionality required just for the initial opportunities and the sort of insurance we are trying to administer)?


## Technology and Architecture
Below is a select list of technology which could be employed. Ideally I want quite a limited set of technology so that it is reasonable easy to maintain, I don't want a mass of untried technology.

* Ruby - Backend
  * Ruby on Rails
    * simple to build CRUD quickly
  * business logic
  * Serve APIs to front end, APIs also utilised to power batch(file driven) updates of data.
* Active Record/Progress (MS SQL server would be preferred, but too expensive complex)
  * Database
* AngularJS /ReactJS - other frameworks?
  * Front end rendering of pages, 
  * API calls
  * Online validation
  * AJAX - realtime update of search fields...
* CSS & Bootstrap - Styling
    * Usability is key, absolute innovative beauty not required

Cloud hosted - SaaS - built ground up for the cloud first.

Separate Database from logic, logic separate from the presentation, presentation (front end) separate from logic, batch(file loading) utilise same logic/validation.

Each of the modules should be independent of each other utilising some ideas from [Microservices](https://en.wikipedia.org/wiki/Microservices)

### Learn more Tech.
Coursera - taught course