# RESTful API Programming

## Classification of Skill

Technical

## Prerequisites for Skill

* Ability to query a database using SQL and an overall in-depth understanding of database systems

* A grasp on the fundamental concepts of application layer network protocols, specifically HTTP

* Proficiency with the core language features and constructs of any imperative programming language

## Related Software Engineering Area(s)

...

## Rationale for Skill

...

## Roles for Skill

Industry has a plethora of roles and openings that explicitly require a strong understanding and ability to write software that utilizes REST:

* Backend (or) Server-side Engineer
* Web API Developer
* Full-Stack Software Engineer

## Work Related to Skill (Related Activities and Artifacts)

RESTful API design and programming have several activities spanning a few minutes of time to a few weeks for teams that are actively involved in production. 

###  Designing the Endpoints

**Roles that usually perform this activity:** Technical Lead, Senior Software Engineer, Software Architect

**Artifacts produced:** User Stories that enumerate the endpoints and their respective functionality as well as request/response schema, a Swagger/OpenAPI document with request/response schema definitions and endpoints

In most organizations that have resources represented as data, stored in databases of any type (relational, object-relational, document etc.), there comes a point in time when clients and end-users might want to consume an interface that allows access to this data. If the exposed API is chosen to comply with the REST architectural style, then design is critical as this activity lays the foundations for activities that follow.
There has been an informal and conventional approach in the industry, to RESTful API design, the conventions of which are listed below:
 
 - Use nouns in URIs to denote resources
 - Prefer using plural forms of these _resource_ nouns
 - Let the actions being performed be defined by the HTTP standard
 - Do not misuse safe and idempotent HTTP methods
 - Allow the URIs to depict the resource hierarchy
 - Use API version numbers to represent major releases
 - Actions that modify resources should return responses that reflect the updated resource representation
 - Utilize query parameters instead of entirely new endpoints to perform searching, sorting and filtering
 - In concordance with the underlying stateless HTTP protocol, RESTful APIs should be stateless ie. independent of previous requests
 - For authorization and authentication, it is scalable to use tokens like JSON Web Tokens alongside OAuth
 - Use HTTP status codes conforming to [RFC 2616](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)
 - Document the API using the OpenAPI standard

## Real-World Example/Scenario of Skill (Text, Graphic, Audio, Video)

...

## Role of Academia or Industry in Cultivating the Skill

...

## Tools Supporting the Skill

* **Code Editors and Integrated Development Environments** --
  
  _Examples of code editors:_ Microsoft Visual Studio Code, vim, emacs
  
  _Examples of IDEs:_ IntelliJ, RubyMine (both by JetBrains), Eclipse

* **Compilers or Interpreters for the Programming Language of choice** -- 
  
  For instance, if Ruby is the language of choice, say with the Ruby on Rails framework, then _YARV_ and _MRI_ would be common choices depending on the version of Ruby chosen.

  Consider another example in Java, say with JAX-RS, then the `javac` compiler which comes along with JDK would be used.

* **Task Runners** -- 

  Often with the development of RESTful APIs, there come numerous development tasks like concatenating files, seeding a database, spinning up a web server etc. 

  For example, when using the NodeJS runtime, _Grunt_ and _Gulp_ prove to be preferred choices.

  Consider Ruby and the Rails environment, _Rake_ is what is often used.

* **Debuggers & Runtime Developer Consoles** --

  In the process of development of RESTful APIs, the need for debugging becomes evident and necessary; debuggers and runtime developer consoles provide this required tooling.
   
  Consider the example of Ruby and the Rails framework, _pry_ or _pry-byebug_ are common choices.

  When using PHP, say with the _Symfony_ framework, _PsySH_ is often used.

## Skill Self-Assessment (My Skill Score (1 – 10) and Reasons for Self-Assigned Score)

...

## References

...
