# Overview
|      Name     	| Input Type 	| Output Type 	| Input Count 	| Output Count 	|                 Requirements                	|
|:-------------:	|:----------:	|:-----------:	|:-----------:	|:------------:	|:-------------------------------------------:	|
|    **AFFINE**         |         	|       	|       	|       	|                                        	|
|     Affine    	|      D     	|      D      	|      1      	|       1      	|                                             	|
|  AffineMulti  	|      D     	|      D      	|      1      	|       1      	|                                             	|
| AffineBatched 	|      D     	|      D      	|      1      	|       1      	| Input and Output size divisible by #Buckets 	|
|                       |        	|       	|       	|       	|                                        	|
|    **ACTIVATION**     |         	|       	|       	|       	|                                        	|
|      ReLU     	|      D     	|      D      	|      1      	|       1      	|                                             	|
|   LeakyReLU   	|      D     	|      D      	|      1      	|       1      	|                                             	|
|  ClippedReLU  	|      D     	|      D      	|      1      	|       1      	|                                             	|
|    Sigmoid    	|      D     	|      D      	|      1      	|       1      	|                                             	|
|                       |        	|       	|       	|       	|                                        	|
|    **FLOW CONTROL**   |         	|       	|       	|       	|                                        	|
|     Merge     	|      D     	|      D      	|      2      	|       1      	| Must not follow a split layer                	|
|     Split     	|      D     	|      D      	|      1      	|       2      	|                                             	|
|                       |        	|       	|       	|       	|                                        	|
|    **SELECTORS**      |         	|       	|       	|       	|                                        	|
|     Select    	|      D+S     	|      D        |      N+1      |       1      	| All inputs must have the same size            |
|     SelectSingle    	|      D+S     	|      D        |      1+1      |       1      	| input must be divisible by #choices           |
|   Distribute  	|      D+S     	|      D        |      1+1      |       N      	|                                               |
|                       |        	|       	|       	|       	|                                        	|
|    **Input**          |         	|       	|       	|       	|                                        	|
|  SparseInput  	|      -     	|      S      	|      -      	|       1      	|                                             	|
|   DenseInput  	|      -     	|      D      	|      -      	|       1      	|                                             	|


# `Affine`

`Affine` performs an affine transformation between the input and the output. Mathematically speaking, this equals

$$y = W \cdot x + b$$

with $W$ being a matrix, $x$ the input to the layer and $b$ being the bias.


Visually this can be interpreted as:

<p align="center">
  <img src="https://user-images.githubusercontent.com/34272583/230947346-f5fafab0-032e-4d4b-86c3-66378f920af5.svg" alt="Affine" style="display: block; margin: auto; height: 50%;">
</p>

Inside the code, the layer can be used the following:

```c++
DenseInput inp{4};
Affine affine{&inp, 7};
```
 
It takes the previous layer and the amount of neurons in the layer itself. <br>
It only accepts dense inputs. <br>

***


# `AffineMulti`

`AffineMulti` performs multiple affine transformation between one input and multiple outputs. To be precise, the output is stacked into a single consecutive matrix. Mathematically speaking, this equals:

$$y_i = W_i \cdot x + b_i$$

Visually this can be interpreted as:


<p align="center">
  <img src="https://user-images.githubusercontent.com/34272583/230954773-5fb10bb8-7abc-4659-a9ca-46f31612d890.svg" alt="MultiAffine" style="display: block; margin: auto; width: 50%;">
</p>

```c++
DenseInput inp{3};
AffineMulti affine{&inp, 3, 4};
```

The first value is the amount of neurons per bucket. <br>
The second value describes how many buckets shall be used. <br>
It only accepts dense inputs. <br>

***



# `AffineBatched`

`AffineBatched` performs multiple affine transformation between multiple stacked inputs and multiple outputs. To be precise, the output is stacked into a single consecutive matrix. Same applies for the input. Mathematically speaking, this equals:

$$y_i = W_i \cdot x_i + b_i$$

(comperad to `AffineMulti`):

$$y_i = W_i \cdot x + b_i$$

Visually this can be interpreted as:


<p align="center">
  <img src="https://user-images.githubusercontent.com/34272583/230959331-83c6ec0b-432d-4187-b7b5-2cdc22e4ad9c.svg" alt="MultiAffine" style="display: block; margin: auto; width: 50%;">
</p>



```c++
DenseInput inp{3};
AffineBatched affine{&inp, 9, 3};  // as in the example above. 9 total output neurons, 3 batches with therefore 3 neurons each
```

The first value is the total mount of neurons. <br>
The second value describes how many buckets shall be used. <br>
It only accepts dense inputs. <br>

It is required that both, the neurons in the previous layer as well as the total amount of output neurons are both divisible by the amount of buckets.

****

# `Activations`

Activation functions are a layer which perform element-wise operations. No change on the dimension and no restrictions whatsoever.

### `ReLU`
$$f(x) =
\begin{cases}
x \qquad \text{ if } x > 0\\
0 \qquad \text{ else }
\end{cases}
$$

### `ClippedReLU`
with $C$ as a "Ceiling"-Parameter

$$f(x) =
\begin{cases}
0 \qquad \text{ if } x < 0\\
C \qquad \text{ if } x > C \\
x \qquad \text{ else }  \\
\end{cases}
$$
### `LeakyReLU`
$$f(x) =
\begin{cases}
x \qquad \text{ if } x > 0\\
\dfrac{x}{20} \qquad \text{ else }
\end{cases}
$$
### `Sigmoid`
with $k$ as a constant

$$f(x) = \dfrac{1}{1 + e^{-k\cdot x}}$$

*** 

# Merge

Merge is a no-op which takes two inputs and concats them vertically.
They can be different size.

<p align="center">
  <img src="https://user-images.githubusercontent.com/34272583/230962961-7afa8cc3-64e8-4c16-a226-9ae8a57a299b.svg" alt="MultiAffine" style="display: block; margin: auto; width: 50%;">
</p>

```c++
DenseInput i1{4};
DenseInput i2{5};
Merge m{&i1,&i2};  --> output size = 9
```

# Split

Split is a no-op and splits an input at a given index into two smaller heads. The heads can then be used in upcoming layers.

<p align="center">
  <img src="https://user-images.githubusercontent.com/34272583/230963477-4cad30bb-c8f3-4021-a8bc-f9ffee64bfd3.svg" alt="MultiAffine" style="display: block; margin: auto; width: 50%;">
</p>


```c++
DenseInput i1{10};
Merge m{&i1,4}; 

m[0] --> size = 4
m[1] --> size = 6 
```


# `Select`

<p align="center">
  <img src="https://user-images.githubusercontent.com/34272583/230995293-ff4b68f8-0513-41d9-8588-cf1b3e8ce464.svg" alt="MultiAffine" style="display: block; margin: auto; width: 50%;">
</p>

# `SelectSingle`


<p align="center">
  <img src="https://user-images.githubusercontent.com/34272583/230995321-9e8d75a3-e6c0-440e-8c9b-ce56c36532a3.svg" alt="MultiAffine" style="display: block; margin: auto; width: 50%;">
</p>
