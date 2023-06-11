# [Bi-RNN](https://github.com/hasanmisaii/Deep-Learning-Using-R/blob/d6b25764c5d6ad420d2c22e77b6c646b2b83c2f8/Bi-RNN.R)

```Ruby
 bidirectional(layer_simple_rnn(units, return_sequences = FALSE), input_shape = c(num_features, ncol(train_data) - 1))
```

## In detail 
Here's an explanation of the arguments used in the `layer_bidirectional` function for creating a bidirectional RNN layer in R using the `keras` package:

- `layer_simple_rnn(units, return_sequences = FALSE)`: This argument specifies the simple RNN layer that will be wrapped by the bidirectional layer. The `units` parameter represents the number of units or hidden neurons in the simple RNN layer. You can adjust this value based on your specific requirements. The `return_sequences` parameter is set to `FALSE`, indicating that the RNN layer will only return the output at the last time step.

- `input_shape = c(num_features, ncol(train_data) - 1)`: This argument specifies the input shape of the RNN layer. The `num_features` parameter represents the number of features in your input data, and `ncol(train_data) - 1` represents the number of time steps in your input data. The `-1` is used to exclude the label column from the input shape.

The `layer_bidirectional` function combines the specified RNN layer with a bidirectional wrapper, creating a bidirectional RNN layer. This allows the RNN to process the input sequence in both forward and backward directions, capturing information from both past and future contexts.

I hope this explanation clarifies the arguments used in the `layer_bidirectional` function. Let me know if you have any further questions!