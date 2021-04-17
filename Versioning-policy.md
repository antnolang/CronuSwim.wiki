Versioning in this project is managed automatically using [git tags](https://github.com/antnolang/CronuSwim/tags) and some automation scripts and tools ([travis.yml](https://github.com/antnolang/CronuSwim/blob/master/.travis.yml), [next_version.sh](https://github.com/antnolang/CronuSwim/blob/master/next_version.sh)).

Every time one or more commits are pushed to github, the corresponding git tag is created.

This versioning policy is inspired in [Semver](https://semver.org/). Given a version number MAJOR.MINOR.PATCH, increment the:
* **MAJOR** version when:
  - the software changes from development phase to some stable production phase (only from version 0 to version 1)
  - the compatible hardware changes [hdw]
  - the machine learning technique changes [ml]
* **MINOR** version when:
  - added new functionality or extended an existing one [feat]
  - changed the model training code or some of its configuration parameters [training]
* **PATCH** version in the other cases