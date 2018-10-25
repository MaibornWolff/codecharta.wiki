#WIP
![flowchart](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/wiki_sonar.scm.png)
## Prerequisites
* npm
* git
* Java installed and correctly configured
* bash or similiar

## Getting the Sonarqube data
* install the latest analysis tools globally `npm i -g codecharta-analysis`
* generate visualization data from our CodeCharta Sonarqube analysis `ccsh sonarimport -o sonar.json https://sonarcloud.io de.maibornwolff.codecharta:visualization`. A new file named sonar.json should appear in your working directory. This file can be opened in our visualization tool.

## Getting SCM Log Data
* Clone the repository `git clone https://github.com/MaibornWolff/codecharta.git` and navigate to it `cd codecharta`
* Generate a git log file `git log --numstat --raw --topo-order > ../log.txt` and navigate back `cd ..`. You should now see a codecharta folder, a sonar.json file and a log.txt file.
* Parse the log file `ccsh scmlogparser log.txt --input-format GIT_LOG_NUMSTAT_RAW -o git.json`. You should now see an additional git.json which can already be visualized with our visualization tool.
* Since the git log does not know the project name we need to open git.json and change the projectName to "de.maibornwolff.codecharta:visualization" and save the file

## Merging sonar.json and git.json
* run `ccsh merge --leaf sonar.json git.json > merge.json` which should result in a merge.json file which includes data from both, Sonar and git. You can use the visualization tool to visualize it.
