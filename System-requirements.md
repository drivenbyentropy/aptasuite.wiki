AptaSUITE requires Java v1.8 or higher when using the precompiled jar file. When compiling from source, maven v.3.1.0 or higher is required as well. 

## Running out of Memory

If AptaSuite fails due to insufficient memory with error messages alike
```java
java.lang.OutOfMemoryError: Java heap space
```
or similar, try to run AptaSuite with a larger heap space. By default, Java tends to allocate only a small portion of the available system memory. This behavior can be adjusted with the -Xmx option. For example, to allocate 20GB for AptaSUITE, the following option can be added to the command line (notice there is no space between the `Xmx` and `20G`):
```bash 
java -Xmx20G -jar aptasuite.jar OPTIONS
```

Please note that the upper bound depends on the memory availability of your system.