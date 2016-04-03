## Code Style Guide(s)
* Please comment your code appropriately.

### JavaScript

* Use ES6 Syntax. In particular...
* Use `const` and `let`, not `var`
* Use arrow functions
* Store references to functions as values instead of using the `function` keyword., Ie:

  ```javascript
  const foo = (bar) => 'baz'; // <-- yes!
  function foo(bar){ return 'baz'; } // <-- no! 
  ```
* use `import` and `export` instead of `module.exports = ...` and `require` statements
* use string templates instead of concatenation operators
* use semicolons


## General

* You are responsible for finding QA and arranging for them to test your story.
* Before you start a story, kick it off with the author, as well as a subject matter expert.
* After you finish a story, it must be desk checked with your arranged QA as well as one other person.

## Git practices
#### Commit messages
    #[M (If from Mingle)][Story/Issue number] - [Committer Initials]/[Pair Initials] - [Message]\n
    \n
    - [Commit details]
    - ...
* An M should prefix the story or issue number if it comes from the team Mingle.
* Messages should be in present-tense imperative (i.e. Add a README).
* There must be a line of blank space between the first commit line and the body of the commit.
* In some cases, if there is no story or issue for a commit (e.g. the commit only contains refactoring), you may ignore the story number.
* Example:
```
    #M124 - [BM/AD] - Do this thing

    - Add thing
    - Remove thing
    - Modify thing
```

#### Branching strategy
We are using the common forking git workflow. (Detailed description can be found [here](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow).)
Basic details:
- Contributor creates a fork of the master repo.
- Contributor merges changes back into the master repo through pull requests.
- Code handoffs can occur by adding another contributor's fork as a remote and fetching.
- There will be no feature branches on the master repo; there may be feature branches on forks.


## Proposed plan for managing react-native dependency
In order to use a stable react-native version while also implementing our own changes to react-native, we forked facebook/react-native to whereat/react-native. Then we pointed the whereat-native react-native dependency to the whereat/react-native current stable version branch (0.20) in the package.json:
```
# package.json in whereat/whereat-native
    "dependencies": {
        "react-native": "whereat/react-native#0.20-stable"
    }
```

When react-native changes need to be made:
### Setup
* Refer to react-native’s [contribution guide](https://github.com/facebook/react-native/blob/master/CONTRIBUTING.md) and [testing guide](https://facebook.github.io/react-native/docs/testing.html)
* Fork react-native on user’s personal account
  * Clone the fork: `git clone git@github.com:{username}/react-native.git`
  * Create a remote for whereat: `git remote add whereat git@github.com:whereat/react-native.git`
  * Set up a branch to track whereat/react-native{stable-branch}: 
```
git fetch whereat 0.20-stable
git checkout -b 0.20-stable whereat/0.20-stable
```

### Development
* Implement new feature on new branch from master, make sure tests pass
```
git checkout master
git checkout -b branch-name
// do the work, commit
```

### Pushing Changes
* Rebase with local stable branch with whereat-native stable branch
```
git checkout 0.20-stable
git rebase whereat/0.20-stable
```
* Cherry-pick the new commits onto the current stable branch
```
// picks commits on branch-name that have been added on top of master
git cherry-pick master..branch-name
```
* Make sure tests pass, either locally or on Facebook’s react-native CI
```
./scripts/objc-test.sh
flow check && npm test -- '\/Libraries\/'
./scripts/e2e-test.sh
```
* Submit two pull requests: 
   * {personal_account}/react-native:{stable-branch} into whereat/react-native:{stable-branch}
   * {personal_account}/react-native:master into facebook/react-native:master
* Merge pull request to whereat/react-native

### Updating whereat/react-native
When Facebook releases a new react-native version:
* Make sure the new version has our pull requests merged
* Rebase whereat/react-native with facebook/react-native
* Point whereat-native react-native dependency to whereat/react-native fork the new stable version branch
```
# Example package.json
    "dependencies": {
       "react-native": "whereat/react-native#{NEW-STABLE-VERSION}-stable"
    }
```