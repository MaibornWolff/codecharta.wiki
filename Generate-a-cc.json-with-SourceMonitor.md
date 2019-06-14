# Prequisites
- Download and install [SourceMonitor](http://www.campwoodsw.com/sourcemonitor.html) on Windows
- Download the [latest release](https://github.com/MaibornWolff/codecharta/releases) of codecharta-analysis

# Usage
The following screenshots show a possible analysis of [OpenOffice](https://github.com/apache/openoffice).

## How to generate a .csv from SourceMonitor
1. Open SourceMonitor
![Step 1](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/1.PNG)
2. Click File -> New Project
![Step 2](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/2.PNG)
3. Select the programming language of the project you want to analyze. Click next.
![Step 3](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/3.PNG)
4. Enter a Project File Name. Click next.
![Step 4](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/4.PNG)
5. Select `Select Source Files by Extension`
![Step 5](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/5.PNG)
6. Select the root of the project and check `All Subdirectories`
![Step 6](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/6.PNG)
7. Check the options you want to use. Click next.
![Step 7](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/7.PNG)
8. Select `New SourceMonitor project format .smproj`. Check `Use this format when saving all projects` and press next.
![Step 8](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/8.PNG)
9. Check `Create First Project Checkpoint` and enter a Checkpoint Name. Press next. (A checkpoint refers to a specific code-analysis done)
![Step 9](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/9.PNG)
10. Press Finish.
![Step 10](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/10.PNG)
11. Press Ok to run the code-analysis.
![Step 11](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/11.PNG)
12. Left-Click and select your checkpoint
![Step 12](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/12.PNG)
13. Click File -> Export Checkpoint Details as CSV
![Step 13](https://github.com/MaibornWolff/codecharta/blob/master/gh-pages/images/sourceMonitor/13.PNG)

## How to generate a cc.json from a SourceMonitor .csv
Windows:
1. Open `CMD` on Windows
2. Navigate to the downloaded codecharta-analysis binaries `cd A_PATH\codecharta-analysis-VERSION\bin`
3. Run `ccsh.bat sourcemonitorimport PATH_TO_SOURCEMONITOR_CSV -p PROJECT_NAME -o PATH_TO_OUTPUTFILE`

Unix:
1. Open command line of your choice
2. Navigate to the downloaded codecharta-analysis binaries `cd A_PATH/codecharta-analysis-VERSION/bin`
3. Run `./ccsh sourcemonitorimport PATH_TO_SOURCEMONITOR_CSV -p PROJECT_NAME -o PATH_TO_OUTPUTFILE`

If you installed codecharta-analysis globally via npm, you can just run
<br>
`ccsh sourcemonitorimport PATH_TO_SOURCEMONITOR_CSV -p PROJECT_NAME -o PATH_TO_OUTPUTFILE`