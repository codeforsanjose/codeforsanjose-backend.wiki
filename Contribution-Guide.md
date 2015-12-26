## Direct contributors vs drive by contributors

Due to how the continuous integration solution (travis.ci) handles application secrets only repository contributors can create branches that are tested before they are merged into the `develop` branch. Because of this, forking workflow is slightly different; instead of forking into your account you create a branch based off of `develop` and keep the remote pointed at this repository.

The reason why this is done is because Travis CI sees branches of the repository as 'trusted'. It won't test incoming pull requests whose remote is not identical to the repository that is being tested. It does this for a good reason: any individual can submit a piece of code that prints environment variables from their account to this repository - exposing any keys/passwords we are using for testing.

Small contributions that aren't from a trusted contributor won't be tested automatically - but that's okay! If it's a large change set then we can merge it into its own branch and then merge it into `develop` if the tests on that branch pass.

## Versioning

This project will try its best to adhere to [semver](http://semver.org/) i.e, a codified guide to versioning software. When a new feature is developed or a bug is fixed the version will need to be bumped to signify the change. I use the [semver](https://github.com/flazz/semver) gem to help with bumping the version from the command line and composing releases.

While I fully support anyone to read through semver's documentation I'll give a quick tl;dr. This software is meant to be a framework used by other brigades. Because it's used by other brigades, those brigades have to know what each 'snapshot' (read: version) of our code does. Semver is meant to provide meaning behind a code by using three separate digits.

Major.Minor.Patch

A major version bump means that a massive change took place and that application will probably have to be redeployed because a *backwards incompatible* version was released. Example: A library => model relationship change which requires previous configuration options to become invalid.

A minor version is a *backwards compatible* addition or change to the core software. Most development activity will be this type of version bump. Example: A new feature or model.

A patch version is a *backwards compatible* bug fix or application configuration change.

Documentation doesn't require a version bump.

Before you push your code do a `semver inc <your type of change here>`.

## Change log

The link to the change log is [here](https://github.com/codeforsanjose/codeforsanjose/blob/develop/CHANGELOG.md). When you develop your feature or bug fix be sure to mark the change under the unreleased header. This is used later to compose a release.

```markdown
## Unreleased
- Example: I changed some foo because it needed more bar
```

## Example workflow:

1. Ensure that your copy is up to date:
```bash
# If you don't have the repository cloned already and are a direct contributor
git clone git@github.com:codeforsanjose/codeforsanjose.git
git checkout develop
git pull
```
```bash
# If you are not a direct contributor then you'll want to click on
# the fork button in the top right corner of this repository to create
# a copy under your GitHub account.
git clone git@github.com:<your username>/codeforsanjose.git
git checkout develop
git pull
```

2. Create a feature branch:
```bash
git checkout -b 'Feature/user_model'
# Do work
semver inc <major|minor|patch>
# Add sentence to change log.
git add <path to work>
git commit -m "a verbose explanation of what you did"
git push -u remote origin 'Feature/user_model'
```

3. Submit a pull request:
* If your push triggered a 'you just pushed...' message from GitHub then click on the the button provided by that pop up to create a pull request.
* If not, then create a pull request and point it to your branch.
* Make sure that you're attempting to merge into `develop` and not `production`.
* If you want to link the pull request to a Waffle.io card then write 'this work closes #<issue_number>' and Waffle will automatically link it.
* Get your code reviewed by another contributor. If there are no contributors who possess the same set of skills then get them to review it anyway but explain what the code does beforehand and why. Use it as an opportunity for discussion around the feature set, to transfer knowledge, and to possibly [rubber duck](https://en.wikipedia.org/wiki/Rubber_duck_debugging) your code.
* Hound CI will automatically style check your code. Fix the style violations that it spits out. Git commit/Git add/Git push.
* Once the code is reviewed then have your reviewer merge your code.

NOTE: Tests *must* pass in order for the code to be merged.

NOTE: Always do a `git pull` on `develop` before you start working to capture the latest changes.

## For flair

### Git flow
If you would like to use [git flow](http://danielkummer.github.io/git-flow-cheatsheet/) you are more than welcome to. I use it and it's pretty nifty. If you see a `Feature\` prefix on a comment then that is git flow automating branch creation. It does need more typing than just plain git so I suggest creating shell aliases for the commands.

### Git hooks
[Git hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) are just the best. For example, I use a git hook that appends the branch name for my feature or bug fix to my commits to better help find the commits related to that feature.

Follow the directions in the linked git hooks document and throw this into the `commit-msg` file if you want to append a branch name to a file:

```bash
#!/bin/sh
#
# Automatically adds branch name and branch description to every commit message.
#
NAME=$(git branch | grep '*' | sed 's/* //')
DESCRIPTION=$(git config branch."$NAME".description)

echo "$NAME"': '$(cat "$1") > "$1"
if [ -n "$DESCRIPTION" ]
then
   echo "" >> "$1"
   echo $DESCRIPTION >> "$1"
fi
```

### Squashing commits

This is more of a nitpick but it helps with finding a specific merge commit for a feature. It wraps up all the commits for a single branch so that it's just easier to find. I probably won't do this because I'm lazy but you're welcome to try out the style if you want. Here is a [guide](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html).