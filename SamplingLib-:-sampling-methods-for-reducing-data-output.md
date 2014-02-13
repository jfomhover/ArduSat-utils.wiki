### Memory limitation and keeping only representative data

In the context of the ArduSat project, there is a limitation to the volume of the output data your experiment can produce (this limit is 10kb). Then, the question of consumming reasonably this allowed volume is essential.
One way of reducing the amount of output data is to sample your data series. The idea is to **reduce the number of data points to keep only the points that are representative of the trends** in this data serie.

For instance, let's say that your experiment consists in capturing temperature values every minute. Not all these values are interesting, because the temperature may stay constant, or vary just a little, in some long interval of time. So you may want to keep only the values indicating a significant change in the temperature. 

More specifically, we would define this task as :
- starting from a data serie depending on time, defined by a finite list L of (time,value) points.
- you want to extract a sublist L' of these points such as you can (re)construct an approximation L'' from L' that is similar to L with an error EPSILON.

### Sampling data by linear approximation

In our case, we have chosen to use **linear approximation**, as illustrated on the figure below. That means that starting from a time serie (ORIG), we are able to extract a smaller set of points (SAMPLED) such as, by using linear interpolation between these points, the curve obtained remains within a margin EPSILON (represented by ERR- and ERR+) from the original points.

![Sampling illustrated](https://raw2.github.com/jfomhover/ArduSat-utils/master/docs/images/Sampling-illustration.png)
_Figure 1 : original data serie (ORIG), sampled data points (SAMPLED) and error margins ERR- / ERR+_

### Strategies for sampling data

There are mainly two strategies to solve this problem :
- **offline sampling** would consist in considering the whole data serie (stored in memory) and select the data points by deciding globally if a point should be kept or not.
- **online sampling** would consist in discovering the data serie by continuously going forward, and select the data points by deciding locally if a point should be kept or not.

As always, there is no best strategy between these two, because you have to consider multiple performance criteria :
- **compression** : the ratio between the number of data points after sampling and the number of data points in the original serie
- **accuracy** : measuring the difference between the original curve and the approximate one (capacity of the algorithm to approximate the original data serie properly)
- **memory consumption** : the memory required for the algorithm to perform the sampling.

In the case of offline sampling, the compression and accuracy criteria would be high, but the memory required will be also high because all the data series has to be stored in memory.
In the case of online sampling, we expect the compression and accuracy to be lower than offline sampling, but you don't have to memorize all the data serie, just the points as you're discovering them.