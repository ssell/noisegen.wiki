A high-level view of planned future features can be found below. 

They are sorted roughly in the order that they will be worked on. Once enough features/bug fixes are finished, then a new release will be made and the main website updated.

As always, [http://nightly.noisegen.io/](http://nightly.noisegen.io/) will be updated automatically* after each commit. So new features may be previewed/tested there (as well as their bugs!).

1. Algorithm and parameter descriptions. What is Simplex noise? Perlin? What does changing Octaves or Feature Density do? ([Issue #18](https://github.com/ssell/noisegen/issues/18))
1. Offset general property. Gives ability to 'move' around a specific seed.
1. Implement Diamond-Square algorithm. ([Issue #4](https://github.com/ssell/noisegen/issues/4))
1. Implement Mersenne Twisters. ([Issue #8](https://github.com/ssell/noisegen/issues/18)/[Issue #9](https://github.com/ssell/noisegen/issues/9))
1. Implement Wavelet noise. ([Issue #3](https://github.com/ssell/noisegen/issues/3))
1. Better template/example system. Expand to include noise properties (which already exist as a single string).
1. Custom noise value functions.
1. Mobile support.

Along the way of course will be bug fixes, performance improvements, cleaning, etc.

_* when the hooks want to properly trigger the update scripts_