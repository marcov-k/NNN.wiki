Training your first model and other fundamental systems.
Also refer to the [Installation](https://github.com/marcov-k/NNN/wiki/Installation) and [Compatibility](https://github.com/marcov-k/NNN/wiki/Compatibility) documentation pages.
##

## Saving / Loading a Model
### Specify the directory to save/load models from:
```
using NNNCSharp.Components.Utilities.SaveSystem;

Saver.DirectoryPath = "[your target directory]";
```
&emsp;For Unity projects add the directory to your project's "Assets/StreamingAssets" directory (create StreamingAssets if it does not exist) and specify the path as so:
```
Saver.DirectoryPath = Path.Combine(Application.streamingDataPath, "[path to your directory from StreamingAssets/]");
```
*The framework will automatically create a directory with the given path if none exists.

### Save a model to a file:
```
using NNNCSharp.Components.Models;
using NNNCSharp.Components.Utilities.SaveSystem;

Saver.SaveModel(youModel, "[yourfilename]", "[optional short description]"); // file name without any extension
```

### Load a model from a file:
```
using NNNCSharp.Components.Models;
using NNNCSharp.Components.Utilities.SaveSystem;

Model yourModel = Saver.LoadModel("[yourfilename]"); // file name without any extension
```

## Training a Standard Model
### Special Cases:
- When using Model.Forward() or Model.Predict() with a single input instead of a batch, use Tensor.WrapBatch() on the input first to convert it into a batch of 1 input.
- Whenever creating a new Tensor instance through any constructor, function or operator, ensure the instance is disposed via Tensor.Dispose() once it is no longer being used - otherwise it may become a memory leak.

```
using NNNCSharp.Components.Autodiff;
using NNNCSharp.Components.Buffers;
using NNNCSharp.Components.Costs;
using NNNCSharp.Components.Models;
using NNNCSharp.Componens.Models.Layers;
using NNNCSharp.Components.Optimizers;
using NNNCSharp.Components.Trainers;

Tensor[] trainData; // array containing all of your individual training inputs
Tensor[] trainTargets; // array containing all of your individual training targets

// BatchBuffer will automatically create batch tensors from your trainData and trainTargets arrays
BatchBuffer yourBatchBuffer = new(trainData, trainTargets);

Tensor inputFormat = new(new int[] { 1, [your training data dimensions] }); // specifies input shape the model should expect

// Creates a model with the following architecture:
// Convolutional layer with 8 filters, 5x5 kernels, and the ReLU activation function
// Convolutional layer with 16 filters, 5x5 kernels, the ReLU activation function, and a spatial dropout of 0.1
// Fully connected (Dense) layer with 128 neurons, the ReLU activation function, and a dropout of 0.25
// Fully connected (Dense) layer with 10 (output) neurons, and no (Linear) activation function
Model yourModel = new([
  new Conv(8, new int[] { 5, 5 }, new ReLU()),
  new Conv(16, new int[] { 5, 5 }, new ReLU(), 0.1f),
  new Dense(128, new ReLU(), 0.25f),
  new Dense(10, new Linear())
  ], inputFormat);

Optimizer yourOptimizer = new SGD([desired learning rate]); // stochastic gradient descent optimizer
Cost yourCost = new MSE(); // mean squared error loss

Trainer yourTrainer = new(yourModel, yourOptimizer, yourCost, [maximum gradient norm (for gradient clipping)]);

yourTrainer.Train(yourBatchBuffer, [batch size], [epochs to train for],
  [whether to train on all batches every epoch (true/false)],
  [optional function for testing performance*], [optional learning rate decay rate],
  [optional minimum learning rate fraction], [how many epochs to run between performance tests],
  [how many inputs to test per performance test], [optional file name to save training progress to]);
// *The performance test function must match the declaration 'Func<Model, int, bool>'
// receiving the model to test and the test index as inputs, and returning a boolean
// based on whether the model passed the test or not.

yourModel = yourTrainer.Model; // get the best-performing model from the trainer
```

## Training a DQN Agent
### Special Cases:
- When using Model.Forward() or Model.Predict() with a single input instead of a batch, use Tensor.WrapBatch() on the input first to convert it into a batch of 1 input.
- Whenever creating a new Tensor instance through any constructor, function or operator, ensure the instance is disposed via Tensor.Dispose() once it is no longer being used - otherwise it may become a memory leak.

```
using NNNCSharp.Components.Costs;
using NNNCSharp.Components.DQNEnvironments;
using NNNCSharp.Components.Models;
using NNNCSharp.Components.Models.Layers;
using NNNCSharp.Components.Optimizers;
using NNNCSharp.Components.Trainers;

DQNEnvironment yourEnv; // the DQNEnvironment subclass you want to train in

// Creates a model with the following architecture:
// Convolutional layer with 8 filters, 3x3 kernels, and the ReLU activation function
// Convolutional layer with 16 filters, 3x3 kernels, the ReLU activation function, and a spatial dropout of 0.05
// Fully connected (Dense) layer with 128 neurons, the ReLU activation function, and a dropout of 0.1
// Fully connected (Dense) layer with 64 neurons, the ReLU activation function, and a dropout of 0.1
// Fully connected (Dense) layer 1 (output) neuron per discrete action in your DQNEnvironment, and no (Linear) activation function
Model yourModel = new([
  new Conv(8, new int[] { 3, 3 }, new ReLU()),
  new Conv(16, new int[] { 3, 3 }, new ReLU(), 0.05f),
  new Dense(128, new ReLU(), 0.1f),
  new Dense(64, new ReLU(), 0.1f),
  new Dense(yourEnv.ActionCount, new Linear())
  ], yourEnv.StateFormat);

Optimizer yourOptimizer = new SGD([desired learning rate]); // stochastic gradient descent optimizer
Cost yourCost = new MSE() // mean squared error loss

DQNTrainer yourTrainer = new(yourModel, yourEnv, [initial exploration rate], [exploration rate decay],
  [minimum exploration rate], [how many steps to take between training on a batch], [discount factor],
  yourOptimizer, yourCost, [how many experiences to store for replay], [how many opponent agents to store (for self-play environments)],
  [batch size], [number of episodes between opponent agent copies (for self-play environments)],
  [minimum number of initial episodes against a random opponent (for self-play environments)], [tau factor to use for target model updates],
  [maximum gradient norm (for gradient clipping)], [minimum number of experiences before starting to train (must be >= batch size)]);

yourTrainer.Train([optional ref FIFOBuffer<Episode> buffer for storing past episodes], [episodes to train for],
  [number of episodes between performance tests], [number of episodes run during each performance test],
  [optional file name to save training progress to]);

yourModel = yourTrainer.Agent; // get the best-performing agent from the trainer
```

## Creating a Custom DQN Environment
1. Create a class inheriting from the DQNEnvironment abstract class:
```
using NNNCSharp.Components.DQNEnvironments;

public class MyDQNEnv : DQNEnvironment {}
```
&emsp;For self-play environments also implement the ISelfPlay interface
```
public class MySelfPlayDQNEnv : DQNEnvironment, ISelfPlay {}
```
2. Override the following properties:
```
// The shape of the Tensor the environment provides to agents (first dimension represents batches)
public override Tensor StateFormat => new(new int[] { 1, [your state dimensions] });

// The number of unique actions the agent can take for a given step
public override int ActionCount => [your action count];
```
&emsp;For self-play environments also implement the following properties:
```
// Whether it is currently the agent's turn to play
public bool AgentTurn { get; set; }

// The number of opponent agents available to play against
public int OpponentCount { get; set; }

// The index of the opponent agent being played against during this episode
public int OpponentIndex { get; set; }
```
3. Override the following methods:
```
// Return the normalized form of the environment's current state to give to an agent
public override Tensor GetNormalizedState() {}

// Return the unnormalized form of the environment's current state
public override Tensor GetState() {}

// Reset the environment's state to its initial state and prepares a new episode
public override void Reset() {}

// Return the index of the highest Q-Value corresponding to a valid action in the given state
// (Default to environment's current state if no state is given)
public override int PickAgentAction(Tensor qValues, Tensor? state = null) {}

// Randomly select a valid action given the environment's current state
public override int PickRandomAction() {}

// Return whether the given action is valid in the given state
// (Default to environment's current state if no state is given)
public override bool ValidAction(int action, Tensor? state) {}

// Perform a single step in the environment using the given action
// (The steps parameter can be used terminate an episode after a fixed number of steps)
// Return the following:
//   The reward/penalty accrued by the action
//   The normalized form of the environment's state after the action is taken (identical to GetNormalizedState())
//   Whether the episode has finished
public override (float reward, Tensor nextState, bool done) Step(int action, int steps) {}

// Run the given number of episodes with the given agent
// Return a value representing the agent's average performance across the test episodes
public override float TestTrainingProgress(Model agent, int testEpisodes) {}
```
&emsp;For self-play environments also implement the following methods:
```
// Use the given agent to select an action in the given state
// (Default to environment's current state if no state is given)
public int GetAgentAction(Model agent, Tensor? state = null) {}
```