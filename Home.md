# Dissolve Related plugin
Existing QGIS Dissolve functions allow dissolving objects based on shared attribute. As a result you receive a new layer with multipart objects. Dissolve Related plugin dissolves only connected features. Thus, as a result you receive a layer, where only connected features are dissolved. The rest of features are intact - even if they share attribute values.  
There is also a dedicated to arc geometry function (keep arcs singlepart checkbox), which dissolves only arcs that are connected to up to two other arcs, related by common first or last node. It creates dissolved singlepart arcs. Multipart to singlepart QGIS function will not divide such objects to their previous state.

# Create points on arcs' intersection
The plugin creates a new layer with points on arcs' intersection within the same layer.
It works in a similar way to Line intersections... QGIS function - when you choose the same arcs' layer. This plugin works in an extended way. You can create points on arcs' intersection:
1) by first or last node of a source feature with first or last node of another arc;
2) by first or last node of a source feature with a body of another arc;
3) on intersection between bodies of different arcs;
4) on self-intersection of the same arc.

Apart from that, you can choose the number of intersections between arcs, to create a point.