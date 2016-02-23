## Code
* Please comment your code appropriately.

### JavaScript
* Must use `require('...')` instead of `import ... as ... from '...'`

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

* Create whereat/react-native fork
* Point whereat-native react-native dependency to whereat/react-native fork current stable version branch (0.20)

When react-native changes need to be made:
* Refer to react-native’s [contribution guide](https://github.com/facebook/react-native/blob/master/CONTRIBUTING.md) and [testing guide](https://facebook.github.io/react-native/docs/testing.html)
* Create/Use react-native on user’s personal account
* Implement new feature on master branch, make sure tests pass
* Cherry-pick the new commits onto the current stable branch (eg: 0.20-stable)
* Submit two pull requests: 
   * {personal_account}/react-native:{stable-branch} into whereat/react-native:{stable-branch}
   * {personal_account}/react-native:master into facebook/react-native:master
* Make sure tests pass, either locally or on Facebook’s react-native CI
* Merge pull request to whereat/react-native

When Facebook releases a new react-native version:
* Make sure the new version has our pull requests merged
* Rebase whereat/react-native with facebook/react-native
* Point whereat-native react-native dependency to whereat/react-native fork the new stable version branch
