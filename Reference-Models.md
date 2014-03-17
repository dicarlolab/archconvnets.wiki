One reference model is saved so far:
```
import gpumodel
fs = gpumodel.get_checkpoint_fs(host, port, 'convnet_checkpoint_db', 'reference_models')
```
I inserted the model with the following experiment_data key:
{'experiment_id': 'imagenet_training_reference_0'}