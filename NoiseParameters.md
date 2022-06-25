The NoiseParameters is defined as

```c
typedef struct {
	float salt_pepper_density, multiplicative_variance;
	int additive_value;
	dataType fgMin, bgMax;
} NoiseParameters;
```

- salt_pepper_density - percentage of salt and pepper noise to add. Range between 0-1
- multicative_variance - amount of unwanted signal to add.
- additive_value - int value that specifies that range of noise to add to the original values