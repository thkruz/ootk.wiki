## Differences with satellite.js

For those of you who found this page and are familiar with satellite.js, you are probably wondering if there are any differences between this project and the original. There are some differences and there will continue to be more. The goal is to remove some of the errors in satellite.js and add some of the features that I believe bottlenecked performance.

Currently the satellite.js file included can be substituded 1:1 with the old satellite.js. If you run into any problems, let me know and I will fix them. I am gradually transitioning my own project and this allows me to take advantage of the new features while not breaking legacy calls to satellite.js. If you are new to this library, I highly recommend starting with sgp4.js instead.

### Bug Fixes

* Added support for Alpha-5
* Fixed millisecond issue in invjday
* Corrected gravity constants to use recommended WGS-72 values
* Included support for AFSPC time calculations (see below)
* Fixed parsing errors with nddot and bstar

### Improved Testing

Satellite.js allowed a margin of error in verification of the sgp4 results when comparing them against the gold standard in Revisiting Spacetrack #3. The margin of error, while slight, was caused by incorrect time and gravity constants. For the hobbyist, this doesn't really matter a bunch, but trying to improve performance or correct timing issues it is better if there is no margin of error in the testing.

### Planned Improvements

The main reason I chose to branch off from the satellite.js vs working on correcting the above issues is my plan to use [threads.js](https://github.com/andywer/threads.js/) to add support for webworkers. Rather than focusing on supporting the most platforms, I am focused on improving the performance of this library. The first step in that is adding a benchmarking suite to quickly establish current performance - ideally from the command line. Then optional support for 2-8 webworkers will be added to allow performing multi-threaded calculations.

Additionally, the current SGP4 code was designed to maximize performance on 1970s mainframe computers (seriously!). There are likely many ways that performance can be increased in JavaScript - one of the first was removing the variable declarations from inside the functions to allow recylcing them for those of us who are propagating the whole catalog on a loop.