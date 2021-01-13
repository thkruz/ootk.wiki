### Greenwich Mean Sidereal Time

You'll need to provide some of the coordinate transform functions with your current GMST aka GSTIME. If you don't know your GMST, it can be calculated using a function included in the SGP4 library:

```js
let gmst = Ootk.SGP4.gstime(julianDay);
```

### Coordinate Transforms

These four are used to convert between ECI, ECF, and LLA, as you need them. ECI and ECF coordinates are in
km or km/s. LLA coords are in radians.

```js
const ecfCoords = Ootk.Transforms.eci2ecf(eciCoords, gmst);
const eciCoords = Ootk.Transforms.eci2eci(ecfCoords, gmst);
const llaCoords = Ootk.Transforms.eci2lla(eciCoords, gmst);
const ecfCoords = Ootk.Transforms.lla2ecf(geodeticCoords);
```

This function is used to compute the look angle, from your geodetic position to a satellite in ECF coordinates.
Make sure you convert the ECI output from Ootk.Sgp4.propagate() to ECF first.

```js
const lookAngles = Ootk.Transforms.ecf2rae(observerLla, satelliteEcf);
```

#### Latitude and Longitude

**NOTE:** This needs to be fixed.

These two functions will return human readable Latitude or Longitude strings (Ex: "125.35W" or "45.565N")
from `llaCoords`:

```js
const latitudeStr   = Ootk.Transforms.getDegLat(geodeticRadians);
const longitudeStr  = Ootk.Transforms.getDegLon(geodeticRadians);
```

## Sample Usage
```js
// These are the base results from which all other coordinates are derived.
const positionEci = stateVector.position,
const velocityEci = stateVector.velocity;

// Set the Observer at 122.03 West by 36.96 North, in RADIANS
const observerGd = {
    lon: Ootk.Transforms.deg2rad(-122.0308),
    lat: Ootk.Transforms.deg2rad(36.9613422),
    alt: 0.370
};

// You will need GMST for some of the coordinate transforms.
// http://en.wikipedia.org/wiki/Sidereal_time#Definition
const gmst = satellite.gstime(new Date());

// You can convert the position into Lat, Lon, Alt (LLA) or Range, Az, El (RAE):
const positionEcf   = Ootk.Transforms.eci2ecf(positionEci, gmst);
const observerEcf   = Ootk.Transforms.lla2ecf(observerGd);
const positionLla   = Ootk.Transforms.eci2lla(positionEci, gmst);
const positionRae   = Ootk.Transforms.ecf2rae(observerGd, positionEcf);

// The coordinates are all stored in key-value pairs.
// ECI and ECF are accessed by `x`, `y`, `z` properties.
const satelliteX = positionEci.x;
const satelliteY = positionEci.y;
const satelliteZ = positionEci.z;

// RAE coordinates may be accessed by `az`, `el`, `rng` properties.
const range      = positionRae.rng;
const azimuth    = positionRae.az;
const elevation  = positionRae.el;

// LLA coordinates are accessed via `lon`, `lat`, `alt`.
const longitude  = positionLla.lon;
const latitude   = positionLla.lat;
const altitude   = positionLla.alt; // This is in km like everything else

//  Convert the RADIANS to DEGREES.
const longitudeDeg  = Ootk.Transforms.getDegLon(longitude);
const latitudeDeg   = Ootk.Transforms.getDegLat(latitude);
```

#### References

Most of these are self explanatory from their names. Coords are arrays of three floats EX: [1.1, 1.2, 1.3] in
kilometers. Reference the following if you are confused (or ask in the discussions section).

The coordinate transforms are based off T.S. Kelso's columns:
* [Part I](http://celestrak.com/columns/v02n01/)
* [Part II](http://celestrak.com/columns/v02n02/)
* [Part III](http://celestrak.com/columns/v02n03/)

And the coursework for UC Boulder's ASEN students
* [Coodinate Transforms @ UC Boulder](http://ccar.colorado.edu/ASEN5070/handouts/coordsys.doc)