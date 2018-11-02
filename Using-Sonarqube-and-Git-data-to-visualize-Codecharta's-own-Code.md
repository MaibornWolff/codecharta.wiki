#WIP
![flowchart](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/Untitled%20Diagram.svg)

## Prerequisites
* npm
* git
* Java installed and correctly configured
* bash or similiar

## Getting the Sonarqube data
* Install the latest analysis tools globally `npm i -g codecharta-analysis`
* Generate visualization data from our CodeCharta Sonarqube analysis `ccsh sonarimport -o sonar.json https://sonarcloud.io de.maibornwolff.codecharta:visualization`. A new file named *sonar.json* should appear in your working directory. This file can already be opened in the visualization. If you want the information from the SCM log we need to continue a bit.

## Getting SCM Log Data
* Clone the repository `git clone https://github.com/MaibornWolff/codecharta.git` and navigate to it `cd codecharta`
* Generate a git log file `git log --numstat --raw --topo-order > ../log.txt` and navigate back `cd ..`. You should now see a codecharta folder, a *sonar.json* file and a *log.txt* file.
* Parse the log file `ccsh scmlogparser log.txt --input-format GIT_LOG_NUMSTAT_RAW -o git.json -p de.maibornwolff.codecharta:visualization`. You should now see an additional *git.json* which can already be visualized with our visualization tool. It won't contain the Sonarqube data though. We need to merge the data first.

## Merging sonar.json and git.json
* Run `ccsh merge --leaf sonar.json git.json > merge.json` which should result in a *merge.json* file which includes data from both, Sonar and git. You can use the [visualization](https://maibornwolff.github.io/codecharta/visualization/app/index.html?file=codecharta.cc.json) to open *merge.json* and see the combined result of the Sonarqube and SCM data.
