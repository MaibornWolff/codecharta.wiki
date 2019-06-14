# Prequisites
- Download and install [SourceMonitor](http://www.campwoodsw.com/sourcemonitor.html) on Windows
- Download the [latest release](https://github.com/MaibornWolff/codecharta/releases) of codecharta-analysis

# Usage
The following screenshots show a possible analysis of [OpenOffice](https://github.com/apache/openoffice).

## How to generate a .csv from SourceMonitor
1. Open SourceMonitor
2. Click File -> New Project
3. Select the programming language of the project you want to analyze. Click next.
4. Enter a Project File Name. Click next.
5. Check `Select Source Files by Extension`
6. Select the root of the project and check `All Subdirectories`
7. Check the options you want to use. Click next.
8. Select `New SourceMonitor project format .smproj). Check `Use this format when saving all projects` and press next.
9. Check `Create First Project Checkpoint` and enter a Checkpoint Name. Press next. (A checkpoint refers to a specific code-analysis done)
10. Press Finish.
11. Press Ok to run the code-analysis.
12. Left-Click and select your checkpoint
13. Click File -> Export Checkpoint Details as CSV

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