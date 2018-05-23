Assume the following table:
```
Price, 10.50, 5, 4.35
Price, 20.20, 2, 2.47
Price, 30.60, 3, 8.75
```

To find the max value, in a column, use the `Max<T>` method:

```C#
var result = myDataTable.Max<decimal>("B1:B?")
//result: 30.60
```

or

```C#
var result = myDataTable.Sum<decimal>(((1,0),(1,2)))
//result: 30.60
```