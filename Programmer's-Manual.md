This document should describe:

* How to get to the editor
* What you can and can't do from the editor and from the client
* How the command parser works; in depth
* How verbs are searched for; in depth
* The context variables available to verb code
* Finding objects
* Built in attributes
* Properties
* Built in functions
* Adding verbs

It should not be specific to any database, but should include examples from the example database.

The Command Parser
------------------

The command parser in room.js is pretty basic; this is how it works step by step:

1. It takes the first word in your command and treats that as the `verb`.
2. It reads the rest of the command and looks for prepositions like `at`, `in`, `inside of`.
3. Everything to the left of the preposition is considered the `direct object`.
4. Anything to the right is considered the `indirect object`.

Examples:

* `look`
 * verb: `look`
* `examine the sword`
 * verb: `examine`
 * direct object: `the sword`
* `take the sword from the stone`
 * verb: `take`
 * direct object: `the sword`
 * preposition: `from`
 * indirect object: `the stone`

Verbs
-----

Verbs are the actual actions that you want your player to perform. They are attached to objects in the world, and are found (and then executed) after you enter a command. The order and scope in which verbs are searched for is described below.