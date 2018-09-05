[API docs](http://api.kha.tech/kha/simd/index.html)

The simd package allows the portable implementation of [SIMD](https://en.wikipedia.org/wiki/SIMD) code based on an easy to use Float32x4 type.

Float32x4 operations are mapped to [SSE instructions](https://en.wikipedia.org/wiki/Streaming_SIMD_Extensions) when running natively on x86 systems. Neon support for ARM systems is planned but not yet implemented.

The simd package is intentionally similar to the [SIMD.js](https://github.com/tc39/ecmascript_simd) API.

When no SIMD instructions are available, the kha.simd types fall back to serial code.
