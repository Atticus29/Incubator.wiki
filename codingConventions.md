Note that these conventions are meant to be guidelines rather than hard and fast rules. The more guidelines that are followed, the more likely code is to be readable and useable by others. Most of these conventions are lifted from: 
Martin, Robert C. Clean Code: A Handbook of Agile Software Craftsmanship (Kindle Locations 1511-1513). Pearson Education. Kindle Edition. 

# Naming

1. Name variables in camelCase. You should name variables with the care that you name your firstborn child. Is there a more informative name you could use? Use it! Too long? That's ok- that's what IDEs are for!
2. Name objects and variables as nouns.
3. Name methods/functions as verb phrases (e.g., getThisCoolObject, stopTheServer, etc.)
4. Use context when helpful (e.g., adding prefixes like addrFirstName, addrLastName)
5. Avoid using CS jargon when naming things. It's ok to use domain-specific names (e.g., invoiceItem, geneName)


# Compartmentalize/Modularize

1. Keep methods really small (<20 lines is a good rule of thumb). A method should only be a handful of lines long. If it's longer, this is an indication that it should be broken into submethods. A method should do ONE THING.
5. Keep classes pretty small as well. Classes should be cohesive (meaning that many of the methods should include many of the properties). If they don't, this may be an indication that subclasses can be created.
6. Open-closed principle (OCP): software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification.
7. Methods should take as few arguments as possible. A method that takes no arguments is ideal, one is totally normal, two is ok but sometimes very sensible, e.g. add(x,y). Three should be rare, and more than three screams for a refactor.
8. Avoid side effects: functions shouldn't do weird secret things that their names don't describe.

# Testing
1. Follow the principles of Test-Driven Design (see below).
6. TEST EVERYTHING. Refactoring without full coverage tests to detect breaks is a recipe for code rot because, absent test coverage, it makes people hesitant to refactor.
7. The job is not done once the program works. Refactor, refactor, refactor.

# Error handling
1. Prefer exceptions to returning error codes. 
2. Avoid returning nulls (throw exceptions instead).
3. Use try-catch statements to help separate error-processing code from the things-are-going-along-well code.
4. If the keyword try exists in a function, it should be the very first word in the function and that there should be nothing after the catch/finally blocks.
5. Extract the bodies of try and catch into their own functions.


# Comments
1. Avoid comments whenever possible. If the intent of the code is not clear from the code itself, this is an indication that variable and method names should change and/or that something should be refactored.
2. There are some rare occasions when commenting is warranted or useful (e.g., when the intuitive thing to do didn't work), but almost all of these exceptions explain WHY the code is the way it is vs. HOW it works.

# Workflow/Version tracking
1. Work on one thing at a time. Only commit one thematic change at a time.
9. Commit often.
10. Never work from the master branch.