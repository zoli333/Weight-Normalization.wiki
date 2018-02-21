Weight Normalization complete implementation code:

The implementation contains all the weight normalization codes from the article. 

Some thoughtful things:

- The code uses templates. The weight-norm part and basic batch-norm part was straightforward to implement. For the mean only batch-normalization part the pop_mean variable was moved out as a global variable bot in conv2d and dense functions. The reason was for that is that for weight normalization, the initialization was defined. But calling this step in train.py the mean only batch-normalization function, and pop_mean variable for this was constructed after initialization. But in initialization the pop_mean variable was not set. So I moved this out as a "global" variable in both conv2d and dense functions, and passed as a parameter for mean_only_batchnormalization_impl function. This way the variable was created at before initialization step, and this could be reused when the training phase comes. But for this I had to know the dimension for pop_mean variable: which' shape [num_filters] for conv2d and [num_units] 1D vectors for the dense layers.







