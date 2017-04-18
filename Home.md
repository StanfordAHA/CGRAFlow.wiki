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
4) Create a branch on the CGRAFlow repository and bump the commit of your submodule to the HEAD of your branch.
```bash
# In your repospitory
$ git rev-parse HEAD  # Prints the hash of the current commit
9c410e5857a5469c93b84b6494e23cb5a42ea4fb
$ cd path/to/CGRAFlow
$ git checkout -b subproject/update
$ git pull
$ cd coreir
$ git checkout 9c410e5857a5469c93b84b6494e23cb5a42ea4fb
$ cd ..
$ git commit -am "Bump <subproject> commit"
$ git push -u origin subproject/update 
```
5) Open a pull request from this branch to the master branch of the CGRAFlow repository.
6) Ensure that the Travis build passes. If it fails due to another project (i.e. you changed your API), notify them (github issues, slack, in person).  
  **NOTE:** They will need to follow these same steps, **except** they can use your existing branch on the CGRAFlow repository to bump their submodule commit.
7) Open a pull request to your master branch with at least one reviewer **that is not you**. Include a link to the pull request on the CGRAFlow repository with a passing Travis build.
8) Once approved, merge both open PRs.

##### TODOs
Implement a script for steps 4
