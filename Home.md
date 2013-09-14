##IRC: #ozone-wayland
------WORK IN PROGRESS------
## Developers
Instructions to set up development environment can be found in ReadMe file.

Get familiar with Git Hub and open an account. Useful pages:

   1. https://help.github.com/articles/set-up-git
   2. https://help.github.com/articles/fork-a-repo

Fork Ozone-Wayland as you're working master branch. We use GitHub's Pull Request mechanism to accept changes.

**Create Issue**:
  1. Start a [new issue](https://github.com/otcshare/ozone-wayland/issues).
  2. [Find an OWNER](http://dev.chromium.org/developers/owners-files) and discuss whether the issue 
     is valid.

     All project members are available on #ozone-wayland irc channel.

**Coding Style**:
  1. [Coding style is the same as chromium] (http://www.chromium.org/developers/coding-style)

**Commit-Message**:  
  1. First line should be summary not exceeding 50 characters.
  2. Second line should be a blank line.
  3. Than an Explanatory text with lines not exceeding 72 characters.

**Running Tests**:  

TODO

**Submitting Pull Requests**:
  1. Branch your repository, work on solution.
  2. When ready for review, in your browser go to your newly created branch of your Git-Hub repository and  click pull request. This will automatically reference ozone-wayland master branch to land your pull request.
  3. Get review from an OWNER, meaning an explicit **LGTM** and wait for owners to manage the merge.

## Owners
  1. Unless critical fix, nothing should go into master branch without review from **one** other OWNER.
  2. Ensure that latest code always builds.
  3. Ensure changes don't introduce any new regression and merge pull requests. Hopefully, we are able to
     soon run chromium tests and automate it. This should reduce the burden.
  4. Guarantee integrity of whole project together with other owners.

**Landing Pull Requests**:  

TODO

