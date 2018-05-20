Assume the following table:
```
10.50, 5, 4.35
20.20, 2, 2.47
30.60, 3, 8.75
```

To sum the values, in a column, use the `Sum<T>` method, where T is a numerical type:

```C#
var result = myDataTable.Sum<decimal>("A1:A?")
//result: 61.30
```

or

```C#
var result = myDataTable.Sum<decimal>(((0,0),(0,2)))
//result: 61.30
```