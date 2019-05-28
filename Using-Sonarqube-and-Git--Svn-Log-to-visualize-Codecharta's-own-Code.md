![flowchart](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/Untitled%20Diagram.svg)

## Prerequisites
* npm
* git or svn
* Java installed and correctly configured
* bash or similiar

## Getting the Sonarqube data
* Install the latest analysis tools globally `npm i -g codecharta-analysis`
* Generate visualization data from our CodeCharta Sonarqube analysis `ccsh sonarimport -o sonar.cc.json https://sonarcloud.io de.maibornwolff.codecharta:visualization`. A new file named *sonar.cc.json* should appear in your working directory. 

This file can already be opened in the [visualization](https://maibornwolff.github.io/codecharta/visualization/app/index.html?file=codecharta.cc.json). If you want the information from the SCM log we need to continue a bit...

## Getting SCM Log Data

### Git
As the Codecharta project is managed using git, we want to analyze its git meta data:
* Clone the repository `git clone https://github.com/MaibornWolff/codecharta.git` and navigate to it `cd codecharta`
* Generate a git log file `git log --numstat --raw --topo-order > ../git.log` and navigate back `cd ..`. file and a *git.log* file.
* Parse the log file `ccsh scmlogparser git.log --input-format GIT_LOG_NUMSTAT_RAW -o git.cc.json -p de.maibornwolff.codecharta:visualization`. A new file named *git.cc.json* should appear in your working directory. 

### SVN 
In case your project, which you want to analyse, is managed using SVN (Subversion) you can also get SVN-meta-data:
* Navigate to your svn project `cd <my_svn_project>`
* Create a svn log file using `svn log --verbose > ../svn.log` and navigate back `cd ..`
* Parse the log file `ccsh scmlogparser svn.log --input-format SVN_LOG -o svn.cc.json`

You should now see a codecharta folder, a *sonar.cc.json* as well as the *git.cc.json* or *svn.cc.json*. All three `cc.json`-files can be visualized separately with our [visualization](https://maibornwolff.github.io/codecharta/visualization/app/index.html?file=codecharta.cc.json) tool, but we can also merge those to one file...

## Merging sonar.cc.json and git.cc.json/svn.cc.json
Run the appropriate merge command, which should result in a *merge.cc.json* file including data from both, Sonar and the appropriate SCM tool (Git or SVN):

* For git: `ccsh merge --leaf sonar.cc.json git.cc.json > merge.cc.json`
* For svn: `ccsh merge --leaf sonar.cc.json svn.cc.json > merge.cc.json`

You can use the [visualization](https://maibornwolff.github.io/codecharta/visualization/app/index.html?file=codecharta.cc.json) to open *merge.cc.json* and see the combined result of the Sonarqube and SCM data.