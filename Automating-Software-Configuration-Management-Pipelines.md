## Name of Skill

Automating Software Configuration Management (SCM) Pipelines

- Designing, Developing, Maintaining and Managing Pipelines for:
  - Software Builds
  - Software Tests
  - and Software Artifacts (also known as "Deliverables")

## Classification of Skill

...

## Prerequisites for Skill

- In-depth knowledge of at least one SCM automation system
- In-depth knowledge of each operating system involved
- ...

## Related Software Engineering Area(s)

...

## Rationale for Skill

As software products and their development teams become increasingly complex,
the importance of automating aspects of software configuration management also
increases. That is because teams are often formed with members having somewhat
disjoint skills and specialities and it is rare to have members who are experts
in literally all aspects of sufficiently complex projects. Every member of such
a team may have a very limited idea of what the whole project entails, but they
each might also have extremely detailed understanding of aspects of the project
that they are individually specializing in. By committing all of the concerns
from each team member into automation systems, the whole team benefits and is
more efficient overall.

It is possible to view the whole of automating SCM pipelines as working to solve
issues along 3 orthogonal dimensions: versions, platforms, scale. In versioning,
the concern is with changes over time. In platforming, the concern is with being
able to make use of the same software on computer systems having differing
foundations (for example: ARM vs x86 architectures; macOS vs Windows). In scaling,
the concern is with operating the same software concurrently over multiple computer systems (for example: 1 ARM-based server vs 1000 ARM-based servers).

This article will explore these concerns with a focus on relatively mature and/or
sufficiently complex software projects.

### SCM of Versions

When SCM is concerned over the handling of multiple versions of a software in a
mature and/or complex project, there must be processes in place to enable a
version identifier to the produced software. These can be entirely manual to
entirely automated.

In automated systems, the version identifiers can be: serial increments,
mathematical hashes, or, maybe even random based on some novel heuristics.

Whatever the case may be, the software engineering responsible for implementing
the automation system would have provide a sufficient software service that will
provision those version per the project's requirements.

The possibility of a hybrid between manual and automated version identifiers is
entirely plausible, too.

### SCM of Platforms

...

### SCM of Scale

...

## Roles for Skill

...

## Work Related to Skill (Related Activities and Artifacts)

...

## Real-World Example/Scenario of Skill (Text, Graphic, Audio, Video)

...

## Role of Academia or Industry in Cultivating the Skill

...

## Tools Supporting the Skill

...

### Code Repositories

- Git
- Subversion (SVN)

### Automation of SCM

- Jenkins

## Skill Self-Assessment (My Skill Score (1 – 10) and Reasons for Self-Assigned Score)

...

## References

...