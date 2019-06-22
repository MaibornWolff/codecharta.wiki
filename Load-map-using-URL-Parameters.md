### Available URL Parameters

The web application allows the usage of two query parameters in the URL.

- The `file` parameter can be used multiple times. Each accepts a file location, which must be reachable through XHR. With multiple `file` parameters you can load more than one map (See examples below)
- The `mode` parameter can be used to set one of the three different modes: `Single`, `Delta` or `Multiple`.
  - `Single` will only show the first imported files
  - `Delta` will show the first two imported files
  - `Multiple` will show all imported files aggregated together in one map

URL parameter are added by appending a `?` to the url, followed by a key-value pair `key=value`.
Additional parameters can be added by appending `&key2=value2 (See examples below)

### Examples

- `localhost:3000/?file=something.json`

Load one file and show as single map
- `http://yourdomain.com/pathtocc/index.html?file=something.cc.json`
- `http://yourdomain.com/pathtocc/index.html?file=something.cc.json&mode=Single`

Load two different files and by default show first map in single mode
- `http://yourdomain.com/pathtocc/index.html?file=something.cc.json&file=else.cc.json`
- `http://yourdomain.com/pathtocc/index.html?file=something.cc.json&file=else.cc.json&mode=Single`

Load two files with different versions of the project and show in delta mode
- `http://yourdomain.com/pathtocc/index.html?file=oldFile.cc.json&file=newFile.cc.json&mode=Delta`

Load two files and show in multiple mode to set every project as a child underneath a new root folder
- `http://yourdomain.com/pathtocc/index.html?file=component1.cc.json&file=component2.cc.json&mode=Multiple`