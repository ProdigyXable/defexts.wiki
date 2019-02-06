Defexts contains real-world bugs from public GitHub projects.
**With our available processing power, it was infeasible to test or even search every commit across every project for its suitability within Defexts.**
Below describes the search criteria + constraints we used to limit the final number of commits.

## Repair-related Keywords
Since the goal of Defexts is to include bugs and their patches, we decided to constrain the search space by looking for program repair related keywords in the commit title or commit description.
These keywords are as follows (all case insensitive): `error, fix, issue, problem, remove, repair, solve`

Commits which did not include any of these keywords in the commit title or commit description were excluded from Defexts.

## Language-specific Files
As part of the search process, we only include commits which modified JVM specific files.
We filter based on this criteria to ensure any potential bugs are rooted in some JVM language, as opposed to build system errors. 
The current Defexts version allows modifications of sources files in the four most prominent JVM languages, Java, Scala, Kotlin, and Groovy. 
We exclude commits which modify any file not ending in the following file extensions: `.kt, .kts, .groovy, .java. scala`.
These correlate to the following JVM languages:
* `Scala` - .scala
* `Java` - .java
* `Kotlin` - .kt, .kts
* `Groovy` - .groovy

## Including Modifications for Source Files and Test Files

## Source File Constraints
## Test Files Constraints
## Modified File Constraints
## Build System Constraints