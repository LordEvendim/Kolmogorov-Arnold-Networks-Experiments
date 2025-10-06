# Kolmogorov-Arnold Networks

Source: https://github.com/KindXiaoming/pykan
Paper: https://arxiv.org/pdf/2404.19756

"We show that this seemingly simple change makes KANs outperform MLPs in terms of accuracy and interpretability, on small-scale AI + Science task"

## Introduction

The core idea of that network is the instead of fixed nonlinearities (activation functions) and learned weights, KAN models have learnable activation functions on edges. Theses functions are univariative spline functions. Regarding accuracy, smaller KANs can achieve comparable or better accuracy compared to larger MLPs in function fitting tasks.

Where KAN models really shine is interpretability. These models can be visualized in a way that is more approachable for a human.

"...KANs are shown to be useful collaborators helping scientists (re)discover mathematical and physical laws."

### Kolmogorov–Arnold representation theorem (1957)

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

### Interpretability

Interesting property of these models and what eventually makes them interpretable is that models can be represented symbolicly. Instead of a huge file with edge weights we get a much simpler to understand formulas.

However it doesn't come without any caveats. For high-dimensional data - both MLPs and KANs are hard to interprete.

![alt text](assets/GMdWQJ0bIAAhNei.png)
