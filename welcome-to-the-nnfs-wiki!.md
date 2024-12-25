# **Welcome to the nnfs wiki!**

Here is a simple description what everything does in the nnfs:


## 1. activation_layer.py
Here is a simple description of the activation layer
## 2. activation.py
Here is the activation function, first we have tanh and tanh_prime which is not as widely used but  a more accurate function and in my network it did work out better than the relu and relu_prime function, wich I implemented in the programm but is not used, to use the relu functions just replace in mnist_nn_fc.py in the net.add(ActivationLayer()) the tanh and tanh_prime into relu.
There is also the possibility to use the sigmoid function, but i never tested this.
here is a link i found which describes the differences between them: https://www.aitude.com/comparison-of-sigmoid-tanh-and-relu-activation-functions/
## 3. baselayerclass.py
Here is a simple description of the baselayerclass
## 4. fully_connected_layer.py
Here is a simple description of the fully_connected_layer.py
## 5. loss.py
Here is a simple description on how the loss works in my network
## 6. mnist_nn_fc.py
Here is a simple description of where all comes together in my network
## 7. network.py
Here the is the network construction kit to build the network in mnist_fc.py
