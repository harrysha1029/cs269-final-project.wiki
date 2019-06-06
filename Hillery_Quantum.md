This protocol is for sharing a quantum secret in the form of a qubit. Alice starts with the secret and gives shares to Bob and Charlie. Using Bob's data, Charlie can correct his qubit to match Alice's original qubit and then is in possession of the secret. 

## Background:
We will measure pairs of qubits using the Bell basis, which is defined with the following equations. 

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/Bell_basis.PNG)

## The protocol:
Alice, Bob and Charlie each have access to one of the qubits in the GHZ entangled state. 

**Distribution**:

1. Alice starts off with a secret

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/secret_state.PNG)

and tensors her secret with the GHZ triplet. 

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/tensored_state.PNG)

2. Alice measures her two qubits in the Bell basis and records the measurement. 
3. Alice randomly chooses Bob or Charlie to measure his qubit in the _x_ basis. 

**Reconstruction**: Without loss of generality, we say that Bob is chosen to measure in the _x_ basis. 
1. Alice publishes her Bell state measurement and Bob publishes his measurement. 
2. Charlie performs a correction to his qubit according to the following decomposition, so that his qubit is now the secret key. 

![](https://github.com/harrysha1029/cs269-final-project/blob/master/269q_equations/better_decomp_bell.PNG)

For example, if Alice measures Phi_+ and Bob measures _+x_, then Charlie should apply an X gate to his qubit. Or if Alice measures Psi_+ and Bob measures _-x_, then Charlie applies a Z gate. 

**Notes**:
* It is important that Alice doesn't publish her Bell state measurement until the reconstruction step to prevent cheating by Bob or Charlie. Similarly, the fact that Alice chooses a person to measure in the _x_ basis prevents cheating by the party that did not do the measurement. 
* Before Bob or Charlie's measurement in the _x_ basis, the single party density matrices of Bob and Charlie are both 1/2_I_, so neither gains any information about the secret. In fact, even after Bob's measurement, Charlie's density matrix is still 1/2_I_ so Charlie still knows nothing. 