Meeting Minutes 2020.08.08

Attendance:

- Victor
- Warren
- Manish
- Chirag
- Hao
- Xiyun

Absent:

- Hardik

- - - - -

# Article Completion

SCRUM Style Status Updates by Team Members

Victor: missing very little

Warren: missing 2 sections, aiming to complete tonight

Manish: 50% complete; 50% incomplete; in the process of DISC the course -- applied for DISC a week ago -- was unsure whether or not it would be accepted by the dept -- the professor is aware that Manish is in the process of DISC'ing the course -- Warren will also support Accessibility

Chirag: believes his article is complete -- Xiyun pointed out the inconsistent heading types -- waiting on the merge

Hao: think it's almost done. classification? -- the whole team should normalize to the "Automatic SCM" style of classification

Xiyun: 90% done.

-> everyone should "push" their article updates ASAP


# The Demo

- "Fly through the website" (normal) --- Opera
  - Lighthouse Audit
- "Fly through the website" (mobile?) --- Opera + Dev Tools Mobile 
- "Fly through the website" (no-javascript) --- Firefox (already disabled)
- "Fly through the website" (no-javascript, no-css) --- Chrome (already disabled)
- Analytics, SEO, Search Console
- Backend (GitHub. Travis. Heroku?)
  - Linting happens

# The Presentation

## Risks

- Gatsby vs Grav vs GitHub Pages vs Hao's Personal Server vs Spring vs Laravel vs Webiny
- Client-Side Search + Fallback Search
- Accessibility Expert DISC
- Conflicts when handling "package.json" between branches
- Coordinating Time for Meeting
- Prioritization of some features/fixes over others

## Challenges in Distributed Working (Remote Working / Virtual)

- Collaborating over online comm. applications vs In-person did pose some difficulties
  - knowing who is speaking
    - discord vs zoom
      - better "topics" management
      - worse "speaker" identification
  - only one person can speak at a time (may actually be a good thing)
- Comprehension between team members is slightly more challenging
  - ex: terms like "distributed working" meaning... distribution of work, OR, remote/virtual working
  - ex: "accessibility" meaning... the "network reachability", OR, "supporting folks with disabilities"
  - 


## Potential Enhancements

- Have a nice online "CMS" system, maybe?
- Improve the "Domain name" home for this website (sestopia-gatsby... was just selected out of the blue out of necessity)
- Could add the backend search-engine if the website is growing; elastic search or similar
- Rating by users
- Medium's "clap" / "applause" feature -- would require a data store
- "Popular Article" capabilities
- Search engine results -- highlight and focus the stub inside article having the matching term(s)
- Translate content
- Feedback form
- Wikipedia style "Everyone may edit" -- implies risks and their mitigations
- Author biographies

## Lessons Learned

(mistakes and their solutions; stuff to avoid in the future)

- For some members, using gitflow was new and required some adaptation
- Using more recent or trending technology or tooling doesn't necessarily translate to a better end-product/application
- Choosing new technology for the project and how to improve our skills on that.
- We learned about different pros and cons of different communication tools
- Summer Courses require a much stricter time management than Fall or Winter courses.
- The practice of Separation of Concerns between CONTENT, LAYOUT, and XXX is a good thing



# Missing Requirements

## Presentation Deliverable/Submittable Document

Responsible: 

Chirag

Content:

- Create a PowerPoint, or whatever you like


## Packaging of Deliverable Source Code (D1)

Responsible: 

- Warren

Contents:

- Subdir A: Clone "master" locally. Use Gatsby to "Build". Drop all the "node_modules" stuff.
- Subdir B: Add the reference to associated documentation. -- just a hyperlink is acceptable
- Subdir C: Test Results
- Zip it all up, including the ".git"

## UML / CRC Cards

Responsible: 

- Hao

## Testable Website

Accessbility?!

Responsible: 

- Hardik, Xiyun

Task:

- Write some tests! Have them work in TravisCI to "block" bad things (ex: badly formatted content)
- Everyone with ideas about what to test shall submit ideas to Discoard's #testing channel :)


