# Simplified models

The naming convention is that only changes from the reference simplified model (in unsupervised/simplified_models/configs/layer_3layer_256_linear.cfg) are indicated in the filename/experiment key. The reference model is simply a 3 layer model (filter sizes 7, 5, and 3), with only max pooling non-linearities (window sz 3, stride 2). There are no ReLUs or normalization layers.

The training commands are in unsupervised/simplified_models/.

The number (256 or 128) indicates the number of filters. All layers have the same number of filters. 128 models can be run on the 480 cards. For simplicity, all the pooling parameters are identical at every layer.

**256 models being trained:**
* 256 (the reference)
* 256, 4 layers
* 256, 5 layers
* 256 filter sizes 8, 6, 3
* 256 filter sizes 11, 5, 3

**128 models being trained:**
* 128 (the reference; note: restart on munctional0)
* 128 pooling window sz 4
* 128 pooling window sz 2
* 128 pooling stride 3
* 128 pooling window sz 4, pooling stride 3
* 128 filter sizes 7, 5, 4
* 128 filter sizes 7, 6, 3

**64 models being trained:**
* 64 (the reference; assuming it has any amount of performance, this might be good for preliminary filter substitutions for learning procedures that take more time to learn filters)