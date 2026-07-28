Complete C# API documentation - only shows publicly exposed classes, functions, and properties.<br>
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

#### Step - Abstract Function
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

#### Step - Overridden Function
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

#### Step - Overridden Function
##### Signature:
```
public override void Step(Tensor parameter, int iterations);
```
##### Parameters:
  - [Tensor](#tensors) parameter - parameter tensor to update values of
  - int iterations - number of times the neural network's parameters have been updated - used to correct bias in moment estimates
##### Purpose / Functionality:
Updates the parameter tensor's values based on the current stored gradients using the Adaptive Moment Estimation optimizer function with AdamW-style weight decay applied.

##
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

#### CalculateCost - Abstract Function
##### Signature:
```
public abstract Tensor CalculateCost(Tensor predictions, Tensor targets);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
##### Returns:
[Tensor](#tensors) containing a single value representing the average loss of all predictions in the batch.
##### Purpose / Functionality:
Abstract function declaration used by all cost calculation functions. __Expects both predictions and targets to have a leading batch dimension.__
<br>
<br>

#### CalculatePerSampleCost - Abstract Function
##### Signature:
```
public abstract Tensor CalculatePerSampleCost(Tensor predictions, Tensor targets);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
##### Returns:
[Tensor](#tensors) containing the individual loss values for each prediction in the batch.
##### Purpose / Functionality:
Abstract function declaration used by all cost calculation functions. __Expects both predictions and targets to have a leading batch dimension.__
<br>
<br>

#### CalculateCostWithPriority - Virtual Function
##### Signature:
```
public virtual CostResult CalculateCostWithPriority(Tensor predictions, Tensor targets, double[]? weights = null);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
  - doublep[]? weights - Prioritized Experience Replay (PER) sampling weights for each experience in the batch
##### Returns:
[CostResult](#costresult---record) instance containing the per-prediction losses tensor and corresponding Prioritized Experience Replay (PER) sampling priorities.
##### Purpose / Functionality:
Calculates the per-prediction losses of the given experience batch, scales each loss by the corresponding Prioritized Experience Replay (PER) sampling weight (if weights are passed), and computes the corresponding PER sampling priorities of each experience. __Expects both predictions and targets to have a leading batch dimension.__ Used for DQN training.

##
### CostResult - Record
#### Overview
Stores the per-prediction losses and corresponding Prioritized Experience Replay (PER) sampling priorities computed by a [Cost](#costs) instance.
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Costs;
```
<br>

#### Properties
  - public [Tensor](#tensors) Losses { get; init; } - per-prediction losses tensor
  - public double[] Priorities { get; init; } - corresponding per-experience Prioritized Experience Replay (PER) sampling priorities
<br>

#### Constructor
##### Signature:
```
public CostResult(Tensor Losses, double[] Priorities);
```
##### Parameters:
  - [Tensor](#tensors) Losses - per-prediction losses tensor to store
  - double[] Priorities - corresponding per-experience Prioritized Experience Replay (PER) sampling priorities to store
##### Purpose / Functionality:
Creates a new CostResult record instance storing the given losses and Prioritized Experience Replay (PER) sampling priorities.

##
### MSE - Class
#### Overview
Mean Squared Error cost. Inherits from [Cost](#cost---abstract-class).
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
public MSE();
```
##### Purpose / Functionality:
Creates a new Mean Squared Error cost instance.
<br>
<br>

#### CalculateCost - Overridden Function
##### Signature:
```
public override Tensor CalculateCost(Tensor predictions, Tensor targets);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
##### Returns:
[Tensor](#tensors) containing a single value representing the average loss of all predictions in the batch.
##### Purpose / Functionality:
Calculates the average loss of all predictions in a batch using the Mean Squared Error cost function. __Expects both predictions and targets to have a leading batch dimension.__
<br>
<br>

#### CalculatePerSampleCost - Overridden Function
##### Signature:
```
public override Tensor CalculatePerSampleCost(Tensor predictions, Tensor targets);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
##### Returns:
[Tensor](#tensors) containing the individual loss values for each prediction in the batch.
##### Purpose / Functionality:
Calculates the loss of each prediction in a batch using the Mean Squared Error cost function. __Expects both predictions and targets to have a leading batch dimension.__
<br>
<br>

#### CalculateCostWithPriority - Inherited Virtual Function
##### Signature:
```
public virtual CostResult CalculateCostWithPriority(Tensor predictions, Tensor targets, double[]? weights = null);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
  - doublep[]? weights - Prioritized Experience Replay (PER) sampling weights for each experience in the batch
##### Returns:
[CostResult](#costresult---record) instance containing the per-prediction losses tensor and corresponding Prioritized Experience Replay (PER) sampling priorities.
##### Purpose / Functionality:
Calculates the per-prediction losses of the given experience batch using the Mean Squared Error cost function, scales each loss by the corresponding Prioritized Experience Replay (PER) sampling weight (if weights are passed), and computes the corresponding PER sampling priorities of each experience. __Expects both predictions and targets to have a leading batch dimension.__ Used for DQN training.

##
### Huber - Class
#### Overview
Pseudo-Huber cost. Inherits from [Cost](#cost---abstract-class).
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
public Huber(float delta = 1.0f);
```
##### Parameters:
  - float delta - delta value at which to transition from Mean Squared Error to Mean Absolute Error
##### Purpose / Functionality:
Creates a new pseudo-Huber cost instance.
<br>
<br>

#### CalculateCost - Overridden Function
##### Signature:
```
public override Tensor CalculateCost(Tensor predictions, Tensor targets);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
##### Returns:
[Tensor](#tensors) containing a single value representing the average loss of all predictions in the batch.
##### Purpose / Functionality:
Calculates the average loss of all predictions in a batch using the pseudo-Huber cost function. __Expects both predictions and targets to have a leading batch dimension.__
<br>
<br>

#### CalculatePerSampleCost - Overridden Function
##### Signature:
```
public override Tensor CalculatePerSampleCost(Tensor predictions, Tensor targets);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
##### Returns:
[Tensor](#tensors) containing the individual loss values for each prediction in the batch.
##### Purpose / Functionality:
Calculates the loss of each prediction in a batch using the pseudo-Huber cost function. __Expects both predictions and targets to have a leading batch dimension.__
<br>
<br>

#### CalculateCostWithPriority - Inherited Virtual Function
##### Signature:
```
public virtual CostResult CalculateCostWithPriority(Tensor predictions, Tensor targets, double[]? weights = null);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
  - doublep[]? weights - Prioritized Experience Replay (PER) sampling weights for each experience in the batch
##### Returns:
[CostResult](#costresult---record) instance containing the per-prediction losses tensor and corresponding Prioritized Experience Replay (PER) sampling priorities.
##### Purpose / Functionality:
Calculates the per-prediction losses of the given experience batch using the pseudo-Huber cost function, scales each loss by the corresponding Prioritized Experience Replay (PER) sampling weight (if weights are passed), and computes the corresponding PER sampling priorities of each experience. __Expects both predictions and targets to have a leading batch dimension.__ Used for DQN training.

##
### SoftmaxCrossEntropy - Class
#### Overview
Softmax Cross-Entropy cost. Inherits from [Cost](#cost---abstract-class).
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
public SoftmaxCrossEntropy();
```
##### Purpose / Functionality:
Creates a Softmax Cross-Entropy cost instance.
<br>
<br>

#### CalculateCost - Overridden Function
##### Signature:
```
public override Tensor CalculateCost(Tensor predictions, Tensor targets);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
##### Returns:
[Tensor](#tensors) containing a single value representing the average loss of all predictions in the batch.
##### Purpose / Functionality:
Calculates the average loss of all predictions in a batch using the Softmax Cross-Entropy cost function. __Expects both predictions and targets to have a leading batch dimension.__
<br>
<br>

#### CalculatePerSampleCost - Overridden Function
##### Signature:
```
public override Tensor CalculatePerSampleCost(Tensor predictions, Tensor targets);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
##### Returns:
[Tensor](#tensors) containing the individual loss values for each prediction in the batch.
##### Purpose / Functionality:
Calculates the loss of each prediction in a batch using the Softmax Cross-Entropy cost function. __Expects both predictions and targets to have a leading batch dimension.__
<br>
<br>

#### CalculateCostWithPriority - Inherited Virtual Function
##### Signature:
```
public virtual CostResult CalculateCostWithPriority(Tensor predictions, Tensor targets, double[]? weights = null);
```
##### Parameters:
  - [Tensor](#tensors) predictions - predictions generated by the neural network for an input batch
  - [Tensor](#tensors) targets - target outputs corresponding to the input batch
  - doublep[]? weights - Prioritized Experience Replay (PER) sampling weights for each experience in the batch
##### Returns:
[CostResult](#costresult---record) instance containing the per-prediction losses tensor and corresponding Prioritized Experience Replay (PER) sampling priorities.
##### Purpose / Functionality:
Calculates the per-prediction losses of the given experience batch using the Softmax Cross-Entropy cost function, scales each loss by the corresponding Prioritized Experience Replay (PER) sampling weight (if weights are passed), and computes the corresponding PER sampling priorities of each experience. __Expects both predictions and targets to have a leading batch dimension.__ Used for DQN training.

##
## Models
Neural Network container classes.

##
### Model - Class
#### Overview
Represents a complete neural network comprised of a sequence of layers. Implements IDisposable.
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Models;
```
<br>

#### Properties
  - public [Layer](#layers)[] Layers { get; private set; } - sequence of layers used by the neural network
  - public List<[Tensor](#tensors)> Parameters { get; } - list of all parameter tensors across all of the neural network's layers
  - public int ParameterCount { get; } - number of parameter tensors across all of the neural network's layers

#### Constructor - Full Initialization
##### Signature:
```
public Model(Layer[] layers, Tensor inputFormat);
```
##### Parameters:
  - [Layer](#layers)[] layers - sequence of layers the neural network will contain
  - [Tensor](#tensors) inputFormat - general format of the input the neural network will receive - should have the dimensions [batch, input dimensions] where the batch dimension can simply equal 1
##### Purpose / Functionality:
Creates a new sequential Model instance with the given sequence of layers and initializes all of its layers to receive the given input format. __Used to initialize a completely new neural network.__
<br>
<br>

#### Constructor - No Initialization
##### Signature:
```
public Model(Layer[] layers);
```
##### Parameters:
  - [Layer](#layers)[] layers - sequence of layers the neural network will contain
##### Purpose / Functionality:
Creates a new sequential Model instance with the given sequence of layers. Does not initialize its layers. __Used to initialize a new neural network containing layers with already-initialized / trained parameters.__
<br>
<br>

#### Predict - Function
##### Signature:
```
public Tensor Predict(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input for the neural network to process - must match the input format dimensions provided during Model initialization - requires a batch dimension of 1 if processing a single input (consider using [Tensor.WrapBatch()](#wrapbatch---function))
##### Returns:
[Tensor](#tensors) containing the outputs predicted by the model for the given input.
##### Purpose / Functionality:
Gets the neural network's predictions for a given input. __Does not construct an Autograd graph for the forward pass.__ More performance and memory efficient for getting predictions when not training.
<br>
<br>

#### Forward - Function
##### Signature:
```
public Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input for the neural network to process - must match the input format dimensions provided during Model initialization - requires a batch dimension of 1 if processing a single input (consider using [Tensor.WrapBatch()](#wrapbatch---function))
##### Returns:
[Tensor](#tensors) containing the outputs predicted by the model for the given input.
##### Purpose / Functionality:
Gets the neural network's predictions for a given input. __Constructs a complete Autograd graph for the forward pass.__ Allows for gradients to be subsequently calculated during training.
<br>
<br>

#### Dispose - Function
##### Signature:
```
public void Dispose();
```
##### Purpose / Functionality:
Frees all memory used by the neural network, its layers, and their parameter tensors, effectively deleting the instance. __Should be used whenever a Model instance is no longer being used, such as when creating a copy and discarding the original. Failure to use may lead to memory leaks.__
<br>
<br>

#### Copy - Function
##### Signature:
```
public Model Copy();
```
##### Returns:
Deep-copy of the neural network containing identical parameters.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) Model instance with identical parameters to an existing instance. __Recommended to be used in conjunction with Dispose().__
<br>
<br>

#### GetParameters - Function
##### Signature:
```
public IEnumerable<Tensor> GetParameters();
```
##### Returns:
IEnumerable instance containing all of the neural network's parameter tensors.
##### Purpose / Functionality:
Can be used to iterate through all of the parameter tensors of a neural network directly. Functionally equivalent to the Parameters property.
<br>
<br>

#### GetTotalParameterSize - Function
##### Signature:
```
public ulong GetTotalParameterSize();
```
##### Returns:
Unsigned 64-bit integer representing the total number of individual values across all of the neural network's parameter tensors.
##### Purpose / Functionality:
Can be used to determine the overall size of a model. Primarily used to provide additional data in .nnn files.

##
## Layers

## Activation Functions

## Tensors

## Environments

## Buffers / Records

## Save System