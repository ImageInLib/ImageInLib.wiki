The dataType can either be of single or double precision as it is set in the library.

```
#!c


#ifndef USE_DOUBLE_PRECISION
typedef float dataType;
#else
typedef double dataType;
#endif // USE_DOUBLE_PRECISION
```