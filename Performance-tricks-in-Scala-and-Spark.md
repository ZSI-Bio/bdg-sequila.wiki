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

Tuples
```
 spark.time{

      println ("Array creation - heap")
      val l2 = new Array[Tuple1[Short]](size)
      for(i<-0 to  size - 1){
         l2(i) = Tuple1(1.toShort)
      }
}
```
```bash
Array creation - heap
Time taken: 48808 ms
```

Array of arrays
```scala
spark.time{
      println ("Array of arrays creation - heap")
    val subArraySize=10000
    val l2 = new Array[Array[Short]](size/subArraySize)
    for(i<-0 to  size - 1){

      val outerIndex = i / subArraySize
      val innerIndex = i - (subArraySize*outerIndex)
      if(l2(outerIndex) == null) l2(outerIndex) = new Array[Short](subArraySize)

        l2(outerIndex)(innerIndex) = 1.toShort
      }

    }
```

```bash
Array of arrays creation - heap
Time taken: 463 ms
```