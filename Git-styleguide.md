## Branch

[![gitflow](http://nvie.com/img/git-model@2x.png)](http://nvie.com/posts/a-successful-git-branching-model/)

## Commit

### The reasons for these conventions

- Automatic generating of the changelog
- Provide better information when browsing the history

### Format of the commit message

```diff
<type>(<scope>): <subject>

<body>

<footer>
```

#### `<type>` values

| Commit `<type>`                                    |
| -------------------------------------------------- |
| :tada: Initial Commit                              |
| :bookmark: Version Tag                             |
| :sparkles: New Feature (feat)                      |
| :bug: Bugfix (fix)                                 |
| :lock: Security Fix                                |
| :card_index: Metadata                              |
| :recycle: Refactoring (refactor)                   |
| :books: Documentation (docs)                       |
| :globe_with_meridians: Internationalization (i18n) |
| :wheelchair: Accessibility                         |
| :racehorse: Performance                            |
| :art: Cosmetic (style)                             |
| :wrench: Tooling                                   |
| :rotating_light: Tests (test)                      |
| :hankey: Deprecation                               |
| :wastebasket: Removal                              |
| :construction: Work In Progress (WIP)              |
| :back: Revert (revert)                             |
| :octocat: Maintain (chore)                         |

#### Message `<body>`, `<subject>`

Uses the imperative, present tense: "change" not "changed" nor "changes".

#### Message `<footer>`



##### Referencing issues

- https://help.github.com/articles/autolinked-references-and-urls/
- https://help.github.com/articles/closing-issues-using-keywords/

## Generating `CHANGELOG.md`

List of all subjects since last release

```bash
git log <LAST_TAG> HEAD --pretty=format:%s
```

New features in this release

```bash
git log <LAST_RELEASE> HEAD --grep feat
```

## Message template

```bash
cd ~
wget -c https://raw.githubusercontent.com/magnobiet/my-coding-style/master/.gitmessage
git config --global commit.template ~/.gitmessage
```

## Global .gitignore

```bash
cd ~
wget -c https://www.gitignore.io/api/windows,linux,macos,archives -O .gitignore_global
git config --global core.excludesfile ~/.gitignore_global
```

## References

- https://github.com/thoughtbot/guides/tree/master/protocol/git
- http://nvie.com/posts/a-successful-git-branching-model/
- https://github.com/petervanderdoes/gitflow-avh
- http://semver.org/
- https://chris.beams.io/posts/git-commit/
- https://karma-runner.github.io/1.0/dev/git-commit-msg.html
- https://github.com/dannyfritz/commit-message-emoji
- https://conventionalcommits.org/
