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

## Training a DQN Agent
### Special Cases:
- When using Model.Forward() or Model.Predict() with a single input instead of a batch, use Tensor.WrapBatch() on the input first to convert it into a batch of 1 input.
- Whenever creating a new Tensor instance through any constructor, function or operator, ensure the instance is disposed via Tensor.Dispose() once it is no longer being used - otherwise it may become a memory leak.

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