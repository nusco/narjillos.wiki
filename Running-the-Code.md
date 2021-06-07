To code Narjllos, you need:

* Git

* The [Java JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

* [Gradle 7](https://gradle.org/) or later. On my Mac, I installed it via Homebrew:

        brew install gradle

To get started with the source code:

1. The [source code](https://github.com/nusco/narjillos/) is on GitHub. Clone it.

2. You can generate project files for Eclipse with _gradle eclipse_, or for IntelliJ Idea with _gradle idea_.

3. Run the tests:

        gradle test

4. Run the program itself:

        gradle narjillos

5. Look at the current backlog with _gradle backlog_. (Also, _gradle bl_. If you're feeling really terse, _g bl_).

6. Use _gradle tasks_ to see a few additional tasks. Tasks that require additional arguments are easier to run via the _g_ script. For example:

        g dnabrowser --random

If you ever get stuck or have any questions, just contact me on GitHub, or open an issue.