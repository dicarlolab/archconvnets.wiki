We store output of model training in mongodb databases. 

##  Basic Information

Four parameters specify where the checkpoints are stored

    * host -- where the database is.   default is "localhost"

    * port -- what port the database connection is on.  default is 27017

    * checkpoint_db_name -- the name of the database.   the default is "convnet_checkpoint_db"

    * checkpoint_fs_name -- the filesystem (collection) name within the database.   default is "convnet_checkpoint_fs"

If you want to load up the collection, you can do it like this:

    conn = pm.Connection(host, port)
    coll = conn[checkpoint_db_name][checkpoint_fs_name + '.files']

To load the gridfs filesystem:
    
    import gridfs
    fs = gridfs.GridFS(conn[checkpoint_db_name], checkpoint_fs_name)

Or you can do:

    import archconvnets.convnet.gpumodel
    fs = gpumodel.get_checkpoint_fs(host, port, checkpont_db_name, checkpoint_fs_name)


## The record format

The format of each checkpoint database entry is:

    * the record in the checkpoint.files collection.  

    * a blob stored in the filesystem associated with the record.

### The format of the database record

The contents of the record is produced by the function `gpumodel.get_convenient_mongodb_representation`, called on the model state and options objects of the `gpumodel.IGPUModel` object that is current at the time of the checkpoint creation. 

The record contains the following fieds:

   * one field for each of the parameters set in the convnet process that created the record.  That is, all of the command-line options set at the time of the call.   For example:  dp_params. 

   * "experiment_data", a dictionary containing "experiment_id" key.   This is used to collect together all the checkpoints from a "single" experiment. 

   * fields for per-checkpoint data, including: 
        -- "train_outputs": a list of the training costs for all of the batches between this and the previous checkpoint
        -- "test_outputs":  the test cost at the most recent testing batch. 
        -- "epochs": the number of epochs that have elapsed at the time of saving the checkpoint
        -- "batch_num": the number of batches within the most recent epoch that have elapsed
        -- "timestamp": a datetime object containing the time of creation of the checkpoint
         
   * the "layers" field which contains a nested dictionary describing the configuration of the network -- with everything  **except for the filter values**.   These are too large to store in the mongodb record, and are instead stored in the filesystem blob (see below). 


### The format of the filesystem blob.

The blob stored in the file associated with each record contains the full object that originally was stored by the on-disk storage system.   Specifically, it is a pickle of the following dictionary:

    dic = {'op':  the OptionsParser object
           'model_state': the complete model state including all the filters}

The record in the collection described in the previous section contains all of this information EXCEPT for the filter values. 


## Loading a specific record:

The gpumodel.IGPUModel.load_checkpoint_from_db method provides a convenient way to load checkpoints:

    X = gpumodel.IGPUModel.load_checkpoint_from_db(query, 
                  checkpoint_fs_host, checkpoint_fs_port, 
                  checkpoint_db_name, checkpoint_fs_name, only_rec=False)

The `query` is the mongodb query to specify the checkpoint.   The code will return the most recent record that matches the query.  The object `X` that is returned is a dictionary that contains three keys:

     'rec' -- the record from the filesystem

     'op' -- the unpickled OptionsParser object from the stored blob

     'model_state' -- the unpickled model_state dictionary from the stored blob (with the filters)

If you only want to get the "rec" (and not wait for the potentially large filter object to be unpickled and sent, you can pass `only_rec=True` to the `load_checkpoint_from_db` method. 

You can of course also load record information directly from the collection object.   

##Plotting loss values over time:

Here is some example code for plotting losses (assuming `conn` is a connection to the right mongodb). 

   
    coll = conn['convnet_checkpoint_db']['convnet_checkpoint_fs.files']
    edata = {'experiment_data.experiment_id': "synthetic_training_rosch_category"}
    A = np.array([x['test_outputs'][0]['logprob'][0] for x in coll.find(edata, 
              fields=['test_outputs', 'epoch', 'batchnum', 'testing_freq',   
                     'dp_params.batch_size']).sort('timestamp')])
    B = np.array([np.mean([y[0]['logprob'][0] for y in x['train_outputs']]) for x in coll.find(
              edata, 
              fields=['train_outputs', 'epoch', 'batchnum', 'testing_freq', 
                      'dp_params.batch_size']).sort('timestamp')])
    xticks = np.arange(1, len(A) + 1) * x['testing_freq'] * x['dp_params']['batch_size']
    fig = plt.figure(figsize=(20, 5))
    p = plt.subplot(1, 2, 1)
    l0 = plt.plot(xticks, A)
    l1 = plt.plot(xticks, B)
    plt.legend((l0[0], l1[0]), ('test', 'train'))
    plt.title('Logprob %.2f' % A[-10:].mean())

    A = np.array([x['test_outputs'][0]['logprob'][1] for x in coll.find(
             edata, 
              fields=['test_outputs', 'epoch', 'batchnum']).sort('timestamp')])
    B = np.array([np.mean([y[0]['logprob'][1] for y in x['train_outputs']]) for x in coll.find(
             edata, 
              fields=['train_outputs', 'epoch', 'batchnum']).sort('timestamp')])
    p = plt.subplot(1, 2, 2)
    l0 = plt.plot(xticks, A)
    l1 = plt.plot(xticks, B)
    plt.legend((l0[0], l1[0]), ('test', 'train'))
    plt.title('Error Rate %.2f' % A[-10:].mean())

In this code, the training error is averaged over the timepoints between the checkpoints.   