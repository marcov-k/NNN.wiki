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
<br>

#### Using Directive
```
using NNNCSharp.Components.Trainers;
```
<br>

#### Properties
  - public [Model](#models) Model { get; private set; } - stores the neural network being trained by the instance - updated to the best-performing version after every Train() call
<br>

#### Constructor
##### Signature:
```
public Trainer(Model model, Optimizer optimizer, Cost cost, float maxGradNorm = 1.0f);
```
##### Parameters:
  - [Model](#models) model - neural network to train
  - [Optimizer](#optimizers) optimizer - optimizer instance to use for parameter updates
  - [Cost](#costs) cost - cost function instance to use during loss calculation
  - float maxGradNorm - maximum gradient norm to clip gradients to
##### Purpose / Functionality:
Initializes a new Trainer instance to train the given neural network model.
<br>
<br>

#### Train - Function
##### Signature:
```
public void Train(BatchBuffer batchBuffer, int batchSize, int epochs, bool batchAllInputs = true,
    Func<Model, int, bool>? testFunc = null, bool decayLR = true, float minLRFraction = 0.1f,
    int testEvery = 100, int testLength = 1000);
```
##### Parameters:
  - [BatchBuffer](#buffers--records) batchBuffer - BatchBuffer instance to sample training batches from
  - int batchSize - number of input-target pairs to use per training batch
  - int epochs - total number of epochs to train for
  - bool batchAllInputs - whether to train on the maximum possible number of training batches every epoch - does not repeat any input-target pairs in a single epoch
  - Func<[Model](#models), int, bool>? testFunc - optional fitness test function to use for performance evaluation - should receive the training neural network and test index as arguments and return whether the model successfully past the performance test - performance tests will be skipped if left null
  - bool decayLR - whether to decay the learning rate over the course of training - uses a single-cycle Cosine Annealing Learning Rate Decay function
  - float minLRFraction - minimum fraction of its initial value to which the learning rate is allowed to decay - will be reached on the final epoch
  - int testEvery - number of epochs to run between performance evaluations
  - int testLength - number of times to run the fitness test function for each performance evaluation
##### Purpose / Functionality:
Trains the model contained in the instance for a given number of epochs. If provided with a fitness function (testFunc), will cache the best-performing model at each performance evaluation and will store the overall best-performing version in the instance's Model property after the final training epoch. __The trained model should always be read from the instance's Model property after calling Train().__

##
### DQNTrainer - Class
#### Overview
Provides Deep Q-Learning (DQN) training functionality for environments with discrete action spaces. Supports both solo and self-play environments.
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Trainers;
```
<br>

#### Properties
  - public [Model](#models) Agent { get; private set; } - stores the neural network agent being trained by the instance - updated to the best-performing version after every Train() call
<br>

#### Constructor
##### Signature:
```
public DQNTrainer(Model agent, DQNEnvironment environment, Optimizer optimizer, Cost cost,
    int trainEvery = 4, float discount = 0.995f, float exploration = 1.0f, float explorationDecay = 0.99f,
    float minExploration = 0.01f, int replayBufferSize = 10000, int batchSize = 64, int agentBufferSize = 5,
    int opponentCopyRate = 100, int minRandomOpponentEpisodes = 200, float tau = 0.005f,
    float maxGradNorm = 1.0f, int minExperiences = 1000);
```
##### Parameters:
  - [Model](#models) agent - neural network to train
  - [DQNEnvironment](#environments) environment - discrete environment instance to train the agent in
  - [Optimizer](#optimizers) optimizer - optimizer instance to use for parameter updates
  - [Cost](#costs) cost - cost function instance to use during loss calculation
  - int trainEvery - number of environment steps between agent training steps
  - float discount - discount factor to apply during Q-Value estimation
  - float exploration - initial exploration rate to use
  - float explorationDecay - factor by which to decay the learning rate after every training episode
  - float minExploration - minimum exploration rate to decay to
  - int replayBufferSize - number of experiences to store for replay during training
  - int batchSize - number of experiences to include in each training batch
  - int agentBufferSize - number of frozen past agent versions to store - used as opponents in self-play environments
  - int opponentCopyRate - number of training episodes between agent versions being frozen to use as opponents - only applicable to self-play environments
  - int minRandomOpponentEpisodes - minimum number of episodes which must be played against a random opponent - only applicable to self-play environments
  - float tau - tau value to use during smooth target model parameter updates
  - float maxGradNorm - maximum gradient norm to clip gradients to
  - int minExperiences - minimum number of stored experiences required prior to starting training
##### Purpose / Functionality:
Initializes a new DQNTrainer instance to train the given neural network.
<br>
<br>

#### Train - Function
##### Signature:
```
public void Train(ref FIFOBuffer<Episode>? episodeBuffer, int episodes = 1000, int testEvery = 100,
    int testEpisodes = 5000);
```
##### Parameters:
  - ref [FIFOBuffer<Episode>](#buffers--records)? episodeBuffer - optional buffer to store recent training episodes in - can be used to view previous episodes after training is completed
  - int episodes - number of episodes to train for
  - int testEvery - number of episodes between performance evaluations
  - int testEpisodes - number of episodes to run during each performance evaluation
##### Purpose / Functionality:
Trains the agent contained in the instance for a given number of episodes. Will use the environment's fitness function to cache the best-performing agent at each performance evaluation and will store the overall best-performing version in the instance's Model property after the final training episode. __The trained agent should always be read from the instance's Model property after calling Train().__

##
## Optimizers
Classes for handling neural network parameter updates.

##
### Optimizer - Abstract Class
#### Overview
Base class defining general optimizer functionality and signatures. Can be inherited from to define custom optimizer functions.
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Optimizers;
```
<br>

#### Properties
  - public float LR { get; set; } - learning rate factor applied during parameter updates
<br>

#### Constructor
##### Signature:
```
public Optimizer(float learningRate);
```
##### Parameters:
  - float learningRate - learning rate factor to apply during parameter updates
##### Purpose / Functionality:
Serves as the default constructor for all optimizers.
<br>
<br>

#### Step - Function
##### Signature:
```
public abstract void Step(Tensor parameter, int iterations);
```
##### Parameters:
  - [Tensor](#tensors) parameter - parameter tensor to update values of
  - int iterations - number of times the neural network's parameters have been updated - used as part of certain optimizer step functions
##### Purpose / Functionality:
Abstract function declaration used by all optimizer parameter update functions.

##
### SGD - Class
#### Overview
Stochastic Gradient Descent optimizer. Inherits from [Optimizer](#optimizer---abstract-class).
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Optimizers;
```
<br>

#### Properties
  - public float LR { get; set; } - learning rate factor applied during parameter updates
<br>

#### Constructor
##### Signature:
```
public SGD(float learningRate) : base(learningRate);
```
##### Parameters:
  - float learningRate - learning rate factor to apply during parameter updates
##### Purpose / Functionality:
Creates a new Stochastic Gradient Descent optimizer instance.
<br>
<br>

#### Step - Function
##### Signature:
```
public override void Step(Tensor parameter, int iterations);
```
##### Parameters:
  - [Tensor](#tensors) parameter - parameter tensor to update values of
  - int iterations - number of times the neural network's parameters have been updated - not used for SGD optimization
##### Purpose / Functionality:
Updates the parameter tensor's values based on the current stored gradients using the Stochastic Gradient Descent optimizer function.

##
### Adam - Class
#### Overview
Adaptive Moment Estimation optimizer. Inherits from [Optimizer](#optimizer---abstract-class).
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Optimizers;
```
<br>

#### Properties
  - public float LR { get; set; } - learning rate factor applied during parameter updates
<br>

#### Constructor
##### Signature:
```
public Adam(float learningRate, float beta1 = 0.9f, float beta2 = 0.999f, float epsilon = 1e-8f,
    float weightDecay = 0.0f) : base(learningRate);
```
##### Parameters:
  - float learningRate - learning rate factor to apply during parameter updates
  - float beta1 - exponential decay rate of first moment estimates
  - float beta2 - exponential decay rate of second moment estimates
  - float epsilon - epsilon value to use in calculations
  - float weightDecay - AdamW-style weight decay rate to use
##### Purpose / Functionality:
Creates a new Adaptive Moment Estimation optimizer instance.
<br>
<br>

#### Step - Function
##### Signature:
```
public override void Step(Tensor parameter, int iterations);
```
##### Parameters:
  - [Tensor](#tensors) parameter - parameter tensor to update values of
  - int iterations - number of times the neural network's parameters have been updated - used to correct bias in moment estimates
##### Purpose / Functionality:
Updates the parameter tensor's values based on the current stored gradients using the Adaptive Moment Estimation optimizer function with AdamW-style weight decay applied.

## Cost Functions
Classes for calculating loss values.

##
### Cost - Abstract Class
#### Overview
Base class defining general cost functionality and signatures. Can be inherited from to define custom cost functions.
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Costs;
```
<br>

#### Constructor
##### Signature:
```
public Cost();
```
##### Purpose / Functionality:
Serves as the default constructor for all costs.
<br>
<br>

#### CalculateCost - Function
##### Signature:
```
public abstract Tensor CalculateCost(Tensor predictions, Tensor targets);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network
  - [Tensor](#tensors) targets - intended target outputs
##### Purpose / Functionality:
Abstract function declaration used by all 

## Models

## Layers

## Activation Functions

## Tensors

## Environments

## Buffers / Records

## Save System