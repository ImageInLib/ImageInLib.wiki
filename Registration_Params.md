The Registration_Params is defined as :

```c
typedef struct
{
	dataType tolerance; // Acceptable tolerance for Energy function
	dataType step_size; // rate of convergence of Gradient descent
	dataType rotation_weight; // Rate of change of rotation
	dataType scaling_weight; // Rate of change of scaling
	dataType translation_weight; // Rate of change of translation
	dataType h; // Voxel lenght
	size_t max_iterations; // Number of registration iterations
	Affine_Parameter affineResults; // Affine transformation struct holder calculated after results
	dataType imageBackground; // Background of image
	bool displayRegistrationStepOutputs; // Toggles display registration progress at each iteration or final results
	bool parallelize; // Use sequential or parallized code
	bool use_clipbox; // Use clipbox region or whole domain
	bool binary_nband; // use narrowband defined as binary or by distance map
	bool use_FSM; // use Fast Sweeping Method or Brute Force method
	char fPathname[100]; //Path to file to store each registration iteration results
} Registration_Params;
```

