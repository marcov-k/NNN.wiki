Complete C# API documentation - only shows publicly exposed classes and functions.<br>
Also refer to the [Mathematical Definitions Documentation](https://github.com/marcov-k/NNN/wiki/Mathematical-Definitions) for the exact formulas used by the API's functions.
##

## Trainers
Classes for handling the training of neural networks.

##
### (Standard) Trainer - Class
#### Overview
Provides standard supervised training functionality using predefined training datasets and optional testing datasets.
<br>

#### Using Directive
```
using NNNCSharp.Components.Trainers;
```
<br>

#### Properties
  - public Model Model { get; private set; } - stores the neural network being trained by the instance - updated to the best-performing version after every Train() call
<br>

#### Constructor
##### Signature:
```
public Trainer(Model model, Optimizer optimizer, Cost cost, float maxGradNorm = 1.0f);
```
##### Parameters:
  - model - the neural network to train
  - optimizer - the optimizer class to use for parameter updates
  - cost - the cost function to use during loss calculation
  - maxGradNorm - the maximum gradient norm to clip gradients to
##### Purpose / Functionality:
Initializes a new Trainer instance to train the given neural network model.
<br>
<br>

#### Train - Function
##### Signature:
```
public void Train(BatchBuffer batchBuffer, int batchSize, int epochs, bool batchAllInputs = true,
Func<Model, int, bool>? testFunc = null, bool decayLR = true, float minLRFraction = 0.1f, int testEvery = 100,
int testLength = 1000);
```
##### Parameters:
  - batchBuffer - BatchBuffer instance to sample training batches from
  - batchSize - the number of input-target pairs to use per training batch
  - epochs - the total number of epochs to train for
  - batchAllInputs - whether to train on the maximum possible number of training batches every epoch - does not repeat any input-target pairs in a single epoch
  - testFunc - optional fitness test function to use for performance evaluation - should receive the training neural network and test index as arguments and return whether the model successfully past the performance test - performance tests will be skipped if left null
  - decayLR - whether to decay the learning rate over the course of training - uses a single-cycle Cosine Annealing Learning Rate Decay function
  - minLRFraction - the minimum fraction of its initial value to which the learning rate is allowed to decay - will be reached on the final epoch
  - testEvery - the number of epochs to run between performance evaluations
  - testLength - number of times to run the fitness test function for each performance evaluation
##### Purpose / Functionality:
Trains the model contained in the instance for a given number of epochs. If provided with a fitness function (testFunc), will cache the best-performing model at each performance evaluation and store the overall best-performing version in the instance's Model property after the final training epoch. The trained model should always be read from the instance's Model property after calling Train().

##
## Optimizers

## Cost Functions

## Models

## Layers

## Activation Functions

## Environments

## Buffers / Records

## Save System