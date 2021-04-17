# Branches

Only one branch will be used called _master_. In addition, local branches will be created when necessary, but they will not be pushed to Github.

# Commits

Commit messages should follow this template:
```
[tag] Commit title

Optional body message
```

In addition, should follow these orders:
* The commit title length should not be higher than 72 characters (including tag)
* The tag must be one of the following:
  - **config**: Indicates that the commit changes some configuration parameter of development environment (Git, Travis, Makefile, ...)
  - **doc**: Indicates that the commit changes or add some documentation.
  - **feat**: Indicates that the commit adds a new feature or extends an existing one.
  - **fix**: Indicates that the commit fixes a bug.
  - **hdw**: Indicates that the compatible hardware has changed.
  - **ml**: Indicates that the commit changes the machine learning technique used.
  - **training**: Indicates that the commits changes the model training code or some of its configuration parameters (eg. some of the features like _mean_aX_, ...), but without changing the machine learning technique itself.
  - **refactor**: Indicates that the code has been refactored, without modifying its behaviour.
  - **test**: Indicates that the commit adds, modifies or fixes some tests.