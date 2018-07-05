# Working with large Scala collections
## Performance characteristics 
```scala
/*timing for a 100M Array of different data types/data structs*/
 val size = 100000000
```
### Data types
**Short**
```scala

 spark.time{
      var ind = 0
      println ("Array creation - heap")
      val l2 = new Array[Short](size)
      for(i<-0 to  size - 1){
         l2(i) = 1.toShort
      }
}
```
```bash
Array creation - heap
Time taken: 169 ms
```

**Int**
```scala

 spark.time{
      var ind = 0
      println ("Array creation - heap")
      val l2 = new Array[Int](size)
      for(i<-0 to  size - 1){
         l2(i) = 1
      }
}
```
```bash
Array creation - heap
Time taken: 265 ms
```

**Long**
```scala

 spark.time{
      var ind = 0
      println ("Array creation - heap")
      val l2 = new Array[Long](size)
      for(i<-0 to  size - 1){
         l2(i) = 1L
      }
}
```
```bash
Array creation - heap
Time taken: 475 ms
```

### Data structs