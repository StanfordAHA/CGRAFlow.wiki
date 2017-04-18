# Projects
* [Halide_CoreIR](https://github.com/jeffsetter/Halide_CoreIR.git)
* [CoreIR](https://github.com/rdaly525/coreir.git)
* [CGRAMapper](https://github.com/StanfordAHA/CGRAMapper.git)
* [CGRAGenerator](https://github.com/StanfordAHA/CGRAGenerator.git)
* [smt-pnr](https://github.com/cdonovick/smt-pnr)

# Directly Responsible Individual (You!)
If you merge changes into the master branch of one of the above repos, you are **directly responsible** for ensuring that the CGRAFlow Travis badge stays green.  If you introduced a bug in your changes, fix it. If you changed your API, delegate the responsibility to the appropriate project/team/individual.

# Workflow
How to sleep easy at night knowing that you didn't break the master branch.

1) Create a branch for every new feature, bug fix, or refactor. Examples:
```bash
git checkout -b feature/line-buffers
git checkout -b bugfix/off-by-one-error
git checkout -b refactor/python-api
```
2) Write a test (preferably more than one)
3) Make the test(s) pass
4) Create a branch on the CGRAFlow repository and edit the `.travis.yml` script to check out your branch. Example:
```diff
-  - git clone https://github.com/cdonovick/smt-pnr
+  - git clone -b <branch_name> https://github.com/cdonovick/smt-pnr
```
5) Open a pull request from your new branch to the master branch of the CGRAFlow repository.
6) Ensure that the Travis build passes with your branch. If it fails due to another project (i.e. you changed your API), notify them (github issues, slack, in person).  
  **NOTE:** They will need to follow these same steps, **except** they can use your existing branch on the CGRAFlow repository and update the script to checkout their new branch.
7) Open a pull request to your master branch with at least one reviewer **that is not you**. Include a link to the pull request on the CGRAFlow repository with a passing Travis build.
8) Once the reviewer approves a PR, they should edit the .travis.yml of the CGRAFlow to revert back to checking out the master branch(es) of the subproject and increment the PR tracker file (this allows atomicity in pull requests, ask Lenny for further explanation, but this will eventually be moved to a script).

##### TODOs
Implement a script for steps 4, 5 and 8
