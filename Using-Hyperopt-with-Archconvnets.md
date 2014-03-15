# Basic idea

The basic idea of running hyperopt is to 
    * specify a "bandit evaluation function", that is a function which takes in parameters and returns a result dictionary (with a loss value).  In a very general sense, this is the "metric" against which the parameter choice is being tested
    * and a large parameter space which specifies the ranges over which the parameters can vary. 

What a nontrivial hyperparameter optimization algorithm (such as TPE) will do is to run a bunch of examples and a by looking at the history of losses, build some kind of statistical model of the mapping between parameters and loss values.   It then uses that model to figure out how to make increasingly good (low loss) suggestions of new parameters to try by restricting drawing from a subset of parameters that the statistical model indicates are likely to minimize the loss.  

An example of the bandit is:
    
    archconvnets.hyperopt.cifar_prediction.cifar_prediction_bandit

This bandit specifies the parameter space (`cifar_params.template_func`) and the function used to determine how good a given draw from the parameter space is (`cifar_prediction_bandit_evaluate`). 

#Code Issues

The hyperopt object that is the interface to be working with the "experiment".   The model 

    archconvnets.hyperopt.hyperopt_helpers.py

is the main interface to hyperopt.  In writing a hyperopt experiment, you'll want to basically mimic the way that thsi code is called in
   
    archconvnets.hyperopt.cifar_prediction.cifar_random_experiment


#Data storage

Hyperopt stores results in a database.  You can see in the various functions in the model `cifar_prediction.cifar_random_experiment*` how the port and hostname of the hyperopt results database are specified 

The convnet process also stores its results in a database.   In this archcovnets case, the bandit evaluation function calls the convnet training process, so there are two loops:  the "outer loop" associated with the hyperopt process, and the "inner loop" associated with the convnet bbackprop filter training process. 
  
# How to run the process. 
First, start a screen session on the headnode from which the archconvnets hyperopt process runs.  In this screen session, import the relevant code and create an experiment object:

     import archconvnets.hyperopt.cifar_prediction as cf
     exp = cf.cifar_random_experiment_intermediate2('cifar_prediction_intermediate2_test0')

Then run it:
     
     import sys
     exp.run(sys.maxint)

Also start up some worker processes   

       BANDIT_GPU=1 hyperopt-mongo-worker --mongo=localhost:22334/cifar_predictions_random_experiment_new --workdir=/home/yamins/archconvnets/archconvnets/convnet/ --max-consecutive-failures=100 > /home/yamins/error_kraken1_1.txt 2>&1


hyperopt results database is specific dbname

hyperopt worker command exampld



# Important Details

Use dicarlolab master branch of pyll. 
