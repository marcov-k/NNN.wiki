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
<br>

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
Classes representing layers of neurons in a neural network.

##
### Layer - Abstract Class
#### Overview
General class defining neural network layer functionality. Can be inherited from to create custom neuron layers. Implements IDisposable.
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Models.Layers;
```
<br>

#### Properties
  - public [Tensor](#tensors) Biases { get; protected set; } - bias parameter tensor of the layer
  - public [Activation](#activation-functions) Activation { get; protected set; } - activation function used by the layer
  - public [Tensor](#tensors) OutputFormat { get; protected set; } - format of the tensor the layer will output - will have a leading batch dimension of 1
  - public float Dropout { get; protected set; } - parameter dropout rate of the layer
<br>

#### Constructor - Full Initialization
##### Signature:
```
public Layer(Activation activation, float dropout = 0.0f);
```
##### Parameters:
  - [Activation](#activation-functions) activation - activation function to be used by the layer
  - float dropout - parameter dropout rate to be used by the layer
##### Purpose / Functionality:
Serves as the primary constructor to be extended by layer subclasses.
<br>
<br>

#### Constructor - No Initialization
##### Signature:
```
public Layer();
```
##### Purpose / Functionality:
Used when loading layers from .nnn files.
<br>
<br>

#### SetUpLayer - Abstract Function
##### Signature:
```
public abstract void SetUpLayer(Tensor inputFormat);
```
##### Parameters:
  - [Tensor](#tensors) inputFormat - general format of the input the layer will receive - should have the dimensions [batch, input dimensions] where the batch dimension can simply equal 1
##### Purpose / Functionality:
Abstract function for layer subclasses to initialize their parameter tensors to accept the given input format. Must also update the layer's OutputFormat property.
<br>
<br>

#### Forward - Abstract Function
##### Signature:
```
public abstract Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input to be processed by the layer - must match the input format dimensions provided during Model initialization - requires a batch dimension of 1 if processing a single input (consider using [Tensor.WrapBatch()](#wrapbatch---function))
##### Returns:
[Tensor](#tensors) containing the result of passing the input through the layer.
##### Purpose / Functionality:
Abstract function for layer subclasses to process inputs. __Using the Forward and Predict functions of the Model class is recommended over directly calling Forward on layers.__
<br>
<br>

#### Dispose - Virtual Function
##### Signature:
```
public virtual void Dispose();
```
##### Purpose / Functionality:
Frees all memory used by the layer, and its parameter tensors, effectively deleting the instance. __Should be used whenever a Layer instance is no longer being used, such as when creating a copy and discarding the original. Failure to use may lead to memory leaks.__ Extended by layer subclasses to dispose any additional parameter tensors they introduce.

#### Copy - Abstract Function
##### Signature:
```
public abstract Layer Copy();
```
##### Returns:
Deep-copy of the layer containing identical parameters.
##### Purpose / Functionality:
Abstract function for layer subclasses to implement deep-copy functionality. __Recommended to be used in conjunction with Dispose().__
<br>
<br>

#### GetParameters - Abstract Function
##### Signature:
```
public abstract IEnumerable<Tensor> GetParameters();
```
##### Returns:
IEnumerable instance containing all of the layer's parameter tensors.
##### Purpose / Functionality:
Abstract function for layer subclasses to expose their parameter tensors in an iterable format.
<br>
<br>

#### BuildFromData - Function
##### Signature:
```
public void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Loads all of the layer's parameters from the given file stream starting at the stream's current position. Used when loading layers from .nnn files.
<br>
<br>

#### PrintLayer - Function
##### Signature:
```
public string PrintLayer(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Returns:
String containing a human-readable summary of the layer data contained in the file stream starting at the stream's current position.
##### Purpose / Functionality:
Parses the layer data contained in the file stream starting at the stream's current position. Provides a human-readable summary of the data found.

##
### Dense - Class
#### Overview
Represents a fully connected neural network layer. Inherits from [Layer](#layer---abstract-class) and implements IDisposable.
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Models.Layers;
```
<br>

#### Properties
  - public int NeuronCount { get; private set; } - number of neurons contained in the layer
  - public bool Flatten { get; private set; } - whether the layer flattens its input prior to processing
  - public [Tensor](#tensors) Weights { get; private set; } - weights parameter tensor of the layer
  - public [Tensor](#tensors) Biases { get; protected set; } - bias parameter tensor of the layer
  - public [Activation](#activation-functions) Activation { get; protected set; } - activation function used by the layer
  - public [Tensor](#tensors) OutputFormat { get; protected set; } - format of the tensor the layer will output - will have a leading batch dimension of 1
  - public float Dropout { get; protected set; } - parameter dropout rate of the layer
<br>

#### Constructor - Full Initialization
##### Signature:
```
public Dense(int neuronCount, Activation activation, bool flatten = false, float dropout = 0.0f)
    : base(activation, dropout);
```
##### Parameters:
  - int neuronCount - number of neurons the layer will contain
  - [Activation](#activation-functions) activation - activation function to be used by the layer
  - bool flatten - whether the layer will flatten its input prior to processing
  - float dropout - parameter dropout rate to be used by the layer
##### Purpose / Functionality:
Serves as the default constructor for Dense layers. Creates a new Dense layer instance with the given parameters. __Does not automatically initialize parameter tensors.__
<br>
<br>

#### Constructor - Complete Data
##### Signature:
```
public Dense(int neuronCount, Tensor weights, Tensor biases, Activation activation, bool flatten, float dropout)
    : base(activation, dropout);
```
##### Parameters:
  - int neuronCount - number of neurons the layer will contain
  - [Tensor](#tensors) weights - weights parameter tensor to be used by the layer
  - [Tensor](#tensors) biases - bias parameter tensor to be used by the layer
  - [Activation](#activation-functions) activation - activation function to be used by the layer
  - bool flatten - whether the layer will flatten its input prior to processing
  - float dropout - parameter dropout rate to be used by the layer
##### Purpose / Functionality:
Creates a new Dense layer instance with the given complete parameters. __All parameter tensors must be correctly initialized prior to the constructor being used.__ Used to create deep-copies of Dense layers.
<br>
<br>

#### Constructor - No Initialization
##### Signature:
```
public Dense();
```
##### Purpose / Functionality:
Used when loading Dense layers from .nnn files.
<br>
<br>


#### SetUpLayer - Overridden Function
##### Signature:
```
public override void SetUpLayer(Tensor inputFormat);
```
##### Parameters:
  - [Tensor](#tensors) inputFormat - general format of the input the layer will receive - should have the dimensions [batch, input dimensions] where the batch dimension can simply equal 1
##### Purpose / Functionality:
Initializes the layer's parameter tensors based on the given input format. Also initializes the layer's OutputFormat property.
<br>
<br>

#### Forward - Overridden Function
##### Signature:
```
public override Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input to be processed by the layer - must match the input format dimensions provided during Model initialization - requires a batch dimension of 1 if processing a single input (consider using [Tensor.WrapBatch()](#wrapbatch---function))
##### Returns:
[Tensor](#tensors) containing the result of passing the input through the layer.
##### Purpose / Functionality:
Performs a matrix multiplication between the input and the layer's weights parameter tensor, and adds the layer's bias parameter tensor. __Using the Forward and Predict functions of the Model class is recommended over directly calling Forward on layers.__
<br>
<br>

#### Dispose - Overridden Function
##### Signature:
```
public override void Dispose();
```
##### Purpose / Functionality:
Frees all memory used by the layer, and its parameter tensors, effectively deleting the instance. __Should be used whenever a Layer instance is no longer being used, such as when creating a copy and discarding the original. Failure to use may lead to memory leaks.__

#### Copy - Overridden Function
##### Signature:
```
public override Layer Copy();
```
##### Returns:
Deep-copy of the layer containing identical parameters.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) layer instance with identical parameters to an existing instance. __Recommended to be used in conjunction with Dispose().__
<br>
<br>

#### GetParameters - Overridden Function
##### Signature:
```
public override IEnumerable<Tensor> GetParameters();
```
##### Returns:
IEnumerable instance containing all of the layer's parameter tensors.
##### Purpose / Functionality:
Can be used to iterate through all of the parameter tensors of a Dense layer.
<br>
<br>

#### BuildFromData - Function
##### Signature:
```
public void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Loads all of the layer's parameters from the given file stream starting at the stream's current position. Used when loading layers from .nnn files.
<br>
<br>

#### PrintLayer - Function
##### Signature:
```
public string PrintLayer(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Returns:
String containing a human-readable summary of the layer data contained in the file stream starting at the stream's current position.
##### Purpose / Functionality:
Parses the layer data contained in the file stream starting at the stream's current position. Provides a human-readable summary of the data found.

##
### Conv - Class
#### Overview
Represents a convolutional neural network layer. Inherits from [Layer](#layer---abstract-class) and implements IDisposable.
<br>
<br>

#### Properties
  - public int FilterCount { get; private set; } - number of filters in the layer
  - public int[] KernelDims { get; private set; } - dimensions of the layer's kernels
  - public [Tensor](#tensors) Kernels { get; private set; } - kernels parameter tensor of the layer
  - public [Tensor](#tensors) Biases { get; protected set; } - bias parameter tensor of the layer
  - public [Activation](#activation-functions) Activation { get; protected set; } - activation function used by the layer
  - public [Tensor](#tensors) OutputFormat { get; protected set; } - format of the tensor the layer will output - will have a leading batch dimension of 1
  - public float Dropout { get; protected set; } - spatial parameter dropout rate used by the layer
<br>

#### Using Directive
```
using NNNCSharp.Components.Models.Layers;
```
<br>

#### Constructor - Full Initialization
##### Signature:
```
public Conv(int filterCount, int[] kernelDims, Activation activation, float dropout = 0.0f)
    : base(activation, dropout);
```
##### Parameters:
  - int filterCount - number of filters the layer will contain
  - int[] kernelDims - kernel dimensions to be used by the layer
  - [Activation](#activation-functions) activation - activation function to be used by the layer
  - float dropout - spatial parameter dropout rate to be used by the layer
##### Purpose / Functionality:
Serves as the default constructor for Conv layers. Creates a new Conv layer instance with the given parameters. __Does not automatically initialize parameter tensors.__
<br>
<br>

#### Constructor - Complete Data
##### Signature:
```
public Conv(int filterCount, int[] kernelDims, Tensor kernels, Tensor biases, Activation activation, float dropout)
    : base(activation, dropout);
```
##### Parameters:
  - int filterCount - number of filters the layer will contain
  - int[] kernelDims - kernel dimensions to be used by the layer
  - [Tensor](#tensors) kernels - kernels parameter tensor to be used by the layer
  - [Tensor](#biases) biases - bias parameter tensor to be used by the layer
  - [Activation](#activation-functions) activation - activation function to be used by the layer
  - float dropout - spatial parameter dropout rate to be used by the layer
##### Purpose / Functionality:
Creates a new Conv layer instance with the given complete parameters. __All parameter tensors must be correctly initialized prior to the constructor being used.__ Used to create deep-copies of Conv layers.
<br>
<br>

#### Constructor - No Initialization
##### Signature:
```
public Conv();
```
##### Purpose / Functionality:
Used when loading Conv layers from .nnn files.
<br>
<br>

#### SetUpLayer - Overridden Function
##### Signature:
```
public override void SetUpLayer(Tensor inputFormat);
```
##### Parameters:
  - [Tensor](#tensors) inputFormat - general format of the input the layer will receive - should have the dimensions [batch, input dimensions] where the batch dimension can simply equal 1
##### Purpose / Functionality:
Initializes the layer's parameter tensors based on the given input format. Also initializes the layer's OutputFormat property.
<br>
<br>

#### Forward - Overridden Function
##### Signature:
```
public override Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input to be processed by the layer - must match the input format dimensions provided during Model initialization - requires a batch dimension of 1 if processing a single input (consider using [Tensor.WrapBatch()](#wrapbatch---function))
##### Returns:
[Tensor](#tensors) containing the result of passing the input through the layer.
##### Purpose / Functionality:
Performs a convolution between the input and the layer's kernels parameter tensor, and adds the layer's bias parameter tensor. __Using the Forward and Predict functions of the Model class is recommended over directly calling Forward on layers.__
<br>
<br>

#### Dispose - Overridden Function
##### Signature:
```
public override void Dispose();
```
##### Purpose / Functionality:
Frees all memory used by the layer, and its parameter tensors, effectively deleting the instance. __Should be used whenever a Layer instance is no longer being used, such as when creating a copy and discarding the original. Failure to use may lead to memory leaks.__

#### Copy - Overridden Function
##### Signature:
```
public override Layer Copy();
```
##### Returns:
Deep-copy of the layer containing identical parameters.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) layer instance with identical parameters to an existing instance. __Recommended to be used in conjunction with Dispose().__
<br>
<br>

#### GetParameters - Overridden Function
##### Signature:
```
public override IEnumerable<Tensor> GetParameters();
```
##### Returns:
IEnumerable instance containing all of the layer's parameter tensors.
##### Purpose / Functionality:
Can be used to iterate through all of the parameter tensors of a Conv layer.
<br>
<br>

#### BuildFromData - Function
##### Signature:
```
public void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Loads all of the layer's parameters from the given file stream starting at the stream's current position. Used when loading layers from .nnn files.
<br>
<br>

#### PrintLayer - Function
##### Signature:
```
public string PrintLayer(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Returns:
String containing a human-readable summary of the layer data contained in the file stream starting at the stream's current position.
##### Purpose / Functionality:
Parses the layer data contained in the file stream starting at the stream's current position. Provides a human-readable summary of the data found.

##
## Activation Functions
Classes providing neural network activation functions.

##
### Activation - Abstract Class
#### Overview
Base class defining activation function functionality and signatures. Can be inherited from to create custom activation functions.
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Activations;
```
<br>

#### Constructor
##### Signature:
```
public Activation();
```
##### Purpose / Functionality:
Serves as the default constructor for all activation functions.
<br>
<br>

#### Forward - Abstract Function
##### Signature:
```
public abstract Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input tensor to apply activation function to
##### Returns:
[Tensor](#tensors) containing the result of applying the activation function to the input.
##### Purpose / Functionality:
Abstract function for activation subclasses to implement their activation function logic.
<br>
<br>

#### Copy - Abstract Function
##### Signature:
```
public abstract Activation Copy();
```
##### Returns:
Deep-copy of the activation function.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) instance of an activation function with identical parameters.
<br>
<br>

#### BuildFromData - Virtual Function
##### Signature:
```
public virtual void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Loads all of the activation's parameters from the given file stream starting at the stream's current position. Used when loading activations from .nnn files. __Has no effect unless the specific activation function subclass requires parameters to be loaded from the file.__
<br>
<br>

#### PrintActivation - Virtual Function
##### Signature:
```
public virtual string PrintActivation(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Returns:
String containing a human-readable summary of the activation data contained in the file stream starting at the stream's current position.
##### Purpose / Functionality:
Parses the activation data contained in the file stream starting at the stream's current position. Provides a human-readable summary of the data found. __Returns an empty string unless the specific activation function subclass includes parameters.__

##
### Linear - Class
#### Overview
Represents the linear activation function - equivalent to not applying any activation function. Inherits from [Activation](#activation---abstract-class).
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Activations;
```
<br>

#### Constructor
##### Signature:
```
public Linear();
```
##### Purpose / Functionality:
Creates a new Linear activation function instance.
<br>
<br>

#### Forward - Overridden Function
##### Signature:
```
public override Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input tensor to apply the linear activation function to
##### Returns:
[Tensor](#tensors) containing the result of applying the linear activation function to the input.
##### Purpose / Functionality:
Used to apply the linear activation function to an input while retaining autograd graph connections.
<br>
<br>

#### Copy - Overridden Function
##### Signature:
```
public override Activation Copy();
```
##### Returns:
Deep-copy of the Linear activation function instance.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) instance of a Linear activation function.
<br>
<br>

#### BuildFromData - Virtual Function
##### Signature:
```
public virtual void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Has no effect due to the Linear activation function not including parameters.__
<br>
<br>

#### PrintActivation - Virtual Function
##### Signature:
```
public virtual string PrintActivation(FileStream stream);
```
##### Returns:
An empty string due to the Linear activation function not including parameters.
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Returns an empty string due to the Linear activation function not including parameters.__

##
### Sigmoid - Class
#### Overview
Represents the sigmoid activation function. Inherits from [Activation](#activation---abstract-class).
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Activations;
```
<br>

#### Constructor
##### Signature:
```
public Sigmoid();
```
##### Purpose / Functionality:
Creates a new Sigmoid activation function instance.
<br>
<br>

#### Forward - Overridden Function
##### Signature:
```
public override Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input tensor to apply the sigmoid activation function to
##### Returns:
[Tensor](#tensors) containing the result of applying the sigmoid activation function to the input.
##### Purpose / Functionality:
Used to apply the sigmoid activation function to an input.
<br>
<br>

#### Copy - Overridden Function
##### Signature:
```
public override Activation Copy();
```
##### Returns:
Deep-copy of the Sigmoid activation function instance.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) instance of a Sigmoid activation function.
<br>
<br>

#### BuildFromData - Virtual Function
##### Signature:
```
public virtual void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Has no effect due to the Sigmoid activation function not including parameters.__
<br>
<br>

#### PrintActivation - Virtual Function
##### Signature:
```
public virtual string PrintActivation(FileStream stream);
```
##### Returns:
An empty string due to the Sigmoid activation function not including parameters.
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Returns an empty string due to the Sigmoid activation function not including parameters.__

##
### Tanh - Class
#### Overview
Represents the hyperbolic tangent activation function. Inherits from [Activation](#activation---abstract-class).
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Activations;
```
<br>

#### Constructor
##### Signature:
```
public Tanh();
```
##### Purpose / Functionality:
Creates a new Tanh activation function instance.
<br>
<br>

#### Forward - Overridden Function
##### Signature:
```
public override Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input tensor to apply the hyperbolic tangent activation function to
##### Returns:
[Tensor](#tensors) containing the result of applying the hyperbolic tangent activation function to the input.
##### Purpose / Functionality:
Used to apply the hyperbolic tangent activation function to an input.
<br>
<br>

#### Copy - Overridden Function
##### Signature:
```
public override Activation Copy();
```
##### Returns:
Deep-copy of the Tanh activation function instance.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) instance of a Tanh activation function.
<br>
<br>

#### BuildFromData - Virtual Function
##### Signature:
```
public virtual void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Has no effect due to the Tanh activation function not including parameters.__
<br>
<br>

#### PrintActivation - Virtual Function
##### Signature:
```
public virtual string PrintActivation(FileStream stream);
```
##### Returns:
An empty string due to the Tanh activation function not including parameters.
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Returns an empty string due to the Tanh activation function not including parameters.__

##
### ReLU - Class
#### Overview
Represents the Rectified Linear Unit activation function. Inherits from [Activation](#activation---abstract-class).
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Activations;
```
<br>

#### Constructor
##### Signature:
```
public ReLU();
```
##### Purpose / Functionality:
Creates a new ReLU activation function instance.
<br>
<br>

#### Forward - Overridden Function
##### Signature:
```
public override Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input tensor to apply the Rectified Linear Unit activation function to
##### Returns:
[Tensor](#tensors) containing the result of applying the Rectified Linear Unit activation function to the input.
##### Purpose / Functionality:
Used to apply the Rectified Linear Unit activation function to an input.
<br>
<br>

#### Copy - Overridden Function
##### Signature:
```
public override Activation Copy();
```
##### Returns:
Deep-copy of the ReLU activation function instance.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) instance of a ReLU activation function.
<br>
<br>

#### BuildFromData - Virtual Function
##### Signature:
```
public virtual void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Has no effect due to the ReLU activation function not including parameters.__
<br>
<br>

#### PrintActivation - Virtual Function
##### Signature:
```
public virtual string PrintActivation(FileStream stream);
```
##### Returns:
An empty string due to the ReLU activation function not including parameters.
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Returns an empty string due to the ReLU activation function not including parameters.__

##
### LeakyReLU - Class
#### Overview
Represents the Leaky Rectified Linear Unit activation function. Inherits from [Activation](#activation---abstract-class).
<br>
<br>

#### Constructor - Full Initialization
##### Signature:
```
public LeakyReLU(float tau = 0.05f);
```
##### Parameters:
  - float tau - tau (factor) parameter to be used by the Leaky Rectified Linear Unit activation function
##### Purpose / Functionality:
Creates a new LeakyReLU instance with its tau parameter initialized.
<br>
<br>

#### Constructor - No Initialization
##### Signature:
```
public LeakyReLU();
```
##### Purpose / Functionality:
Used when loading LeakyReLU activation functions from .nnn files.
<br>
<br>

#### Forward - Overridden Function
##### Signature:
```
public override Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input tensor to apply the Leaky Rectified Linear Unit activation function to
##### Returns:
[Tensor](#tensors) containing the result of applying the Leaky Rectified Linear Unit activation function to the input.
##### Purpose / Functionality:
Used to apply the Leaky Rectified Linear Unit activation function to an input.
<br>
<br>

#### Copy - Overridden Function
##### Signature:
```
public override Activation Copy();
```
##### Returns:
Deep-copy of the LeakyReLU activation function instance.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) instance of a LeakyReLU activation function.
<br>
<br>

#### BuildFromData - Overridden Function
##### Signature:
```
public override void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Loads all of the activation's parameters from the given file stream starting at the stream's current position. Used when loading activations from .nnn files.
<br>
<br>

#### PrintActivation - Overridden Function
##### Signature:
```
public override string PrintActivation(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Returns:
String containing a human-readable summary of the activation data contained in the file stream starting at the stream's current position.
##### Purpose / Functionality:
Parses the activation data contained in the file stream starting at the stream's current position. Provides a human-readable summary of the data found.

##
### Softmax - Class
#### Overview
Represents the softmax activation function. Inherits from [Activation](#activation---abstract-class).
<br>
<br>

#### Using Directive
```
using NNNCSharp.Components.Activations;
```
<br>

#### Constructor
##### Signature:
```
public Softmax();
```
##### Purpose / Functionality:
Creates a new Softmax activation function instance.
<br>
<br>

#### Forward - Overridden Function
##### Signature:
```
public override Tensor Forward(Tensor input);
```
##### Parameters:
  - [Tensor](#tensors) input - input tensor to apply the softmax activation function to
##### Returns:
[Tensor](#tensors) containing the result of applying the softmax activation function to the input.
##### Purpose / Functionality:
Used to apply the softmax activation function to an input.
<br>
<br>

#### Copy - Overridden Function
##### Signature:
```
public override Activation Copy();
```
##### Returns:
Deep-copy of the Softmax activation function instance.
##### Purpose / Functionality:
Can be used to create a new (deep-copy) instance of a Softmax activation function.
<br>
<br>

#### BuildFromData - Virtual Function
##### Signature:
```
public virtual void BuildFromData(FileStream stream);
```
##### Parameters:
  - FileStream stream - file stream from which to read data
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Has no effect due to the Softmax activation function not including parameters.__
<br>
<br>

#### PrintActivation - Virtual Function
##### Signature:
```
public virtual string PrintActivation(FileStream stream);
```
##### Returns:
An empty string due to the Softmax activation function not including parameters.
##### Purpose / Functionality:
Inherited from parent [Activation](#activation---abstract-class) class. __Returns an empty string due to the Softmax activation function not including parameters.__

##
## Tensors

## Environments

## Buffers / Records

## Save System