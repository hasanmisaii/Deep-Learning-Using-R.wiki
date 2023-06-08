# [ANN Layer](https://github.com/hasanmisaii/Deep-Learning-Using-R/blob/fff14e3f0fedb41036e202597a908af78e57b621/Simple_ANN.R)

```ruby
model %>%
  layer_dense(units, input_shape = c(num_features))
```
## Details
In the Keras package in R, you can use the layer_dense function to add a fully connected (dense) layer to your model. The units argument specifies the number of neurons in the dense layer, and the input_shape argument defines the shape of the input data.

In the above code, the layer_dense function is used to add a dense layer with the specified number of units and the input shape of num_features. The input shape is typically defined as a vector representing the number of features in your data.

Please note that you may need to add more layers and compile the model before training or making predictions. This example only shows the addition of a single dense layer.