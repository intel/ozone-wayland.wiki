##### Table of Contents  
* [Release] (#header2)
  * [Branch Points](#header21)
  * [Source Release](#header22)
  * [Binary Release](#header23)

<a name="header2"/>
# Release 
We will do a release every six weeks. Theoretically, this is to make a release every time Chromium makes a stable release (which is every six weeks). For now, we plan to do only major releases and no minor releases. We have a milestone attributed to every release, this can be used to follow the fixes/features in our [issue tracker](https://github.com/01org/ozone-wayland/issues?milestone=1&state=open).

<a name="header21"/>
# Branch Points

2013
<table>
  <tr>
    <td>Release</td>
    <td>Date(Thursday of the week)</td>
    <td>MileStone</td>
  </tr>
  <tr>
    <td>33</td>
    <td>Dec 19th, 2013</td>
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
    <td>Feb 20th, 2014</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=2&state=open">
      <div style="height:100%;width:100%">
        Valentine
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>33</td>
    <td>Dec 19th, 2013</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=1&state=open">
      <div style="height:100%;width:100%">
        Santa
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>33</td>
    <td>Dec 19th, 2013</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=1&state=open">
      <div style="height:100%;width:100%">
        Santa
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>33</td>
    <td>Dec 19th, 2013</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=1&state=open">
      <div style="height:100%;width:100%">
        Santa
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>33</td>
    <td>Dec 19th, 2013</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=1&state=open">
      <div style="height:100%;width:100%">
        Santa
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>33</td>
    <td>Dec 19th, 2013</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=1&state=open">
      <div style="height:100%;width:100%">
        Santa
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>33</td>
    <td>Dec 19th, 2013</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=1&state=open">
      <div style="height:100%;width:100%">
        Santa
      </div>
      </a>
    </td>
  </tr>

  <tr>
    <td>33</td>
    <td>Dec 19th, 2013</td>
    <td>
      <a href="https://github.com/01org/ozone-wayland/issues?milestone=1&state=open">
      <div style="height:100%;width:100%">
        Santa
      </div>
      </a>
    </td>
  </tr>
</table>
Release Date(Thursday of the week)  MileStone
34	Feb   20th, 2014            Valentine
35	April 3st, 2014             Easter
36	May   15th, 2014            Spring
37	Jun   26rd, 2014            Summer
38	Aug   21th, 2014            Harvest
39	Oct   2nd, 2014             Autumn
40	Nov   13th, 2014            ThanksGiving

<a name="header22"/>
## Source Release

We do a pre-release tag on the above-mentioned dates. The pre-release will be done with tip of tree on that given day. Next, few days will be more of a testing period and ensuring a stable release. At this point, stable means at-least to be able to launch the browser and no new regressions. Once ready, we tag the release. The release tag may happen with same commit as pre-release tag or another depending on any issues found during testing phase. One should be able to download the source code tar ball from [release section] (https://github.com/01org/ozone-wayland/releases) of our repo. 

Every release has notes containing the following information:
 
1. Milestone information. 
2. Bugs fixed in release. 
3. New features supported. 
4. Contributor names. 

Before upgrading any pre-existing release, we recommend [reading] (http://www.chromium.org/getting-involved/dev-channel#TOC-What-should-I-do-before-I-change-my-channel-) this.

<a name="header23"/>
## Binary Release

We don't intend to support any binary release. However, for developers/individuals interested in giving feedback we provide binaries for certain distributions. **Use it at your own risk**. These will be generated from the same released source package. The name of source and corresponding binary tarball will be the same. Binaries can be downloaded from [here](https://01.org/ozone-wayland/downloads)
`