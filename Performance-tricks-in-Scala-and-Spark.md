# Working with large Scala collections
## Performance characteristics 
```scala
/*timing for a 100M Array of different data types/data structs*/
 val size = 100000000
```
### Data types
```scala
/*Short*/
 spark.time{
      var ind = 0
      println ("Array creation - heap")
      val l2 = new Array[Short](size)
      for(i<-0 to  size - 1){
      l2(i) = 1.toShort
}


```
