Move to convnet folder first
```
cd archconvnets/archconvnets/convnet
ipython
```

Load the model (see [database format](https://github.com/dicarlolab/archconvnets/wiki/Convnet-Checkpoint-Database-Storage-Format,-Access-and-Usage) for more details)

``` python
import gpumodel
edata = {'experiment_data.experiment_id':'nyu_model'}
X = gpumodel.IGPUModel.load_checkpoint_from_db(edata, 'localhost', 29101, 'nyu_model', 'models', only_rec=False)
```

From this dictionary, split it up into a blob and the meta

```
import cPickle
import collections
blob_dict = collections.OrderedDict([("model_state", X['model_state']), ("op", X['op'])])

blob = cPickle.dumps(blob_dict, protocol=cPickle.HIGHEST_PROTOCOL)
```
Load the reference model grid file system
```
import pymongo as pm
import gridfs
db = pm.MongoClient(port=29101)['reference_models']
fs = gridfs.GridFS(db, 'models')
```
Store the blob and record in the standard format
```
fs.put(blob, **X['rec'])
```




