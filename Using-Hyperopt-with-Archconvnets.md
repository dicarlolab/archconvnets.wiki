First, I start a screen session on the headnode from which the archconvnets hyperopt process runs.  In this screen session, I import the relevant code and create an experiment object:

     import archconvnets.hyperopt.cifar_prediction as cf
     exp = cf.cifar_random_experiment_intermediate2('cifar_prediction_intermediate2_test0')

Then I run it:
     
     import sys
     exp.run(sys.maxint)

The base code that this is dealing with is cifar_random_experiment

I also start up some worker processes   

hyperopt results database is specific dbname


hyperopt worker command exampld

    BANDIT_GPU=1 hyperopt-mongo-worker --mongo=localhost:22334/cifar_predictions_random_experiment_new --workdir=/home/yamins/archconvnets/archconvnets/convnet/ --max-consecutive-failures=100 > /home/yamins/error_kraken1_1.txt 2>&1