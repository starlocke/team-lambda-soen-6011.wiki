Introduction

SESTOPIA is a neologistic portmanteau of software engineer skills utopia which stands for the name of both project and the product. It is an information-intensive web application. SESTOPIA is built upon the information extracted from 15 different knowledge areas of SWEBOK which stands for a “Guide to the Software Engineering Body of Knowledge”. In SESTOPIA, each knowledge area has been uniquely chosen by a team member. Content regarding chosen skills are navigable and searchable. The search engine to SESTOPIA allows the user to perform search using keywords or whole sentences.

Design thinking and Process -
UML diagram and process???????

Critical Decisions during Project
Skills
Test Driven Development Testing
Very good trend in the market. Many job requirements require TDD testing as a skill. It helps in projects by creating a small area to work upon. Thus, developers can focus easily on one feature at a time. Moreover, for any project, it is very critical to create clean and working code. Thus, I choose this skill to implement the project as well as to develop industrial experience. 
		RESTful API Programming
Developing RESTful APIs came as a natural extension to routine work that Warren has been doing professionally over the past year. Besides, it has become evident to engineering teams all over the world that exposing the data resources which their applications use to third-party developers has proven useful to innovation that utilizes their organization’s platform. With an increasing number of users using applications that are served over the Internet, REST APIs have evolved to become a standard for systems that must scale. Most importantly, Warren has worked on applications that have consumed popular publicly accessible REST APIs and this has been a motivating factor to work on the development of these REST APIs for organizations with a large number of data resources that seek to expose these resources publicly through an API.
		Elicitation Techniques
Requirement elicitation is one of the most important and critical phases in a software development lifecycle. The main motive of choosing this skill was to learn different ways of information gathering before developing any application which ensures reducing the risks of changing requirements in the middle. Another reason was, understanding the requirements in a more broader way before directly jumping to design and development since any information being misinterpreted would lead to incorrect design thus, affecting user experience. This skill is critical for any software development project when we have insufficient/ambiguous information to proceed the project with. Identifying clear requirements was achieved by using Questionnaire technique of requirement elicitation. 
		Conducting a Scrum Meeting


		Automating Software Configuration Management (SCM) Pipelines
Automating SCM Pipelines happens to be one of Victor’s passions and specialities. Odds were high that SESTOPIA would have needed some form of automated SCM pipeline to be ready very early in the project, too.
		Accessibility Testing


		API Testing
This topic is picked for the software testing area because API testing is a good way to start learning the business and logic layer of the software and is essential to assure quality of the product. The author has industrial experience on API testing. She is able to provide her own understanding of this topic,  to a certain extent, in practical perspective.
Implementation Tech Stack
TODO
Communications
TODO



Reuse of Experiential Knowledge

Victor: 
The automation of SCM pipelines using TravisCI was reused from a recent experience. Its integration with Heroku relied on experience with using the Heroku platform from yet another project. The deep and vast pain of hand-coding whole dynamic web applications was brought up as motivation to search for “static” alternatives; the static concept was a very loose goal- the motivation was primarily to avoid having to “compile” (nice to have) and to avoid “write business logic” (very important). Experience in using Google’s Analytics and marketing platforms was brought in to enhance the capabilities of SESTOPIA in the spirit of “just log everything and look back later for smart insights”. The “Teaching ESL” skill was engaged to deal with everyone’s communication issues and misunderstandings. Many years of entrepreneurship and recent leadership workshops’ know-how were employed to gently keep the team organized (meeting notes, agendas, queuing up speakers) and steer them on-target. “Raw” HTML development experience was needed despite the use of markdown, in order to solve the urgent “search engine without JavaScript” issue.

Hardik:
Completely new theme. Most things used the first time except the coding part.

Chirag:
Xxx

Warren:
		

Here:
Xxx

Xiyun:
  - Scrum methodology. the project is divided into small iterations(requirement -> implementation -> test -> merge -> deployment)
  - Separation of concerns. The UI implementation is broken into different components with properly grained responsibility.




Tools Used

Core Technologies:
Gatsby- Gatsby is a static site generator which combines the useful features of ReactJS library and GraphQL to give a complete front-end web building experience. The output is a fast-loading website. ReactJS (underlies Gatsby)- Gatsby allows us to pull our data from virtually anywhere: content management systems (CMSs), APIs, Markdown files and databases. Gatsby uses GraphQL and webpack to combine our data and React code in order to generate static files for your website.
Styled Components- It lets us use actual CSS syntax inside our components. It is a variant of “CSS-in-JS”—which solves many problems which might occur with traditional CSS. Styled components solved a serious problem of selector name collisions.
Markdown for our content- It is a plain text syntax used for writing text documents which can be transformed into HTML. Punctuation characters are used by markdown to indicate HTML elements and these punctuations get converted into HTML tags during a transformation or export process.
FlexSearch- “It is a high performance REST based full-text searching platform built on top of the popular Lucene search library.” It is about extensibility and maintainability providing minimum overhead.
Yarn- Yarn is a package manager specifically for NodeJS JavaScript runtime. It helps in maintaining dependencies to one another. 
Google Site Search for fallback when there is no JavaScript- Since the search powering the website was implemented entirely using JavaScript on the client-side. When JS is disabled, a fallback is needed. Consequently, it was decided that the search gets delegated to Google Site search when JS is disabled. This was not as simple to implement because it required that the site be properly indexed by Google.


Development tools
ESLint- ESLint is a static tool for JavaScript to identify problematic patterns in the code. We used in our code to automate the process of checking. In ESLint, one can customize rules or can use default one to find errors. And it is useful for code quality as well as for coding style.
Prettier- Prettier takes source code and reprints source code but in a consistent way. We used that formatter in all 3 languages - JavaScript, HTML and CSS. It is very useful technique to save time on formatting and easy to adopt for 

Testing
Jest- Jest is a JavaScript testing framework. Once the project enters a stable phase and any unexpected change in UI components is unwanted, jest is used for snapshot testing to make sure that UI stays the same for future commits.

Deployment and CI
Heroku- Heroku is a cloud platform as a service(PaaS) to host websites. It supports all programming languages required in a project (mainly JavaScript). Heroku manages servers, hardware, infrastructures and many more things, so developers can focus upon their products.
TravisCI- TravisCI helped us in building and testing the website through gitHub. Primarily, it tests pull requests on gitHub. So, developers can easily check their errors and warnings in their code. Moreover, it provides a live build view feature.

SEO & Analytics
Google AdSense- Helps making money from our site, makes optimized ads for mobile, saves time
Google Marketing Platform- It is a unified analytics and advertising platform which enables strong collaboration for our marketing teams by building existing integrations between “DoubleClick and the Google Analytics 360 Suite”.
Google Tag Manager- It helps in managing all the tags throughout the website without editing it. It delivers simple, reliable, easily integrated tag management solutions free of cost.
Google Analytics is a web analytics service used for tracking and reporting website traffic.


Test Result
For HTML correctness, we used “https://validator.w3.org/” validator, and below is the output.


Fig 1. HTML Validator

For CSS correctness, we used “http://jigsaw.w3.org/css-validator/” validator its output below.



Fig 2. CSS Validator


Conclusion

References 
https://www.gatsbyjs.org/docs/glossary/yarn/
https://flexsearch.net/docs/quick-start/overview/
https://marketingplatform.google.com/about/tag-manager/
https://thenewstack.io/static-site-revolution-top-websites-built-with-gatsby/
https://en.wikipedia.org/wiki/Travis_CI
https://validator.w3.org/
http://jigsaw.w3.org/css-validator/
https://en.wikipedia.org/wiki/Heroku
https://en.wikipedia.org/wiki/ESLint
https://prettier.io/docs/en/index.html
