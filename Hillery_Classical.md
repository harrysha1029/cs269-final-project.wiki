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

## The protocol:
Alice, Bob and Charlie will each have access to one of the qubits in the following initial state:

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/ghz_state.PNG)

**Distribution**:
 
1. Alice randomly chooses the _x_ or _y_ basis to measure in. She measures her qubit and records the state. The eigenvalue associated is now her secret. 
2. Bob randomly chooses the _x_ or _y_ basis. He measures his qubit and records the state.
3. Charlie randomly chooses the _x_ or _y_ basis. He measures his qubit and records the state. 

**Recombination**: 
1. Alice, Bob, and Charlie announce their basis of measurement. If Alice and Bob measured in the same basis and Charlie measured in the _x_ basis, OR if Alice and Bob measured in different basis and Charlie measured in the _y_ basis, then they proceed with the algorithm. Otherwise, they **discard** the triplet. 
2. Using the following table, Bob and Charlie reconstruct what Alice's secret is using their measurement. 

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/lookup_table.PNG)

**Example of step 2**: Say Bob measures _+x_ and Charlie measures _-y_. Looking through the first row of the table, they can determine that Alice measured _+y_. 

**Notes about the protocol**:

This algorithm works because of the decomposition of the initial GHZ state. For example, if we look at when they all measure in the _x_ basis, we have the following decomposition

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/decomp_classical.PNG)

So, the Bob and Charlie's data completely determines what Alice's measurement must have been according to the table. There are similar decomposition for all of the valid basis measurement combinations. Now, if we have a triplet that we would have discarded, we run into issues. For instance, if Alice and Bob both measured in the _x_ basis but Charlie measures in the _y_ basis, we have the following decomposition.

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/decomp_bad_triplet.PNG)

We can see that from any given combination of Bob and Charlie's measurements, all of the measurements of Alice's are equally likely. So, Bob and Charlie have a 50% chance of reconstructing the secret correctly, which is bad. 

**Notes about implementation**:

We use 0 to represent the +1 eigenvalue and 1 to represent the -1 eigenvalue. So, by repeating the protocol many times, we construct bitstring secrets that are shared amongst the parties.  