##### Table of Contents  
* [Release] (#release)
  * [Schedule](#schedule)
  * [Source Release](#sourcerelease)
  * [Binary Release](#binaryrelease)
  * [Ozone-Wayland developers- Tagging a Release](#taggingrelease)
  * [Working with Ozone-Wayland Release branch](#releasebranch)

<a name="release"/>
# Release 
We will perform a release every six weeks. Theoretically, this is to make a release every time Chromium makes a stable release (which is every six weeks). For now, we plan to do only major releases and no minor releases(Unless really needed). We have a milestone attributed to every release, this can be used to follow the fixes/features in our [issue tracker](https://github.com/01org/ozone-wayland/issues?milestone=1&state=open).

At this given point, we plan to only have beta and stable channel. You can read more 
information about release channels [here](http://www.chromium.org/getting-involved/dev-channel)

<a name="schedule"/>
# Schedule

2013
<table>
  <tr>
    <td>Release</td>
    <td>Date(Thursday of the week)</td>
    <td>MileStone</td>
  </tr>
  <tr>
    <td>33</td>
    <td>Dec 19th</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=1&state=open">
      <div style="height:100%;width:100%">
        Santa
      </div>
      </a>
    </td>
  </tr>
</table>
2014
<table>
  <tr>
    <td>Release</td>
    <td>Date(Thursday of the week)</td>
    <td>MileStone</td>
  </tr>
  <tr>
    <td>34</td>
    <td>Feb 20th</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=2&state=open">
      <div style="height:100%;width:100%">
        Valentine
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>35</td>
    <td>April 3st</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=3&state=open">
      <div style="height:100%;width:100%">
        Easter
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>36</td>
    <td>May 15th</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=4&state=open">
      <div style="height:100%;width:100%">
        Spring
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>37</td>
    <td>Jun 26rd</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=5&state=open">
      <div style="height:100%;width:100%">
        Summer
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>38</td>
    <td>Aug 21th</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=6&state=open">
      <div style="height:100%;width:100%">
        Harvest
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>39</td>
    <td>Oct 2nd</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=7&state=open">
      <div style="height:100%;width:100%">
        Autumn
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>40</td>
    <td>Nov 13th</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=8&state=open">
      <div style="height:100%;width:100%">
        ThanksGiving
      </div>
      </a>
    </td>
  </tr>
</table>

<a name="sourcerelease"/>
## Source Release

We do a pre-release tag on the above-mentioned dates. The pre-release will be done with tip of the **master** on that given day. Next, few days will be more of a testing period and ensuring a stable release. At this point, stable means an at-least to be able to launch the browser and no new regressions. Once ready, we tag the release. The release tag may happen with same commit as pre-release tag or another depending on any issues found during testing phase. One should be able to download the source code tar ball from [release section] (https://github.com/01org/ozone-wayland/releases).

Every release has notes containing the following information:
 
1. Release and milestone information.
2. Supported Mesa and Wayland version. 
3. Bugs fixed in release. 
4. New features supported. 
5. Contributor names. 

Before upgrading any existing release, please [*read*] (http://www.chromium.org/getting-involved/dev-channel#TOC-What-should-I-do-before-I-change-my-channel-) this.

<a name="binaryrelease"/>
## Binary Release

As stated earlier, we don't intend to provide any binary release. Nevertheless, one can find Chromium-Wayland binaries for certain distributions here. The main aim with this is for getting feedback from individuals. **Use it at your own risk**. These will be generated from the source package tagged for a particular release. The name of source and corresponding binary tarball will be the same. Binaries can be downloaded from [here](https://01.org/ozone-wayland/downloads)

<a name="taggingrelease"/>
## Ozone-Wayland developers- Tagging a Release

TODO: Add instructions to tag/pre-release tag using command line.

A good starting point is to read GitHub documentation related to making [releases](https://help.github.com/categories/85/articles)

One need to follow these steps for tagging a new release:

1. Cr[etrunko@localhost src]$ tsocks git svn fetch svn_$BRANCH
Rebuilding .git/svn/refs/remotes/origin/1809/.rev_map.4ff67af0-8c30-449e-8e8b-ad334ec8d88c ...
r247399 = 7356360ed5cf7926ea387f51813469f7e6a896f5
r247401 = 75989b2356b325c66af99ed49438fde4f6c1acfd
r247640 = de7c7c58f1fb9dcd4b706d4f578c41c7f50f7a06
r247643 = f9d72a2c6700e0e4a4fb7d17ca5b9203f5500bcd
eate a release branch from tip of **master** branch and do a pre-release tag. One can do this directly in GitHub release section. For tag version provide the output of the command ./chrome --version. For release title provide 'Chromium Wayland Browser + tag version'. Check **This is a pre-release** option.
2. Test for any regressions.
3. If any additional changes needed from the Ozone - Wayland side, push the changes to release and master branch. Any changes needed from chromium side, add them into patches and push them to **release branch** only.
4. Tag release. If nothing has changed from pre-release tag version, edit the pre-release tag and uncheck **pre-release** option. If we had pushed more changes into the release branch, tag tip of **release branch**(similar to 1 but **don't** select **pre-release** option).
5. Delete any pre-release tags. 
6. Generate binaries from source package and upload them to 01.org. There's [a simple hack](https://github.com/01org/ozone-wayland/blob/master/tools/export-chromium-browser-binary.txt) for preparing the binary, where it shows how to create a tarball from the build directory that excludes a few files.

<a name="releasebranch"/>
## Working with Ozone-Wayland Release branch
These instructions assume Ozone-Wayland environment has already been setup.

Edit your .gclient and set:
  "managed": False,

Note: When working with Ozone-Wayland Master, we need managed to be True but with Release branch it needs to be False.


<pre>
cd ~git/chromium # (Your top level directory).
gclient sync --with_branch_heads
cd src/

BRANCH=1809 # Branch number of the release. One can find this information as part of release notes.
git config --replace-all svn-remote.svn_$BRANCH.url http://src.chromium.org/chrome
git config --replace-all svn-remote.svn_$BRANCH.rewriteRoot "svn://svn.chromium.org/chrome"
git config --replace-all svn-remote.svn_$BRANCH.rewriteUUID "0039d316-1c4b-4281-b951-d872f2087c98"
git config --replace-all svn-remote.svn_$BRANCH.fetch branches/$BRANCH/src:refs/remotes/origin/$BRANCH
echo "ref: refs/remotes/branch-heads/$BRANCH" > .git/refs/remotes/origin/$BRANCH
git svn fetch svn_$BRANCH

git checkout -b branch_$BRANCH origin/$BRANCH # Checkout Release branch.
git config branch.branch_$BRANCH.merge refs/heads/$BRANCH # Make git-cl happy.
git config branch.branch_$BRANCH.remote branch-heads

cd .. # (cd to top level directory)

gclient sync # Checkout all submodules at their branch DEPS revisions.
./src/ozone/patches/patch-chromium.sh # Apply Ozone-Wayland specific patches.
</pre>