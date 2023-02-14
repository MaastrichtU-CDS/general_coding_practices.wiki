There are different levels of software development. Each of these has different requirements and expectations. Here we provide a rough overview of the various types of projects and what we expect of each type of project:

---
## Level 0: One-off scripts with no business logic
### Description:
A single-use script that contains little to no business logic, it merely uses libraries to quickly do a small thing.
Examples of this include a short script to quickly draw a graph based on data in a CSV, a script to generate a 100 random numbers, or hello world.

As the most simple project there are no real requirements or expectations.

### Requirements:
- None

### Maintenance effort:
- None

### Planned future use:
- This will not be re-used or shared in any way shape or form

---
## Level 1: Short experimental scripts
### Description:
A script that is used to experiment with a library or a bit of business logic.
These scripts are merely toy examples, but may eventually evolve into real use-cases.

As this project level concerns only toy projects only the most basic of requirements are expected. Most of this will be automated or should be second nature to a developer.

### Requirements:
- Max 50 lines
- Basic codestyle, naming conventions
- Inline comments explaining complicated business logic (e.g. nested loops)

### Maintenance effort:
- Minimal, mostly automated

### Planned future use:
- May evolve into real use-cases.
---
## Level 2: Short scripts
### Description:
A reusable script for a specific function. This script is mature enough to reuse.
Examples of this include excercises that can be re-used by different teachers during practicals, scripts for automaticly transforming files into a different format,  deployment scripts, scripts to apply a mask to data, scripts for training a model using a specific library, etc.

This is the first level of project where it is expected to put some extra effort into the maintenance of your code. However, as these projects are still extremly small most of the code should still be self-documenting and the effort should still be limited.

### Requirements:
- Max 100 lines
- Single file, self-contained functionality
- Basic codestyle, naming conventions
- Inline comments explaining complicated business logic (e.g. nested loops)
- Basic instructions on how to use the functionality
- Git repo

### Maintenance effort:
- Low

### Planned future use:
- Reuse is expected by the creator

---
## Level 3: small internal projects
### Description:
A small project for internal use, the difference with level 2 is that we have moved from a single, self-contained, file with a single functionality to a bigger project that requires a proper architecture.

### Requirements:
- Organized file-structure with proper architecture and seperation of functionalities
- Basic codestyle, naming conventions
- Inline comments explaining complicated business logic (e.g. nested loops)
- Simple test-cases that can be run to check code-functionality, preferably automated unit-tests, coverage may be minimal.
- Git repo
- Seperate readme with instructions

### Maintenance effort:
- Medium

### Planned future use:
- Reuse is expected by the creator, others may be interested in reusing it as well
---
## Level 4: full-fledged libary with both internal and external use
### Description:
A library that is expected to be reused both internally by the project as well as externally by others.

### Requirements:
- Organized file-structure, seperation of functionalities
- Basic codestyle, naming conventions
- Inline comments explaining complicated business logic (e.g. nested loops)
- Automated unit-tests with proper coverage
- Git repo
- Proper processes for deployment, maintenance, and code-quality have been set in place
- Code review by 2nd developer whenever possible
- Check for vulnerabilities when applicable
- Seperate readme with instructions and full documentation of functionality
- Basic UX is handled when applicable

### Maintenance effort:
- High, possibly requires external help depending on the level of professionalism expected, especially when specific specialist skills are needed (i.e. when a pen-test needs to be done)