Welcome to the om-xmm wiki!

OM-XMM is an external library for o7. It integrates a XMM object which allows users to train HHMM with a few samples of labelled data, and then use the trained model for classification. HHMM are fit for being trained on a few examples of temporal data. Any type of data can be used as an input, as long as it consists in a list of temporal descriptors (time series).

# The XMM object in OpenMusic
Create a new XMM object by typing xmmobj in the new box editor.

## Entries : 
### Dataset :
The dataset entry is used to give some data for the model to train. The data format must be as follow : 
* A list of labelled samples.
* Each labelled samples is a list of 2 elements : 
   * A list of "descriptors", each descriptor being a list of floats (corresponding to the time series), all of the same length
   * A string containing the label of the class of the sample

### Hidden States

### Gaussians

### Regularization

# Train a model

# Run a model

# Test a model

## Displaying testing results 