This secret sharing scheme [Hillery, Buzek, Berthiaume] was devised to share classical information (a bit string) amongst three parties. It can be also used as a key exchange protocol, where Alice, Bob, and Charlie all have a shared key at the end. 

## Background: 
There will be two relevant basis to measure in for this protocol, which we will call the _x_ and _y_ basis. 

The _x_ basis is defined by the two basis vectors:

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/x_basis.PNG)

Fun facts about the _x_ basis:
* These are the eigenvectors of the Pauli Matrix _X_ labelled with the corresponding eigenvalues
* We measure in the _x_ basis by applying Hadamard matrices _H_ and measuring in the standard basis

The _y_ basis is defined by the two basis vectors:

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/y_basis.PNG)

Fun facts about the _y_ basis:
* These are the eigenvectors of the Pauli Matrix _Y_ labelled with corresponding eigenvalues
* We measure these vectors by applying rotation matrices RX(PI/2) and measuring in the standard basis (although this is shifted from the desired measurement by a phase, it is enough for calculations)