# Kolmogorov-Arnold Networks

Source: https://github.com/KindXiaoming/pykan
Paper: https://arxiv.org/pdf/2404.19756

"We show that this seemingly simple change makes KANs outperform MLPs in terms of accuracy and interpretability, on small-scale AI + Science task"

## Introduction

The core idea of that network is the instead of fixed nonlinearities (activation functions) and learned weights, KAN models have learnable activation functions on edges. Theses functions are univariative spline functions. Regarding accuracy, smaller KANs can achieve comparable or better accuracy compared to larger MLPs in function fitting tasks.

Where KAN models really shine is interpretability. These models can be visualized in a way that is more approachable for a human.

"...KANs are shown to be useful collaborators helping scientists (re)discover mathematical and physical laws."

## Kolmogorov–Arnold representation theorem (1957)

Published by Andrey Kolmogorov and Vladimir Arnold. In very simplified terms we can take any continuous multivariate function f(x1,...,xn) and this funciton can be written using only addition and continuous functions of one variable. Written formally the formula looks like this:
![alt text](assets/image-1.png)

Let's look at the example:

![alt text](assets/image.png)

![alt text](assets/image-2.png)

![alt text](assets/image-3.png)

![alt text](assets/image-4.png)

![alt text](assets/image-5.png)

As author of the text pointed out this representation corresponds to the 2 layer network with learnable activation functions.

\*
`MLPs` - universal approximation theorem `KART` - Kolmogorov-Arnold representation theorem

As authors stated the Kolmogorov-Arnold representation theorem gives KANs the mathematically grounded proofs for faster scaling laws than MLPs. This was also proved empirically in the paper.

## Architecture

In a KAN, the edges are the primary location of non-linear processing. Each edge does not hold a simple scalar weight; instead, it contains a learnable, one-dimensional activation function, parameterized as a B-spline. This means every connection in the network learns its own unique, flexible non-linear transformation.

The nodes, in contrast, have a much simpler role. They act as simple summation points, merely adding up the signals they receive from the incoming edges. This design is directly inspired by the Kolmogorov-Arnold Representation Theorem, which posits that any complex multivariate function can be decomposed using only univariate functions and addition.

Visually, a KAN is structured in layers just like an MLP, allowing for the creation of deep, hierarchical models. However, the computation is fundamentally different: instead of applying a fixed activation function to a weighted sum at each neuron, a KAN applies learnable activation functions along its connections, which are then aggregated by a simple sum at the neuron. This architectural choice is the primary reason for both its potential accuracy gains and its enhanced interpretability.

Below we can see vizualization of the KAN network:

![alt text](assets/image-6.png)

While the core idea of learnable splines on edges is simple, making them optimize well from a random starting point can be challenging. A raw spline might struggle to learn even a simple linear function at the beginning of training. To solve this, KANs employ a powerful technique inspired by Residual Networks (ResNets).

Each activation function ϕ(x) is not just a single spline, but a sum of two components: a fixed base function b(x) and a learnable spline function.

The formula for each activation on an edge is:
![alt text](assets/image-7.png)

Let's break this down:

### b(x): The Base Function
This is a fixed, well-behaved function that provides a strong, stable "backbone" for the activation. In most cases, the authors choose a high-performing, non-linear function:
![alt text](assets/image-8.png)

By including SiLU as a default component, the network starts with a function that is already known to be effective, giving it a significant head start.

### spline(x): The Spline Function

This is the flexible, learnable part we've been discussing. It is parameterized as a linear combination of B-spline basis functions:
![alt text](assets/image-9.png)


Its job is not to learn the entire function from scratch, but rather to learn the "residual" or "correction" needed to improve upon the base SiLU function. This makes the learning task much easier and more stable.

### w_b and w_s:
These are learnable scalar weights that control the balance between the base function and the spline correction. This allows the network to dynamically decide how much of the simple "highway" and how much of the complex "correction" it needs for a particular connection.


### Smart Initialization

To ensure a stable start to training, KANs use a clever initialization strategy that makes the network behave very similarly to a classic MLP at the beginning:

- Base Part Initialization (w_b): The weight w_b is initialized according to Xavier/Glorot initialization, the same standard used to initialize linear layers in MLPs. This ensures that from the very beginning, the base part behaves like a well-initialized layer in a traditional network.

- Spline Part Initialization (w_s and spline(x)): The weight w_s is set to 1, but the spline coefficients c_i are initialized as very small numbers, close to zero. As a result, at the start of training, spline(x) ≈ 0

At the very beginning, the activation function on an edge is approximately ϕ(x) ≈ w_b * b(x). The network thus starts with SiLU activations, and only during training do the splines gradually learn the precise corrections where they are needed.

## Interpretability

Interesting property of these models and what eventually makes them interpretable is that models can be represented symbolicly. Instead of a huge file with edge weights we get a much simpler to understand formulas.

However it doesn't come without any caveats. For high-dimensional data - both MLPs and KANs are hard to interprete.

![alt text](assets/GMdWQJ0bIAAhNei.png)
