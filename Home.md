Welcome to the om-xmm wiki!

OM-XMM is an external library for o7. It integrates a XMM object which allows users to train Hierarchical Hidden Markov Models (HHMM) with a few samples of labelled data, and then use the trained model for classification. HHMM are fit for being trained on a few examples of temporal data. Any type of data can be used as an input, as long as it consists in a list of temporal descriptors (time series).

# The XMM object in OpenMusic
Create a new XMM object by typing xmmobj in the new box editor.

## Inputs : 
### Dataset : (list)
The dataset input is used to give some data for the model to train. The data format must be as follow : 
* A list of labelled samples.
* Each labelled samples is a list of 2 elements : 
   * A list of **descriptors**, each descriptor being a list of floats (corresponding to the time series)
   * A string containing the **label** of the class of the sample (20 characters maximum)

The descriptors can be seen as a matrix, with the descriptor id as first dimension, and time as second dimension. Throughout the samples used for training, the number of descriptors (first dimension) must stay the same. However, their size time wise (second dimension) can vary from one sample to another, but descriptors within one sample need to have the same length.  

_Here is an example of how to format data for one sample, having in input an IAE object, a list describing the sample (t1 t2 label), and a list of descriptors to keep_
![](images/extrdescr.png)

### States : (integer)
The states input corresponds to the number of hidden states for the Hidden Markox Model. The default value is 10. The more complex the data is (e.g. more descriptors), the more hidden states will be needed.

### Gaussians : (integer)
XMM is a combination of Gaussian Mixture Models (GMM) and HHMM. That means the observed states of the HHMM are found using GMMs. 
Thus, the gaussians input allows you to set the number of gaussians for the GMMs. The default value is set to 1. More gaussians might be needed to recognize complex and sparse data.

### Regularization : (list)
The regularization input corresponds to the regularization coefficients (offsets added to the covariance matrices of the Gaussian distributions at each re-estimation in the algorithm). It consists in two values : 
– Relative regularization: offset relative to data-variance.
– Absolute rgularization: minimum offset value.
With that same order, the regularization input expects a list of 2 floats between 0 and 1 (excluded). Default value is set to (0.05 0.01)

_Finding the right parameters for your model can be quite hard and confusing, but don't worry, tools are there to help you in that process (see the hyperparameter optimization section)._

## Outputs 
The outputs of the XMM object correspond to the inputs. 
The Dataset output can be used to test the model (see the Test a model section).

# Train a model
Evaluating the xmm object in your patch will train a HHMM model with the data and parameters set at the inputs. 
Training can take a while if there is a big amount of data or if the number of hidden states is high.

See in the console when the model is done training. 

[Example patch of training a model from a wav file ](https://github.com/openmusic-project/om-xmm/blob/master/patches-om7/train-from-wav.opat)
![](images/train-from-wav.png)

# Run a model
Once your model is trained, you can use it to classify new unlabelled data, using the run function. Block the xmm box to avoid retraining at each prediction. 

## Inputs
Plug the trained xmm object's _self_ output into the _model_ input of the run function.
The data input expects the same format as in the samples for training (dataset input), without the label (only the list of descriptors). The number of descriptors (first dimension of the matrix) must be the same as in the training. 

## Output
When you evaluate the run function, it outputs the label (as a string) corresponding to the likeliest class for the data in input.

# Test a model
The test function helps measuring a model's performance at the recognition task, given a dataset. To do so, for each sample given in input, it compares the actual class and predicted class. Counting the errors and the successes, an accuracy is output.  

## Inputs 
Plug the trained xmm object's _self_ output into the _model_ input of the test function.
The Dataset input expects the exact same format as the dataset input of the xmm object : a list of labelled samples. 
The dataset used for training can be used for testing by plugging in the dataset output of the xmm object. 

## Outputs
The accuracy measure (between 0 and 1) is output by the function when evaluated. 1 means the model has successfully classified every sample, 0 means it didn't predict the right class of any sample. 

# Displaying testing results 
To better understand the model's behaviour, the xmm object stores the errors and successes encountered throughout testing. The user can access these informations with two distinct functions, after the test function has been evaluated. 
For both of them, plug the tested xmm object's _self_ output into the _self_ input.

## Get-errors
Get-errors prints in the console the number of errors for each label to predict. 

## Get-confusion-matrix
This function outputs a 2d-array object containing the confusion matrix of the test. 
Plug its output to the _self_ input of a 2d-array object to display the matrix.

The rows correspond to the actual classes, and the column the predicted classes. 
Thus, 0.17 at "A"x"B" indicates that 17% of the samples of the "A" class were classified as "B".
The numbers on the right column of the matrix indicate the total number of samples for each class.

