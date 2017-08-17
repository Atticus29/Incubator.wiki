1. Name variables in camelCase. You should name variables with the care that you name your firstborn child. Is there a more informative name you could use? Use it! Too long? That's ok- that's what IDEs are for!
2. Name objects and variables as nouns.
3. Name methods/functions as verb phrases (e.g., getThisCoolObject, stopTheServer, etc.)
4. Keep methods really small. A method should only be a handful of lines long. If it's longer, this is an indication that it should be broken into submethods. A method should do ONE THING.
5. Keep classes pretty small as well. Classes should be pretty cohesive (meaning that many of the methods should include many of the parameters). If they don't, this may be an indication that subclasses can be created.
5. Follow the principles of Test-Driven Design (see below).
6. TEST EVERYTHING. Refactoring without full coverage tests to detect breaks is a recipe for code rot because, absent test coverage, it makes people hesitant to refactor.
7. The job is not done once the program works. Refactor, refactor, refactor.
8. Work on one thing at a time. Only commit one thematic change at a time.
9. Commit often.
10. Never work from the master branch.