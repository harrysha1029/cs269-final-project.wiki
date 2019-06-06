This secret sharing protocol [Cleve, Gottesman, Lo] shares quantum information in the form of a qubit with n parties, where any k of the parties can reconstruct the secret. This code has the restraint that n must be less than or equal to k and greater than or equal to 2k-1. We use the case when n=2k-1 because any smaller n can be simulated by ignoring parties. 

## Background:
We work over **F**, a finite field of size q where q is a prime. The Vandermonde matrix for _x1,...,x_d_ is defined to be the d x d matrix

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/vandermonde.PNG)

This matrix often appears with polynomial codes because the following system of equations

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/vandermonde_system.PNG)

can be represented as the following matrix equation.

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/Vandermonde_matrix_eq.PNG)

## Protocol:
For notational saneness, we will omit normalizing constants. 

**Setup**:

Alice has some secret 

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/secret_cleve.PNG)

where the coefficient is zero for all but finitely many _i_. Let us notate the function 

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/function_def.PNG)

She sets up by applying the following superposition of function evaluations for each _i_ in her secret. 

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/poly_gen.PNG)

**Distribution**:

Alice gives access to the _n_th qubit to the _n_th party. 