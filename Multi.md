## Multi Module

One of the biggest limiting factors in using JavaScript for complex math is that JavaScript operations are traditionally single-threaded. If you are trying to display satellites in 3D this means that your [SGP4 calculations](https://github.com/thkruz/ootk/wiki/Sgp4) will be taking away resources needed for rendering to the canvas. **ootk** looks to help fix that by offering a multi-threading helper functions that use [web workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers) to offload long calculations from the main thread.

## Exposed Functions

### Initialization

```js
let multiManager = new Multi(4);
```

returns an instance of the Multi class with 4 threads created.

### Propagation

``` js
(async () => {
  await multi.propagate(arrayOfSatrecs,arrayOfPropagationTimes);
})();

// Returns a Float32Array of time, position, and velocity. This can be used as a buffer for drawing in WebGl.
[t,x,y,z,xdot,ydot,zdot,t,x,y,z,xdot,ydot,zdott,x,y,z,xdot,ydot,zdot...]
```