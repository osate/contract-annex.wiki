# Passing query results to python script

## Convert to python source code

Use `${query_val$}` in an interpolated string (enclosed in `'''`). Simple types (numeric, boolean, string) are converted to their string representation. Lists and tuples are represented as python lists and tuples. Java objects from the instance model are converted to an integer ID.

If queries are extended to include Java objects that are not part of the instance model, the approach for generating IDs needs to be changed. Currently, we generate an ID for each object in the instance model and use a lookup table to get the ID corresponding to an object.

## Pass Java object to python

Use `${query_val$}` in an interpolated string (enclosed in `'''`). This makes all Java methods available in python. However, each access to the data requires a call to Java, which is inefficient. Fields a Java object can be accessed 

## Convert an ID to the corresponding Java object

The python script has access to a global variable `to_java` that contains a reference to the mapping in Java. Use `to_java.getInstanceObject(id)` in python to get the Java object for the given id.

See more documentation at [https://www.py4j.org/contents.html](https://www.py4j.org/contents.html)
 