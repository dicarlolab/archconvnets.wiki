# Basic idea

The basic idea of running hyperopt is to 
    * specify a "bandit evaluation function", that is a function which takes in parameters and returns a result dictionary (with a loss value).  In a very general sense, this is the "metric" against which the parameter choice is being tested
    * and a large parameter space which specifies the ranges over which the parameters can vary. 

In this archcovnets case, the bandit evaluation function calls the convnet training process, so there are two loops:  the "outer loop" associated with the hyperopt process, and the "inner loop" associated with the convnet backprop filter training process.   The hyperopt process acts over the architectural variables in the model, while the convnet process acts on the filter values. 

What a nontrivial hyperparameter optimization algorithm (such as TPE) will do is to run a bunch of examples and a by looking at the history of losses, build some kind of statistical model of the mapping between parameters and loss values.   It then uses that model to figure out how to make increasingly good (low loss) suggestions of new parameters to try by restricting drawing from a subset of parameters that the statistical model indicates are likely to minimize the loss.  

An example of the bandit is:
    
    archconvnets.hyperopt.cifar_prediction.cifar_prediction_bandit

This bandit specifies the parameter space (`cifar_params.template_func`) and the function used to determine how good a given draw from the parameter space is (`cifar_prediction_bandit_evaluate`). 

#Code Issues

The hyperopt object that is the interface to be working with the "experiment".   The code in

    archconvnets.hyperopt.hyperopt_helpers.py

is the main interface to hyperopt.  In writing a hyperopt experiment, you'll want to basically mimic the way that this code is called in
   
    archconvnets.hyperopt.cifar_prediction.cifar_random_experiment

However, the way you do this is really up to you. 

#Data storage

##Hyperopt results database ("outer loop" storage)
 
Hyperopt stores results of the "outer loop" architectural parameter optimization in a hyperopt results database.  The name of the database is up to you, but the collection within that database is always called `jobs`.   You can see how in the various functions in the model `cifar_prediction.cifar_random_experiment*` how the port and hostname of the hyperopt results database are specified.   The default port is 22334, and the default database is on dicarlo5.mit.edu (locahost:22334, or whatever port you ssh to).  In the code examples in `cifar_prediction.py`, `dbname` refers to the name of the results datase. 

##Convnet checkpoint database ("inner loop" storage)

During each parameter evaluation in the hyperopt outer loop, there is a call to the convnet training process. This convnet process also stores its results in a database (see the tutorial on convnet checkpoint storage and format).   This is not the same database as the hyperopt result database.  You can chance what port that database is on (or the names of the convnet checkpoint db and fs) by modifying the arguments to the IGPUmodel model call shown in 
    
    archconvnets.hyperopt.cifar_predictions.cifar_prediction_bandit_evaluate

The way to do this is to add/change arguments to the "oppdict", which is passed to the 


# How to run the hyperopt process. 
First, start a screen session on the headnode from which the archconvnets hyperopt process runs.  In this screen session, import the relevant code and create an experiment object:

     import archconvnets.hyperopt.cifar_prediction as cf
     exp = cf.cifar_random_experiment_intermediate2('cifar_prediction_intermediate2_test0')

Then run it:
     
     import sys
     exp.run(sys.maxint)

Also start up some worker processes   

       BANDIT_GPU=1 hyperopt-mongo-worker --mongo=localhost:22334/cifar_predictions_random_experiment_new --workdir=/home/yamins/archconvnets/archconvnets/convnet/ --max-consecutive-failures=100 > /home/yamins/error_kraken1_1.txt 2>&1

Notice that the environment variable "BANDIT_GPU" is used to specify which gpu to use.  The setting for this environment variable is read by the bandit evaluation function.  The --mongo setting points to the database where hyperopt jobs are put -- e.g. the `dbname` parameter discussed above. 

The worker processes will automatically look at the hyperopt database, see which jobs are new (e.g. haven't been evaluated yet), run them, and put the results back.   I typically run the worker processes in there own screen sessions and periodically monitor them. 

All during the process, you can then look in the hyperopt database to see which jobs are new, running, finished (correctly, with a loss value) or terminated in errror.  

# Important Details

Use dicarlolab master branch of pyll.   See https://github.com/dicarlolab/pyll.git.  
