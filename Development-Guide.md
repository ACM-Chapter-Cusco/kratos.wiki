# Development Document

This guide is the starting point before start contributing to the project.

---

## Branching Strategy

Branching strategy determines how team approaches code branching.

### Development

To development a task or feature, a `new branch` must be created from the `main branch` and all changes must be made in that new branch.

```
dev branch             +----A---B---C---D-- (created)
                      /              
main            -----+---E---F---G--
```

### Bug Fix 

To fix a bug, a `new branch` must be created from the `main branch` and the bug must be fixed in that new branch.

```
fix branch             +----A---B---C---D-- (created)
                      /              
main            -----+---E---F---G--
```

### Merge

To merge a `development` or `bug fix `branch, we will use `Squash Merge` which means that all commits made in any of these branches will be included as a single commit in the main branch.

```
dev/fix branch             +----A---B---C---D--  (deleted)
                          /                /
main                -----+----------------+----E--
```



---

## Pull Requests

Every change that is made to the main branch, even the smallest one, requires a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request#creating-the-pull-request). This is in order to track and control everything that is happening.

### Commits

[Commits](https://git-scm.com/docs/git-commit) must be prefixed with a type, which consists of a noun followed by the optional scope and required terminal colon and space.

```
<type>(<scope>): <summary>
````

Example:

```
fix: remove confirmation message
^--^ ^-------------------------^
|    |
|    +-> Commit summary in present tense
|
+------> Commit type
```

The `type` can be one of the following nouns:

- `feat`: Introduces a new feature
- `fix`:  Patches a bug
- `docs`: Changes to the documentation
- `style`: Formatting, missing semi colons, etc
- `refactor`: Refactoring production code
- `test`: Adding missing tests, refactoring tests
- `chore`: Updating grunt tasks

Note that the `scope` is optional and can  about the commit.

### Pull Request Title

The [Pull Request title](https://git-scm.com/docs/git-commit) will be the first commit added to your development branch, so you should include in this commit a summary of what is being done in the request.

Example:

```
fix: remove confirmation message
```

### Pull Request Description

Use the [Pull Request description](https://git-scm.com/docs/git-commit) as an opportunity to set the reviewer up for a review they will want to do, a review they will know how to review. Here you will get to explain what you have done, why you have done it, and how to prove it is ready to be merged into the main.

Also link a pull request to an issue by using a supported [keyword](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword) in the pull request's description: `close`, `fix`, `resolve`, etc

Example:

```
Remove confirmation message as it is no longer used      |--> Clear description of the changes made

Close #1                                                |--> Reference to the issue
```

### Reviews

It is a good practice to have collaborative review, so [Pull Requests should have at least one reviewer on the team](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/requesting-a-pull-request-review). This does not mean that you cannot add multiple reviewers.

---

## Coding

### Code style

We must follow good practices for making clean code. A guide can be the [Clean Code book](https://gist.github.com/wojteklu/73c6914cc446146b8b533c0988cf8d29).

### Testing

For now it is not mandatory but it should be important to cover the functionalities minimally with [Unit Tests](https://aws.amazon.com/what-is/unit-testing/#:~:text=A%20unit%20test%20is%20a,developer's%20theoretical%20logic%20behind%20it.).

---
## Releases

A software release is a set of changes that updates or adds new functionality to a software product or service. There are a few different types of releases, which we can delineate based on the purpose they serve, their scope, and impact on users:

1. **Major releases**: typically introduce new software or an updated version of the software with new features and functionality.
2. **Minor releases**: Minor releases usually introduce bug fixes or performance enhancements, and are sometimes referred to as patch releases.
3. **Emergency releases**: Emergency releases are unplanned, urgent software updates that address a critical issue.

### Release Notes

Organized commits make it very easy to have [Release Notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes#creating-automatically-generated-release-notes-for-a-new-release), which is very important because:

1. Automatic generation of `CHANGELOGs`.
2. An easy way to determine a semantic version bump, based on the types of commits made.
3. Efficient communication about the nature of changes to teammates and other stakeholders.
4. Making it easier for people to contribute, by allowing them to explore a more structured commit history.

Example:

```
What's Changed

- fix(login): adjusts auth configuration
- feat: adds user profile section
- chore: move user component to new file

Full Changelog: v1.0.0...v1.0.1
```

---

### Semantic Version

[Semantic versioning](https://semver.org/) (also known as SemVer) is a versioning system which is in the form of: 

```
<Major>.<Minor>.<Patch>
```

1. **Major**: The major version should increase when we’ve introduced new functionality that is a breaking change i.e increase the value of the third digit.

2. **Minor**: We should increase our minor version when we’ve introduced new functionality in a backward compatible manner i.e increase the value of the middle digit and reset last digit to zero.

3. **Patch**: Under the SemVer specs, we reserve patch changes for backward compatible bug fixes i.e increases the first digit and reset middle and last digits to zero.

Additional labels for pre-release and build metadata are available as extensions to the SemVer format. For example, to mark a package as a pre-release, we must add a hyphen then the pre-release label, which can be a dot-separated identifier, e.g. `1.0.0-beta` tells us that this project is a pre-release version of `1.0.0` labeled `beta`. A pre-release label indicates that this version is unstable and has a high risk if we use it. When considering version precedence, a pre-release version is always of lower precedence than the normal version.
