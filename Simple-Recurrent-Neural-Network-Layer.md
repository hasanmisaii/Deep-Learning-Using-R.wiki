[SRNN](https://github.com/hasanmisaii/Deep-Learning-Using-R/blob/0bf9243a6ac6afae618783937a95f4f0c911b18e/RNN.R)

```Ruby
layer_rnn(units, input_shape = c(num_features, ncol(train_data) - 1), implementation = 2, activation = 'tanh', return_sequences = FALSE) 
```

## In detail!
Here's an explanation of the arguments used in the `layer_rnn` function:

- `units`: The number of units (neurons) in the recurrent layer. It determines the dimensionality of the output space and the number of parameters to learn.
- `input_shape`: The shape of the input data. In this case, `c( num_features, ncol(train_data) - 1)` represents a tuple specifying the input shape. `num_features` represents the length of the input sequence, and `ncol(train_data) - 1` represents the number of features (variables) in the input data.
- `implementation`: An integer value (1 or 2) that specifies the implementation mode of the recurrent layer. `1` corresponds to the "standard" mode, while `2` corresponds to the "fast" mode. The "fast" mode is usually more efficient but might yield slightly different results.
- `activation`: The activation function to use within the recurrent layer. In this case, `'tanh'` refers to the hyperbolic tangent activation function, which is the default activation function for a simple RNN layer. Other activation functions like `'relu'` or `'sigmoid'` can also be used.
- `return_sequences`: A Boolean value indicating whether to return the full sequence of outputs (`TRUE`) or only the output at the last time step (`FALSE`). Setting it to `FALSE` means the layer will only return the output at the last time step.

