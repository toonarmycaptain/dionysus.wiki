## Branch descriptions  
Currently we have several semi-permanent branches. This list will be updated periodically, but will hopefully serve as a guide to where PRs should be directed.

[master](https://github.com/toonarmycaptain/dionysus/tree/master)  - Ideally no direct commits. Current release/release candidate. 
- [development](https://github.com/toonarmycaptain/dionysus/tree/development)  
  General development branch. General PRs, improvements, fixes. Branches for new features based on this branch. 
  Hope is for PRs, features, bugfixes to be committed with tests. 
    - [avatar_processing](https://github.com/toonarmycaptain/dionysus/tree/avatar_processing)  
      Self explanatory. Development of features related to accepting user avatars and using them within dionysus.
    - [image_creation](https://github.com/toonarmycaptain/dionysus/tree/image_creation)  
      Creation of chart images.   

- Codebase improvements and maintenance.
    - [new_test_coverage](https://github.com/toonarmycaptain/dionysus/tree/new_test_coverage)  
      Ideally new features will be committed with tests, but this branch is for adding new test coverage/improving existing tests, and eventually full integration tests.
      Will be rebased on [development](https://github.com/toonarmycaptain/dionysus/tree/development) branch regularly, preferably before big PRs.  
      Suggest basing own branch on [development](https://github.com/toonarmycaptain/dionysus/tree/development) before making PR here, to ensure new coverage works with existing repo state.   
    - [new_CI_coverage](https://github.com/toonarmycaptain/dionysus/tree/new_CI_coverage)
      Experiment with setup or reconfiguration CI tools before pushing to main branches.

