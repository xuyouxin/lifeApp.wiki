## How to instrument code 
You can config istanbul-instrumenter-loader in webpack configuration, then when build application, it will instrument code to target code. such as:

```
{
	test: /\.(js|jsx|ts|tsx)$/,
	loader: "istanbul-instrumenter-loader",
	exclude: [/node_modules/, /__tests__/],
	enforce: "post",
}
```

## Get coverage data from browser
when the application which has been instrumented code is running, you can get coverage object in browser by window.\_\_coverage__. The coverage object's properties as follows:

| Property | description 
| --- | ---
|path| the path of a source file
|statementMap| a map shows the start line and end line of each statement in the file
|s| a map shows the number of each statement calls in the file
|fnMap| a map shows the function name, the start line and end line of each function in the file
|f| a map shows the number of each function calls in the file
|branchMap| a map shows the start line and end line of each branch in the file
|b| a map shows the number of each branch calls in the file
|inputSourceMap| an object to be used to remap to source code


## Remap to source code
The coverage data in window.\_\_coverage__ is based on compiled code(such as typescript code is compiled to javascript code). We can use 'remap-istanbul' which is an open source tool to remap compiled code to source code.

We can use 'remap-istanbul' in javascript:

```
const loadCoverage = require('remap-istanbul/lib/loadCoverage');
const remap = require('remap-istanbul/lib/remap');

const coverageBaseOnCompiledCoce = loadCoverage('coverage.json')
const coverageBaseOnSourceCoce = remap(coverageBaseOnCompiledCoce);
```

Or use 'remap-istanbul' in command line: 

```
remap-istanbul -o coverage-remapped.json -i coverage.json
```

## Generate report
Nyc is a command line tool of istanbul. We can use 'nyc report' to generate report, and configuration in nyc.config.js, such as:

```
module.exports = {
  "extends": "@istanbuljs/nyc-config-typescript",
  "reporter": ["text", "json-summary", "lcov"],
  "cwd": "temp",
  "temp-dir": "./.nyc_output",
  "report-dir": "../coverage_result"
};
```

Nyc only supports javascript by default, we can use '@istanbuljs/nyc-config-typescript' to support typescript. And config the "cwd" which mean "current work directory" to specify the working directory, config the "temp-dir" to specify the directory of coverage data, config the "report-dir" to specify the directory of report.

Or, we can use 'remap-istanbul' to generate report:

```
const loadCoverage = require('remap-istanbul/lib/loadCoverage');
const remap = require('remap-istanbul/lib/remap');
const writeReport = require('remap-istanbul/lib/writeReport');

const coverageBaseOnSourceCode = remap(loadCoverage('coverage.json'));
writeReport(coverageBaseOnSourceCode, 'html', undefined, 'html-report');
```

## Selection of JSON Encoding and Compression Algorithms
Uber has do some work on 'JSON Encoding and Compression Algorithms', you can see: [https://eng.uber.com/trip-data-squeeze](https://eng.uber.com/trip-data-squeeze).

Because of the key of our coverage data is file path, and it is unpredictable, we should use a schemaless encoding such as json, messagepack. And compression algorithms we can use are zlib and snappy.

The result of my test when i use combinations of different encodings and algorithms on a 25.7M file is as follows:

| combination | encoding time | decoding time | compressed size |
| --- | --- | --- | --- |
|json + zlib| 993ms | 4356ms | 4.1M
|json + snappy| 136ms | 4323ms | 6.7M
|msgpack + zlib| 990ms | 4648ms | 4.1M
|msgpack + snappy| 128ms | 5257ms | 6.7M


## What have we done
1. Use istanbul-instrumenter-loader to instrument code when building application, which will take effect when use the 'INSTRUMENT=true npm run build:app' to build application. Besides, it will inject an javascript file to appliction by using 'add-asset-html-webpack-plugin', which including a dump coverage data to a file.
webpack.config.prod.js:

```
const instrument = process.env.INSTRUMENT;

module: {
	rules: [
		instrument ? {
        test: /\.(js|jsx|ts|tsx)$/,
        use: {
          loader: "istanbul-instrumenter-loader"
        },
        exclude: [/node_modules/, /__tests__/],
        enforce: "post",
      } : {}
   ]
}

plugins: [
	instrument ? new AddAssetHtmlPlugin({ filepath: require.resolve('./dumpCoverage.js') }) : { apply() {} }
]
```

2 . Build a application, where user can input a merge request url and a coverage data file, then it will out the diff html of the merge request and a coverage report. The diff html shows if the changed code have been coveraged. The coverage report show the coverage of all source code.

The url of the application: [https://git.ringcentral.com/circus/radioisotope](https://git.ringcentral.com/circus/radioisotope)

3 . Choose a combination of encoding and  algorithm to save storage space. The combination of json and zlib may be a good choice.

The demo of json and zlib:

```
const pako = require('pako');

function encode(stringData) {
    const buffer = Buffer.from(stringData, 'utf8');
    return pako.deflate(buffer);
}

function decode(bufferData) {
    const output = pako.inflate(bufferData);
    return Uint8ArrayToString(output)
}

function Uint8ArrayToString(fileData){
    let dataString = "";
    for (let i = 0; i < fileData.length; i++) {
        dataString += String.fromCharCode(fileData[i]);
    }
    return dataString
}
```

## What to do next
1. Collect coverage data of the Jupiter application.

2. Build a database for Each line of source code can link to certain cases

## Appendix
The url of istanbul-instrumenter-loader: [https://github.com/webpack-contrib/istanbul-instrumenter-loader](https://github.com/webpack-contrib/istanbul-instrumenter-loader)

The url of nyc: [https://github.com/istanbuljs/nyc](https://github.com/istanbuljs/nyc)

The url of remap-istanbul: [https://github.com/SitePen/remap-istanbul](https://github.com/SitePen/remap-istanbul)

The compare of different JSON Encoding and Compression Algorithms: [https://eng.uber.com/trip-data-squeeze](https://eng.uber.com/trip-data-squeeze)