Layer Types:

## `Affine`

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

It takes the previous layer and the amount of neurons in the layer itself.
It only accepts dense inputs.

***


## `AffineMulti`

`AffineMulti` performs multiple affine transformation between one input and multiple outputs. To be precise, the output is stacked into a single consecutive matrix. Mathematically speaking, this equals:

$$y_i = W_i \cdot x + b_i$$

Visually this can be interpreted as:

<p align="center">
  <img src="https://user-images.githubusercontent.com/34272583/230946096-817fea29-0770-4791-8433-5b1c843b2ae7.svg" alt="MultiAffine" style="display: block; margin: auto; width: 50%;">
</p>






