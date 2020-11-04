# Description of ``/src/data``

### ``consumption.json``
Contains the consumption of the population. Src: [Needs](https://anno1800.fandom.com/wiki/Needs)

### ``dlcs.json``
A list of all available DLCs of Anno 1800.

### ``non-producers.json``
A list of all non-producing buildings. Mostly required for displaying demands.

### ``population.json``
Details of all population.

### ``producers.json``
A list of _all_ producing buildings. Required for displaying production chains and implicitly used to display demands.

### ``production-chains.json``
Meta description of all production chains. A chain link (producing building) references to an element of ``producers.json``.

### ``regions.json``
A list of all regions. Store which population lives in which region.
