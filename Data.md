# Description of ``/src/data``

The examples are very short to give an idea of usage.

### ``consumption.json``
Contains the consumption of the population. Src: [Needs](https://anno1800.fandom.com/wiki/Needs) - <br> E.g. ``artisans: {basic: ..., luxury: ...}``

### ``dlcs.json``
A list of all available DLCs of Anno 1800. - <br> E.g. "Sunken Treasures"

### ``non-producers.json``
A list of all non-producing buildings. Mostly required for displaying demands. <br> - E.g. "Pub"

### ``population.json``
A list of all population and meta info about it. Stores the population per residence.<br>
 - E.g. "Workers", "Jornaleros"

### ``producers.json``
A list of _all_ producing buildings. Required for displaying production chains and implicitly used to display demands. <br>
 - E.g. ``Fishery: { "product": "Fish", ... }``

### ``production-chains.json``
Meta description of all production chains. A chain link (producing building) references to an element of ``producers.json``. <br>
 - E.g. ``sausages: { "finalProduct": "Sausages", "children": [ . . . ] }, ...``

### ``regions.json``
A list of all regions. Store which population lives in which region. <br>
 - E.g. ``capeTrelawney: { ..., "populationIDs": [1, 2, 3, 4, 5, 8] }``
