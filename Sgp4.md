## SGP4 Module

How do we know where a satellite actually is? Well as it turns out, we rarely actually know exactly where it is. What we do know is that space is largely a vacuum and gravity is fairly predicatable! So by propagating out where the satellite was last believed to be and applying adjustments for the gravity pulling the satellite towards the earth (or the moon!) we can come up with a highly accurate guess of where it should be now.

Various [sensors around the world](https://github.com/thkruz/keeptrack.space/) will track these satellites and provide update observations of its last known location. Then the whole cycle of propagating and verifying starts over again.

There are [a few](https://en.wikipedia.org/wiki/Simplified_perturbations_models) methods for propagating a satellite's location. The higher the accuracy the more computational power is required. The most commonly accepted method for simplifying the problem without sacrificing too much accuracy is Simplified General Perturbations 4 (SGP4) - which is actually a merger of SGP4 and Simplified Deep Space Perturbations 4 (SDP4).

The original source code for SGP4 was released in 1988 in FORTRAN IV and has since been ported to [C++](http://www.celestrak.com/publications/aiaa/2006-6753/AIAA-2006-6753.pdf), [Python](https://pypi.python.org/pypi/sgp4/), and many other languages.

In 2013 it was ported from [Python to JavaScript in satellite.js](https://github.com/shashwatak/satellite-js/) and that became the defacto library for many of us (myself included).

In December 2020 I set out to rewrite satellite.js to realign it with the most recent version of sgp4unit.cpp from "Fundamentals of Astrodynamics and Applications" by David Vallado. The goal was to try and bring it as close to the original source code before adding any modifications or improvements for JavaScript. Additionally with the [deprecation of the classic 5 digit satellite number format](https://space.stackexchange.com/questions/46448/tle-on-path-to-be-deprecated-what-is-9-digit), this was an excellent time to add support for the new Alpha-5 format.

## Exposed Objects

### satrec

The `satrec` object comes from the original code by David Vallado. Its purpose is to hold the variables that are derived directly from the satellites [Keplerian orbital elements](https://en.wikipedia.org/wiki/Orbital_elements) and save them for use in the SGP4 propagation. The values in satrec are constants (like the effect of gravity or the inclination plane of a satellite) whereas there are many variables inside the **sgp4** function that are dependent on what time it is relative to when the satellite's position was recorded. Here are some of the most commonly used values:

- `satnum`      Unique satellite number given in the TLE file.
- `epochyr`     Full four-digit year of this element set's epoch moment.
- `epochdays`   Fractional days into the year of the epoch moment.
- `jdsatepoch`  Julian date of the epoch (computed from `epochyr` and `epochdays`).
- `ndot`        First time derivative of the mean motion (ignored by SGP4).
- `nddot`       Second time derivative of the mean motion (ignored by SGP4).
- `bstar`       Ballistic drag coefficient B* in inverse earth radii.
- `inclo`       Inclination in radians.
- `nodeo`       Right ascension of ascending node in radians.
- `ecco`        Eccentricity.
- `argpo`       Argument of perigee in radians.
- `mo`          Mean anomaly in radians.
- `no`          Mean motion in radians per minute.

## Exposed Functions

### Initialization

```js
const satrec = Ootk.createSatrec(longstr1, longstr2, gravconst, opsmode);
```

returns satrec object, created from the TLEs passed in. The satrec object is vastly complicated, but you don't have
to do anything with it, except pass it around. The gravity constant and operations mode are optional strings. For the gravity constant 'wgs84', 'wgs72' or 'wgs72-old' are the only options and wgs72 is the default. For the operations mode, 'i' (improved) is the default, but 'a' (afspc) can be used for certain tests relying on the old SGP4 code. If you aren't sure, just use the defaults for the best results.

NOTE! You are responsible for providing TLEs. [Get your free Space Track account here.](https://www.space-track.org/auth/login)
longstr1 and longstr2 are the two lines of the TLE, properly formatted by NASA and NORAD standards. if you use
Space Track, there should be no problem.

### Propagation

``` js
// Sample TLE
const line1 = '1 00005U 58002B   00179.78495062 -.10000000 -00023-0  12398-5 0  4753';
const line2 = '2 00005  34.2682 348.7242 1859667 331.7664  19.3264 10.82419157413667';

//  Propagate satellite using time since epoch (in minutes).
const stateVector = ootk.Sgp4.propagate(satrec, timeSinceTleEpochMinutes);
```

**Propagate** returns position and velocity, given a satrec and the time in minutes since epoch. The stateVector is an array containing two 3-dimensional vectors:

```json
{
  "position": { "x" : 1, "y" : 1, "z" : 1 },
  "velocity": { "x" : 1, "y" : 1, "z" : 1 }
}
```
position is in km, velocity is in km/s, both the ECI coordinate frame.

See the section on the Transforms module to see how to get ECF/ECI/Geodetic coordinates.

### Coordinate Transforms

#### Greenwich Mean Sidereal Time

You'll need to provide some of the coordinate transform functions with your current GMST aka GSTIME. You can use
Julian Day:

```js
var gmst = satellite.gstime(julianDay);
```

or a JavaScript Date:

```js
var gmst = satellite.gstime(new Date());
```

#### Transforms

Most of these are self explanatory from their names. Coords are arrays of three floats EX: [1.1, 1.2, 1.3] in
kilometers. Once again, read the following first.

The coordinate transforms are based off T.S. Kelso's columns:
* [Part I](http://celestrak.com/columns/v02n01/)
* [Part II](http://celestrak.com/columns/v02n02/)
* [Part III](http://celestrak.com/columns/v02n03/)

And the coursework for UC Boulder's ASEN students
* [Coodinate Transforms @ UC Boulder](http://ccar.colorado.edu/ASEN5070/handouts/coordsys.doc)

These four are used to convert between ECI, ECF, and Geodetic, as you need them. ECI and ECF coordinates are in
km or km/s. Geodetic coords are in radians.

```js
var ecfCoords = satellite.eciToEcf(eciCoords, gmst);
```

```js
var eciCoords = satellite.ecfToEci(ecfCoords, gmst);
```

```js
var geodeticCoords = satellite.eciToGeodetic(eciCoords, gmst);
```

```js
var ecfCoords = satellite.geodeticToEcf(geodeticCoords);
```

These function is used to compute the look angle, from your geodetic position to a satellite in ECF coordinates.
Make sure you convert the ECI output from sgp4() and propagate() to ECF first.

```js
var lookAngles = satellite.ecfToLookAngles(observerGeodetic, satelliteEcf);
```

#### Latitude and Longitude

These two functions will return human readable Latitude or Longitude strings (Ex: "125.35W" or "45.565N")
from `geodeticCoords`:

```js
var latitudeStr = satellite.degreesLat(geodeticRadians),
    longitudeStr = satellite.degreesLong(geodeticRadians);
```