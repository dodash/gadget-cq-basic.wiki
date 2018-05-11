# You can add badges to your Readme for Travis CI (to show build status and test reports) and Coveralls (code coverage reports) to monitor your code and show its quality.
## Below are the major steps involved in adding badges:
### _Please note that Travis CI and Coveralls services are free for only Open Source repositories. For proprietary repositories, you need to but one of their subscription plans_
1. Add .travis.yml to your project that contains the command that you execute to start the build of your repository. For e.g. in this repo, you will find a .travis.yml file that contains 
`script: gulp coveralls` because for this repo, the build is initiated by firing a gulp task named coveralls
2. Add task in your repository build steps that invokes coveralls by passing it the unit test results report. For e.g. in this repository, your will find `gulp.task('coveralls', ['test'], function() {`
	`gulp.src('coverage/lcov.info')`
	`.pipe(coveralls());`
`});` in gulpfile.js
3. Login to https://travis-ci.org and add/enable your repository there.
4. Login to https://coveralls.io/ and add/enable your repository there.
5. Now whenever you do any commit to your repository, it will fire a build on [Travis CI](https://travis-ci.org) and also show the current coverage in [Coveralls](https://coveralls.io/)
6. Finally, add the markdown code in your Readme `[![Build Status](https://travis-ci.org/<github username>/<repo name>.svg?branch=master)](https://travis-ci.org/<github username>/<repo name>)`
`[![Coverage Status](https://coveralls.io/repos/github/<github username>/<repo name>/badge.svg?branch=master)](https://coveralls.io/github/<github username>/<repo name>?branch=master)`

## References
* [Add badges for TravisCI, Coveralls and Code Climate to your Readme (ruby)](https://medium.com/@RyanDavidson/add-badges-for-travisci-coveralls-and-code-climate-to-your-readme-ruby-6d27caad74ed)
* [Travis CI getting started](https://docs.travis-ci.com/user/getting-started/)
* [Coveralls docs](https://docs.coveralls.io/)