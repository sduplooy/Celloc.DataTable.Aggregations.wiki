Assume the following table:
```
A1, B1, C1
A2, B2, C2
A1, B3, C3
```

To group rows, by column, use the `Group By` method which returns an enumerable of `DataRowGrouping`:

```C#
var result = myDataTable.GroupBy("A1:A?")

//result[0].Key = "A1"
//result[0] = { 
// { "A1", "B1", "C1" }, 
// { "A1", "B3", "C3" } 
//}

//result[1].Key = "A2"
//result[1] = { 
// { "A2", "B2", "C2" }, 
//}
```

or

```C#
var result = myDataTable.GroupBy(((0,0),(0,2)))

//result[0].Key = "A1"
//result[0] = { 
// { "A1", "B1", "C1" }, 
// { "A1", "B3", "C3" } 
//}

//result[1].Key = "A2"
//result[1] = { 
// { "A2", "B2", "C2" }, 
//}
```