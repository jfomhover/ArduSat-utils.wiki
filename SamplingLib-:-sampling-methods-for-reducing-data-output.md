### Memory limitation and keeping only representative data

In the context of the ArduSat project, there is a limitation to the volume of the output data your experiment can produce (this limit is 10kb). Then, the question of consumming reasonably this allowed volume is essential.
One way of reducing the amount of output data is to sample your data series. The idea is to **reduce the number of data points to keep only the points that are representative of the trends** in this data serie.

For instance, let's say that your experiment consists in capturing temperature values every minute. Not all these values are interesting, because the temperature may stay constant, or vary just a little, in some long interval of time. So you may want to keep only the values indicating a significant change in the temperature. 

More specifically, we would define this task as :
- starting from a data serie depending on time, defined by a finite list L of (time,value) points.
- you want to extract a sublist L' of these points such as you can (re)construct an approximation L'' from L' that is similar to L with an error EPSILON.

### Sampling data by linear approximation

In our case, we have chosen to use **linear approximation**, as illustrated on the figure below. That means that starting from a time serie (ORIG), we are able to extract a smaller set of points (SAMPLED) such as, by using linear interpolation between these points, the curve obtained remains within a margin EPSILON (represented by ERR- and ERR+) from the original points.

![Sampling illustrated](https://raw.githubusercontent.com/jfomhover/ArduSat-utils/master/docs/images/Sampling-illustration.png)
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

### Methods implemented in the SamplingLib

There are currently four different methods implemented in the SamplingLib :
* IncSamplingMethod (offline, obsolete ?)
* MaxSplitSamplingMethod (offline)
* OnlineSumSampling (online, obsolete ?)
* OnlineIntervalSampling (online)

The methods called IncSamplingMethod and OnlineSumSampling are now considered obsolete since their performance is less than the other methods. We recommend to use the OnlineIntervalSampling method for online sampling, and teh MaxSplitSampling method for offline sampling.

#### Example : OnlineSumSampling

We just give one illustration of the mechanism underlying the OnlineSumSampling method. We consider that we have one parameter EPSILONLIMIT which is the margin of error we consider as a threshold : our approximation should always stay under this EPSILONLIMIT.

Each point investigated by the algorithm can have three states :
- KEEP : the point is considered as a point that should be kept as significant (e.g. sent back to earth)
- HOLD : the point is kept in memory until further judgement
- DROP : the point is dropped (considered useless, e.g. not sent back to earth).

We have, permanently, two points that we have to remember, point A and point B. We also have to remember a value EPSILON.

The first steps of the algorithm are simple :
- on start, consider that EPSILON equals zero.
- on the first point received, consider it KEEP immediately, remembered as point A.
- on the second point received, consider it HOLD, remembered as point B.

Now, on the third, the algorithm acts on the following way.

We are in the situation in which we consider that the previously remembered data serie can be approximated between points A and B by a margin EPSILON. Here comes a new point (C). The question asked is this : what would be the margin EPSILON' that we can consider safe to approximate the data serie between points A and C ? 

Consider the situation on figure 2. We can safely assume that this EPSILON' would be the sum of EPSILON and the error between B and its linear approximation B' on the axis A to C.


![OnlineSumSampling illustrated](https://raw.githubusercontent.com/jfomhover/ArduSat-utils/master/docs/images/onlinesumsampling-figure.png)

_Figure 2 : illustration of the OnlineSumSampling algorithm_


So we calculate this EPSILON'. Now we can have two possibilities :
- if EPSILON' is under EPSILONLIMIT : we consider EPSILON' to be our new EPSILON, we DROP point B, and we HOLD C and remember it as point B for the next iteration.
- if EPSILON' is above EPSILONLIMIT : we KEEP point B, for the next iteration we remember point B as point A and point C as point B, that we HOLD, and EPSILON equals zero.

And we go to the next point (next iteration).

When the data serie is finished, we have to KEEP the last remember point B for ending the serie.

In pseudocode, it gives something like this :
```
INIT : EPSILON = 0

For each point C received, on iteration I :
IF I == 1, A = C; KEEP(A); CONTINUE;
IF I == 2, B = C; CONTINUE;
EPSILON' = EPSILON + ABS(B - B')
IF (EPSILON' > EPSILONLIMIT)
   KEEP(B), A = B, B = C, EPSILON = 0;
ELSE
   B = C, EPSILON = EPSILON';
CONTINUE;
```