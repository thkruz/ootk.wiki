### Doppler

You can get the satellites current Doppler factor, relative to your position, using the `dopplerFactor()` function.
Use either ECI or ECF coordinates, but don't mix them.

```js
const dopplerFactor = Ootk.Utils.dopplerFactor(observerCoordsEcf, positionEcf, velocityEcf);
```