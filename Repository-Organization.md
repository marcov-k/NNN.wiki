## Repository Organization
Complete organization of the Neural Network Notions repository.
##

### Branch "master"
Primary branch for all Neural Network Notions packages.
##
master - Branch\
├─ .github/workflows/ - GitHub YAML workflows\
│&emsp;└─ release.yml - Workflow for automatically publishing GitHub, .NET, and UPM releases for every new Git tag\
│\
├─ NNN-Solution/ - Complete Neural Network Notions solution\
│&emsp;├─ Models/ Small collection of pretrained models for the default included environments\
│&emsp;│&emsp;├─ 2dmovedemo.nnn - Demonstration model for movement on a 2D grid\
│&emsp;│&emsp;├─ mnistdemo.nnn - Demonstration model for the MNIST dataset\
│&emsp;│&emsp;└─ tictactoedemo.nnn - Demonstration model for playing Tic-Tac-Toe\
│&emsp;│\
│&emsp;├─ NNN/ - C++ native DLL\
│&emsp;│&emsp;├─ Header Files - Filter\
│&emsp;│&emsp;│&emsp;├─ DataContainers.h - POD structs\
│&emsp;│&emsp;│&emsp;├─ MathUtils.h - Vectorization and math utility functions\
│&emsp;│&emsp;│&emsp;├─ Models.h - Model-level functions\
│&emsp;│&emsp;│&emsp;├─ Optimizers.h - Optimizer functions\
│&emsp;│&emsp;│&emsp;├─ Tensor.h - Tensor and autodiff engine functions\
│&emsp;│&emsp;│&emsp;├─ exports.h - Export functions for interop with C#\
│&emsp;│&emsp;│&emsp;├─ framework.h - Standard framework header file\
│&emsp;│&emsp;│&emsp;└─ pch.h - Standard precompiled header file\
│&emsp;│&emsp;│\
│&emsp;│&emsp;├─ Source Files - Filter\
│&emsp;│&emsp;│&emsp;├─ MathUtils.cpp - Vectorization and math utility functions\
│&emsp;│&emsp;│&emsp;├─ Models.cpp - Model-level functions\
│&emsp;│&emsp;│&emsp;├─ Optimizers.cpp - Optimizer functions\
│&emsp;│&emsp;│&emsp;├─ TensorActivations.cpp - Tensor activation functions\
│&emsp;│&emsp;│&emsp;├─ TensorCosts.cpp - Tensor cost functions\
│&emsp;│&emsp;│&emsp;├─ TensorGraph.cpp - Autograd graph functions\
│&emsp;│&emsp;│&emsp;├─ TensorIndexing.cpp - Tensor property and data access\
│&emsp;│&emsp;│&emsp;├─ TensorInitializations.cpp - Tensor constructors and initialization functions\
│&emsp;│&emsp;│&emsp;├─ TensorOperations.cpp - Tensor mathematical operations\
│&emsp;│&emsp;│&emsp;├─ TensorProperties.cpp - Tensor static property initializations\
│&emsp;│&emsp;│&emsp;├─ TensorUtilities.cpp - Tensor utility and miscellaneous functions\
│&emsp;│&emsp;│&emsp;├─ dllmain.cpp - Standard C++ DLL source file\
│&emsp;│&emsp;│&emsp;├─ exports.cpp - Export functions for interop with C#\
│&emsp;│&emsp;│&emsp;└─ pch.cpp - Standard precompiled header source file\
│&emsp;│&emsp;│\
│&emsp;│&emsp;├─ NNN.vcxproj - Standard Microsoft Visual C++ project file\
│&emsp;│&emsp;└─ NNN.vcxproj.filters - Standard Microsoft Visual C++ project filters file\
│&emsp;│\
│&emsp;├─ NNNCSharp/ - C# managed DLL\
│&emsp;│&emsp;├─ Components/ - C# managed DLL components\
│&emsp;│&emsp;│&emsp;├─ Activations/ - Activation function classes\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Activation.cs - Base activation function class\
│&emsp;│&emsp;│&emsp;│&emsp;├─ LeakyReLU.cs - Leaky Rectified Linear Unit activation function\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Linear.cs - Linear activation function\
│&emsp;│&emsp;│&emsp;│&emsp;├─ ReLU.cs - Rectified Linear Unit activation function\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Sigmoid.cs - Sigmoid activation function\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Softmax.cs - Softmax activation function\
│&emsp;│&emsp;│&emsp;│&emsp;└─ Tanh.cs - Hyperbolic tangent activation function\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ Autodiff/ - Automatic differentiation and tensor logic\
│&emsp;│&emsp;│&emsp;│&emsp;└─ Tensor.cs - C# tensor wrapper class\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ Buffers/ - Training and data buffers\
│&emsp;│&emsp;│&emsp;│&emsp;├─ BatchBuffer.cs - Standard supervised training batch buffer\
│&emsp;│&emsp;│&emsp;│&emsp;├─ FIFOBuffer.cs - Standard First-In First-Out buffer\
│&emsp;│&emsp;│&emsp;│&emsp;├─ ReplayBuffer.cs - DQN training replay buffer\
│&emsp;│&emsp;│&emsp;│&emsp;└─ SumTree.cs - Standard sum tree class\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ CompilerAttributes/ - Miscellaneous C# compiler attributes\
│&emsp;│&emsp;│&emsp;│&emsp;└─ CompilerAttributes.cs - Applies any necessary compiler attributes\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ Costs/ - Cost function classes\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Cost.cs - Base cost function class\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Huber.cs - Pseudo-Huber cost function\
│&emsp;│&emsp;│&emsp;│&emsp;├─ MSE.cs - Mean Squared Error cost function\
│&emsp;│&emsp;│&emsp;│&emsp;└─ SoftmaxCrossEntropy.cs - Softmax Cross-Entropy cost function\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ DQNEnvironments/ - DQN training environment classes\
│&emsp;│&emsp;│&emsp;│&emsp;├─ DQNEnvironment.cs - Base DQN environment class\
│&emsp;│&emsp;│&emsp;│&emsp;├─ MovementGrid2D.cs - 2D movement grid DQN environment\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Snake.cs - Snake DQN environment\
│&emsp;│&emsp;│&emsp;│&emsp;└─ TicTacToe.cs - Tic-Tac-Toe DQN environment\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ Episodes/ - Data structures for DQN experience storage\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Episode.cs - Record data structure for a full DQN training episode\
│&emsp;│&emsp;│&emsp;│&emsp;└─ Experience.cs - Record data structure for a single DQN training experience\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ Interop/ - C# interop with native C++ DLL\
│&emsp;│&emsp;│&emsp;│&emsp;├─ NativeMethods.cs - DLL imports for native C++ methods\
│&emsp;│&emsp;│&emsp;│&emsp;└─ TensorSafeHandle.cs - Safe handle for C# tensor wrapper\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ Models/ - Neural network model functionality\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Layers/ - Neural network layer functionality\
│&emsp;│&emsp;│&emsp;│&emsp;│&emsp;├─ Conv.cs - Convolutional layer class\
│&emsp;│&emsp;│&emsp;│&emsp;│&emsp;├─ Dense.cs - Fully connected layer class\
│&emsp;│&emsp;│&emsp;│&emsp;│&emsp;└─ Layer.cs - Base layer class\
│&emsp;│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;│&emsp;└─ Model.cs - Complete neural network container class\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ Optimizers/ - Optimizer classes\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Adam.cs - Adaptive Moment Estimation optimizer class\
│&emsp;│&emsp;│&emsp;│&emsp;├─ Optimizer.cs - Base optimizer class\
│&emsp;│&emsp;│&emsp;│&emsp;└─ SGD.cs - Stochastic Gradient Descent optimizer class\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;├─ Trainers/ - Trainer classes\
│&emsp;│&emsp;│&emsp;│&emsp;├─ DQNTrainer.cs - DQN trainer class\
│&emsp;│&emsp;│&emsp;│&emsp;└─ Trainer.cs - Standard supervised training class\
│&emsp;│&emsp;│&emsp;│\
│&emsp;│&emsp;│&emsp;└─ Utilities/ - Various utility classes\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;├─ DataLoaders/ - Utilities for loading training datasets\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;│&emsp;└─ MNISTLoader.cs - Static loader class for the MNIST dataset\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;│\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;├─ SaveSystem/ - Utilities for saving/loading trained neural networks\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;│&emsp;├─ FileUtils.cs - Static class for reading/writing .nnn files\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;│&emsp;└─ Saver.cs - Static class for saving/loading neural networks\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;│\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;├─ ArrayUtils.cs - Utility functions for handling arrays\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;├─ IDManager.cs - Static class for looking up .nnn file format IDs\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;├─ MathUtils.cs - Various math utility functions\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;├─ NNNLog.cs - Logging output target control\
│&emsp;│&emsp;│&emsp;&ensp;&nbsp;&emsp;└─ UIUtils.cs - Utility functions for handling CLI input/output\
│&emsp;│&emsp;│\
│&emsp;│&emsp;├─ Properties/ - Standard C# project properties\
│&emsp;│&emsp;│&emsp;└─ launchSettings.json - Standard C# project launch settings file\
│&emsp;│&emsp;│\
│&emsp;│&emsp;├─ NNN.props - NuGet package properties file\
│&emsp;│&emsp;├─ NNNCSharp.Core.csproj - Standard C# project file\
│&emsp;│&emsp;└─ NNNCSharp.nuspec - NuGet package XML manifest file\
│&emsp;│\
│&emsp;├─ NNNDemo/ - Program for running Neural Network Notions demonstrations\
│&emsp;│&emsp;├─ Properties/ - Standard C# project properties\
│&emsp;│&emsp;│&emsp;└─ launchSettings.json - Standard C# project launch settings file\
│&emsp;│&emsp;│\
│&emsp;│&emsp;├─ NNNDemo.cs - Neural Network Notions demonstrations program script\
│&emsp;│&emsp;└─ NNNDemo.csproj - Standard C# project file\
│&emsp;│\
│&emsp;├─ NNNExplorer/ - Neural Network Notions file viewer - for viewing .nnn files\
│&emsp;│&emsp;├─ Properties/ - Standard C# project properties\
│&emsp;│&emsp;│&emsp;└─ launchSettings.json - Standard C# project launch settings file\
│&emsp;│&emsp;│\
│&emsp;│&emsp;├─ NNNExplorer.cs - Neural Network Notions file viewer program script\
│&emsp;│&emsp;└─ NNNExplorer.csproj - Standard C# project file\
│&emsp;│\
│&emsp;├─ NNNTester/ - Program for testing changes made to C# and C++ implementations\
│&emsp;│&emsp;├─ Properties/ - Standard C# project properties\
│&emsp;│&emsp;│&emsp;└─ launchSettings.json - Standard C# project launch settings file\
│&emsp;│&emsp;│\
│&emsp;│&emsp;├─ NNNTester.cs - Neural Network Notions tester program script\
│&emsp;│&emsp;└─ NNNTester.csproj - Standard C# project file\
│&emsp;│\
│&emsp;├─ NNNTrainer/ - Program for training models using the Neural Network Notions framework\
│&emsp;│&emsp;├─ Properties/ - Standard C# project properties\
│&emsp;│&emsp;│&emsp;└─ launchSettings.json - Standard C# project launch settings file\
│&emsp;│&emsp;│\
│&emsp;│&emsp;├─ NNNTrainer.cs - Neural Network Notions trainer program script\
│&emsp;│&emsp;└─ NNNTrainer.csproj - Standard C# project file\
│&emsp;│\
│&emsp;├─ TrainingData/ - Small collection of included training datasets\
│&emsp;│&emsp;└─ MNIST/ - MNIST dataset data\
│&emsp;│&emsp;&ensp;&nbsp;&emsp;├─ t10k-images.idx3-ubyte - Testing images file\
│&emsp;│&emsp;&ensp;&nbsp;&emsp;├─ t10k-labels.idx1-ubyte - Testing labels file\
│&emsp;│&emsp;&ensp;&nbsp;&emsp;├─ train-images.idx3-ubyte - Training images file\
│&emsp;│&emsp;&ensp;&nbsp;&emsp;└─ train-labels.idx1-ubyte - Training labels file\
│&emsp;│\
│&emsp;└─ NNN-Solution.sln - Neural Network Notions solution file\
│\
├─ upm - Directory (Unity Package Manager release configuration)\
│\
├─ .gitattributes - Standard Git repository attributes file\
├─ .gitignore - Standard Git repository ignore file\
├─ LICENSE.txt - Neural Network Notions license\
├─ LICENSE.txt.meta - Corresponding Unity .meta file\
├─ README.md - Neural Network Notions readme\
└─ README.md.meta - Corresponding Unity .meta file

### Branch "upm"
Unity Package Manager release branch.
##
upm - Branch\
├─ Runtime - Directory (package runtime data)\
│&emsp;├─ NNN.Runtime.asmdef - Assembly definition file for Unity package\
│&emsp;├─ NNN.Runtime.asmdef.meta - Corresponding Unity .meta file\
│&emsp;├─ NNN.dll - Native C++ DLL\
│&emsp;├─ NNN.dll.meta - Corresponding Unity .meta file\
│&emsp;├─ NNNCSharp.dll - Managed C# DLL\
│&emsp;└─ NNNCSharp.dll.meta - Corresponding Unity .meta file\
│\
├─ LICENSE.txt - Neural Network Notions license\
├─ LICENSE.txt.meta - Corresponding Unity .meta file\
├─ README.md - Neural Network Notions readme\
├─ README.md.meta - Corresponding Unity .meta file\
├─ Runtime.meta - Unity .meta file for the Runtime/ directory\
├─ Package.json - Unity package data\
└─ Package.json.meta - Corresponding Unity .meta file