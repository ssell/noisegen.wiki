**Table of Contents**

[Implementation Overview](#implementation-overview)

... [Determining the Region](#determining-the-region)

... [Visiting Neighbors](#visiting-neighbors)

... [Final Value](#final-value)

[Noise Parameters](#noise-parameters)

... [Region Dimension](#region-dimension)

... [Feature Density](#feature-density)

... [Closest Points](#closest-points)

... [Seed](#seed)

[References](#references)

## Implementation Overview

Worley Noise divides the data set into uniformly spaced square/cube regions. For each region, a number of feature points are generated and individually/randomly place. The distance to these feature points is what determines the noise value at a given point. 

When a coordinate is queried, the following steps are taken:

1. Determine which region the point is in.
2. Generate feature points for the local and neighboring region(s).
3. As the points are generated, track the `n` closest points. 
4. Once we can guarantee that we have the `n` closest points, we can stop generating new feature points.
5. Calculate a noise value based on the distances to the nearest points.

In step 4 we know when there can be no closer points due to regions being uniformly sized and distant from each other. For example, if our nearest point is `5` units away, and the nearest unchecked region is `10` units away, there can clearly be no feature points within it that could be closer.

### Determining the Region

The noise space is divided into equal-sized squares known as a region. Each region has a length and width defined by the `region dimension` property. To determine the region coordinates in which our queried point resides, we simply do:

    regionX = integer(posX / regionDimension);
    regionY = integer(posY / regionDimension);

Using the region coordinates we can now generate a unique, and reproducible, id value. This value is created using what is known as a pairing function. Specifically, the Cantor Pair function is employed. 

For information and examples of pairing functions please [see this fiddle](https://jsfiddle.net/ssell/5smy3qg6/).

### Visiting Neighbors

A key step of the algorithm is to visit neighboring regions to determine if any closer feature points reside within them.

The naive way to achieve this is to simply visit a box, or some other set shape, around the region. But this does not take into account different values of `n` or if neighboring regions (due to density properties) have little or no feature points within them.

In order to visit neighboring regions in a flexible manner, we make use of a custom [Radius Sampling](https://jsfiddle.net/ssell/b2q98e4L/) algorithm. Using this, we can visit neighbors in an outwardly extending circle until a sufficient number of feature points have been discovered.

### Final Value

The final output value is simply the squared distance of the `n`th nearest feature point to the queried pixel. 

This allows for different effects from the same algorithm, without adding any additional computational overhead.

Future revisions may allow for additional output customizations.

## Noise Parameters

### Region Dimension

In the original Worley Noise implementation, the data is split into cubes of individual integers. Unfortunately, this level of fidelity is inappropriate for our pixel data-set as it would generate sub-pixel feature point distances.

Instead, we allow for the specification of the region dimension size where our image is split into `(Dimension x Dimension)` squares. By default, the region dimensions is set to `16`. 

It should be noted that it is OK if our image does not perfectly fit an integer number of region squares (or if it even entirely occupies a single square). Feature points may, and will, exist outside the bounds of the image.

### Feature Density

Feature points are generated in a normal distribution throughout the regions. The density of these points is determined by a pair of parameters:

* **Density Mean**
* **Density Deviations**

Recall that over 99% of normally distributed random numbers fall with +/- 3 standard deviations of the mean. See the examples below:

**Mean: 5; Deviation: 2**

The average region will have 5 feature points with as few as 0 and as many as 11. 

**Mean: 3; Deviation: 1**

The average region will have 3 feature points with as few as 0, and as many as 6.

Note that we clamp the number of feature points to `[(mean - (3 * stddev)), (mean + (3 * stddev))]` as the true theoretical range, no matter the mean or standard deviation, is `(-INF, INF)`. 

Also negatives are clamped to `0` as a negative number of feature points has no meaning.

### Closest Points

This parameter simply defines `n`, where `n` is the number of points to use for calculating the noise value.

When `n` is `1`, then only the closest feature point is used. When `n` is `2`, the two closest points are used, and so on.

The value of `n` is an integer value greater than `0`. Naturally, the larger that `n` is, the more feature points, and thus regions, must be generated for each query. Because of this, the suggested range for `n` is `[1, 5]`.

### Seed

The `seed` parameter is used to seed the normally-distributed PRNGs that generate feature point locations.

## References

1. Worley, Steven. [A Cellular Texture Basis Function](http://www.rhythmiccanvas.com/research/papers/worley.pdf).

2. Rosén, Carl-Johan. [Cell Noise and Processing](http://www.carljohanrosen.com/share/CellNoiseAndProcessing.pdf).