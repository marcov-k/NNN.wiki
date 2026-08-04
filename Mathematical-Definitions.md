Definitions of mathematical functions used in Neural Network Notions. Partial derivative notation is used to represent gradient functions unless overly complex.
##

## Element-Wise Tensor Operations
All variables are either values at identical spatial positions in the involved tensors or scalar values applied to all values in tensor arguments.

### Addition
#### Forward Function:
$r = a + b$
#### Gradient Function:
$\frac{\partial r}{\partial a} = 1;&emsp;\frac{\partial r}{\partial b} = 1$

##
### Subtraction
#### Forward Function:
$r = a - b$
#### Gradient Function:
$\frac{\partial r}{\partial a} = 1;&emsp;\frac{\partial r}{\partial b} = -1$

##
### Multiplication
#### Forward Function:
$r=a*b$
#### Gradient Function:
$\frac{\partial r}{\partial a} = b;&emsp;\frac{\partial r}{\partial b} = a$

##
### Division
#### Forward Function:
$r = \frac{a}{b}$
#### Gradient Function:
$\frac{\partial r}{\partial a} = \frac{1}{b};&emsp;\frac{\partial r}{\partial b} = \frac{a}{b ^ 2}$

##
### Exponentiation (Pow)
#### Forward Function:
$r = a ^ {exp}$
#### Gradient Function:
$\frac{\partial r}{\partial a} = exp * a ^ {exp - 1};&emsp;\frac{\partial r}{\partial exp} = a ^ {exp} * \ln(a)$

##
### Natural Exponentiation (Exp)
#### Forward Function:
$r = e ^ t$
#### Gradient Function:
$\frac{\partial r}{\partial t} = e ^ t$

##
### Logarithm
#### Forward Function:
$r = \log_{log\textunderscore base}(arg)$
#### Gradient Function:
$\frac{\partial r}{\partial arg} = \frac{1}{arg * \ln(log\textunderscore base)};&emsp;
\frac{\partial r}{\partial log\textunderscore base} = \frac{\ln(arg)}{log\textunderscore base * \ln^2(log\textunderscore base)}$

##
### Natural Logarithm
#### Forward Function:
$r = \ln(t)$
#### Gradient Function:
$\frac{\partial r}{\partial t} = \frac{1}{t}$

##
## Complex Tensor Operations

##
## Activation Functions

##
## Cost Functions

##
## Optimizer Functions

##
## Miscellaneous Functions