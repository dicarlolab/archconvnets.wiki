Preliminary
----------------
First, create a dataset object (see dldata.stimulus_sets.dataset_templates for ImageDatasetBase which you can extend)

Next, install this package and dldata (see readmes of each for how to install)

You need to know how many batches are in your dataset. This can be computed as such:

```python
import numpy as np
batchsize = 128 # A good choice for the NYU model since it is large
np.ceil(float(len(dataset.meta))/batchsize)
```


Now you can use extractnet.py to extract images. Here is an example:


Example Commands
---------------
To extract the model (The last pooling layer, and the fully connected layer above that) on HvM:

python extractnet.py --test-range=0-44 --train-range=0 --data-provider=general-cropped --checkpoint-fs-port=29101 --checkpoint-fs-name=models --checkpoint-db=reference_models --load-query='{"experiment_data.experiment_id": "nyu_model"}' --feature-layer=pool5,fc6 --data-path=/export/storage2/ardila/hvm_batches --dp-params='{"crop_border": 16, "meta_attribute": "obj", "preproc": {"normalize": false, "dtype": "float32", "resize_to": [256, 256], "mode": "RGB", "mask": null, "crop":null}, "batch_size": 128, "dataset_name": ["dldata.stimulus_sets.hvm", "HvMWithDiscfade"]}' --write-db=1 --write-disk=0

For the imagenet challenge set:

python extractnet.py --test-range=0-5039 --train-range=0 --data-provider=general-cropped --checkpoint-fs-port=29101 --checkpoint-fs-name=models --checkpoint-db=reference_models --load-query='{"experiment_data.experiment_id": "nyu_model"}' --feature-layer=pool5,fc6 --data-path=/export/storage2/ardila/small_challenge_batches --dp-params='{"crop_border": 16, "meta_attribute": "synset", "preproc": {"normalize": false, "dtype": "float32", "resize_to": [256, 256], "mode": "RGB", "mask": null, "crop":null}, "batch_size": 256, "dataset_name": ["imagenet.dldatasets", "ChallengeSynsets2013_offline"]}' --write-db=1 --write-disk=0


Options
You can check what each of these options mean by running

python extractnet.py (in archconvnet/archconvnet/convnet/)

python convnet.py

* Make sure to use the dp-params settings that are same as the one used to train the model you are extracting

Using the features
---------------------
The features will now be available to the dataset via a lazy array using the dldata.stimulus_sets.get_features() method. (See documentation in ImageDatasetBase for get_features and get_extractions)
