The library currently supports the following data types:

* Double
* Float
* int
* Unsigned int
* Unsigned char

These are represented in a enum defined as follows:

```
#!c++

typedef enum{
	dta_UChar,
	dta_Int,
	dta_UInt,
	dta_Flt,
	dta_Dbl
} vtkDataType;
```

When setting the [vtkFileInfo](https://bitbucket.org/deaspo/vtkproject/wiki/VTK%20File%20Info%20Struct), set the vtkdataType with any of the above enum.