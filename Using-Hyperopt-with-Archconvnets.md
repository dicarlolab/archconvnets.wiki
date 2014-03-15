First, I start a screen session on the headnode from which the archconvnets hyperopt process runs.  In this screen session, I import the relevant code and create an experiment object:

     import archconvnets.hyperopt.cifar_prediction as cf
     exp = cf.cifar_random_experiment_intermediate2('cifar_prediction_intermediate2_test0')

Then I run it:
     
     import sys
     exp.run(sys.maxint)

   
