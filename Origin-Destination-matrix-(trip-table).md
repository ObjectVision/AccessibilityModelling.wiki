An [origin destination matrix (trip table)](https://en.wikibooks.org/wiki/Fundamentals_of_Transportation/Destination_Choice) relates origins to destinations. The relation is the travel [impedance](https://github.com/ObjectVision/GeoDMS/wiki/Impedance), based on [dijkstra](https://www.geodms.nl/Dijkstra_general) calculations.

## matrix versus table

[[images/MatrixVersusTable.png]]

*matrix(left) versus table(right) with as impedance travel time in minutes*

- In the **matrix** the number of rows and colums are the same.  

<!-- -->

- In the **table** each row describes the impedance between one origin and one destination. This format can also be used if not all impedances are relevant, e.g. if the cut off is used to only calculate distances within 1 kilometer or 15 minutes.

With the GeoDMS matrices can be transformed to tables and vice versa, see the configuration example: [Convert OD long to wide format](https://github.com/ObjectVision/GeoDMS/wiki/Convert-OD-long-to-wide-format). In this example long is a synonym for table and wide for matrix.

## applications

We calculated a [[PC4 travel time matrix for Nederland van Boven]] (in Dutch). This matrix contains the travel time from each postal zone
(PC4) to each other zone in The Netherlands. The matrix is e.g. used for [this analysis on nu.nl](https://www.nu.nl/binnenland/2684618/bereikbaarheid-in-nederland.html?redirect=1)