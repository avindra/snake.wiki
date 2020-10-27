2020 is an exciting time for JavaScript, as it has been since about 2015 or so.

This project features (as build tools):

 * [Deno](https://deno.land/) (source code is tested with built-in `deno test`)
 * [Node.js 15](https://github.com/nodejs/node/blob/master/doc/changelogs/CHANGELOG_V15.md#15.0.0)

Using Deno is a convenience by which I can run unit tests with a simple command. The alternative may have been installing additional build dependencies for code transformation. Such hassles are easily avoided by using Deno's native test runner. Using Deno additionally has two consequences:

 * Serves as a gradual way to adopt Deno more wholly (story around TensorFlow support unclear at this time)
 * Code will become more portable (and thus more sound) if it needs to run on both platforms
 * This stack is probably broken for IE11 (untested)