# Figures Critic
In the following sections, Three figures are chosen from Jean-Marc’s slides to be criticized. with suggestions for improving them.
You can find also the R markdown file used to generate these figures (Data is either generated randomly or approximated from the figures).

## Figure 1 : Slide 29
- Data : 
    - Datapoints are not clearly highlighted (there's just a continuous line representing them).
- Graphical  objects : 
    - lines are readable , but if it is printed ini a black and white format, it might be hard to distinguish them.
    - Graphical axis are not clearly labeled
    - no units specified for the axes
    - there's horizontal grid lines that helps reading, but vertical grid lines are missing which could make it harder to estimate values accurately.
- Annotations :
    - origins of the axes are not from (0,0) with no justification
- Information : 
    - It conveys relevant information, but without unit and large numbers on the vertical axis, it might be difficult to read and interpret accurately.
- Context : 
    - the title doesn't state clearly the unit of sales or the interval of years chosen

This is a suggetsions for improving the figure :

![Total brand sales in Europe](figures-suggestions/fig1.png)

## Figure 2 : Slide 33
- Data : 
    - the type of the graphic chosen here is not adapted to the kinf of data visualized. we have one datapoint for each year and a line connecting them might be misleading since they are not based on real data. a better approach would be using historgrams (2 bars for each year, one for number of arrests and the other for number of deaths)
    - interpolations between points are not based on real values, they can be misleading. and the building of interpolation between those datapoints are not explicitly justified.
- Graphical  objects : 
    - graphical objects are readable, colors are distinguishable, but if printed in black and white, it might be hard to differentiate them.
    - horizontal axis is not labled (years)
    - no grids to healp the reader estimate values accurately
- Annotations :
    - origins are not (0,0) for both vertical axis (but this can be acceptable since the scale of changes is very different between the two axes)
- Information : 
    - This graphic allows the reader to compare the variations of both number of arrests and deaths over the years. but the scale of those axis is very different and the choice made here can convey the intention of the designer to promote a kind of correlation between these two observations (or not).
- Context : 
    - there's no title for this graphic.    

This is a suggestion for improving the figure :
![Juvenile drug arrests and kids killed by their parent in the US](figures-suggestions/fig2.png)

## Figure 3 : Slide 40
- Data : 
    - type of the graph is not adapted to data. we have only 3 values of lambda (x axis) each one has 4 values of y depending on which "loi de probabilité". So it is better to make a histogram for this type of data to be able to compare between all these probability laws for each lambda.
    - interpolation is okey.
- Graphical  objects : 
    - graph lines are overlapping when they have the exact same values, and this can make it difficult to distinguish between them.
    - colors are distinguishable, but if printed in black and white, it might be hard to differentiate them. but there's a good use of different shapes for datapoints of different probability laws.
    - units and scale are well defined.
- Annotations :
    - labels are clear with units, both axis origins is (0,0), legend is also clear and well positioned.
- Information : 
    - The graphic allows the reader to compare the values of different probability laws for each lambda, but the overlapping lines might make it difficult to distinguish between them.
- Context : 
    - Title is self sufficient and clearly indicates the content of the graphic.

This is a suggestion for improving the figure :
![Nombre moyen de clients dans la file en fonction de lambda](figures-suggestions/fig3.png)