# [BiLSTM](https://github.com/hasanmisaii/Deep-Learning-Using-R/blob/b76e505b5e4951ec3cbf50fbe45acd3af7251123/BiLSTM.R)

```Ruby
bidirectional(layer_lstm(units, return_sequences = FALSE, go_backwards = FALSE),
                   backward_layer = layer_lstm(units, return_sequences = FALSE, go_backwards = TRUE),
                   merge_mode = "concat",
                   input_shape = c(num_features, ncol(train_data)-1))
```
