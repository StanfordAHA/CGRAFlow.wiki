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
4) Create a branch on the CGRAFlow repository.
```bash
git checkout -b <your_branch>
```
5) Edit the Travis script to checkout your branch.
```diff
-  - git clone https://github.com/cdonovick/smt-pnr
+  - git clone -b <your_branch> https://github.com/cdonovick/smt-pnr
```
6) Push this branch to Github to trigger a Travis build.
```bash
$ git push -u origin <your_branch>
```
7) Ensure that the Travis build passes. If it fails due to another project (i.e. you changed your API), notify them (github issues, slack, in person).  
  **NOTE:** They will need to follow these same steps, **except** they can use your existing branch on the CGRAFlow repository to bump their submodule commit.
8) Open a pull request to your master branch with at least one reviewer **that is not you**. Include a link to the pull request on the CGRAFlow repository with a passing Travis build.
9) Once approved, merge both open PRs.

##### TODOs
Implement a script for steps 4
