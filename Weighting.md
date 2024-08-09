Every concept and their ancestors are weighted.
The weights can be given in the `abundances` and `ref_abundances` parameters. 

If no weights are given as input parameter, all input concepts will be weighted by default to `1`.

The weights are cumulative, each weight of a concept is equal to the sum of the weights of its 
uniques initially weighted children.

### Case 1 : Simple case

- **A** has as parents **C** 
- **A** has as input weight *3*
- **B** has as parents **C**
- **B** has as input weight *2*
- Then **C** has as calculated weight *3+2=5*

### Case 2 : Multiple weights

- **A** has as parents **C** 
- **A** has as input weight *3*
- **B** has as parents **C**
- **B** has as input weight *2*
- **C** has as input weight *1*
- Then C has as calculated weight *3+2+1=6*

### Case 3 : Duplicated children

- **A** has as parents **C** 
- **A** has as input weight *3*
- **B** has as parents **C**
- **B** has as input weight *2*
- **A-** has as parents **A**
- **A-** has as parents **C**
- **A-** has as input weight *1*
- Then **A** has as calculated weight *3+1=4*
- Then **C** has as calculated weight *3+2+1=6* (**A-** counted only once)

![image](./Figures/Sunburst_weights.png)