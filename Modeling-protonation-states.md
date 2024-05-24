### Boltzmann distributionsn and free energies

The free energy difference $\Delta G_{A,B}$ between two states $A$ and $B$ of a molecular system is defined by the ratio of the partition functions $\mathcal{Z}$:

$$ \Delta G_{A,B} = -k_{B}*T ln \frac{\mathcal{Z}_B}{\mathcal{Z}_A} $$

The partition function is the normalizing constant of the Boltzmann distribution, which is defined as 

$$ \mathcal{Z}_i = \int e^{-\beta U_i(x)} dx $$

$\mathcal{Z}$ describes, when not normalized, the weights of a given configuration $i$ of the system

$$ w_i(x) = e^{-\beta U_i(x)} $$

which can be transformed into a probability by dividing by the partition function

$$ \pi_i(x) = \mathcal{Z}_i^{-1} w_i(x) $$

and for any equilibrium average ( $ \< A \> $ ) for state $i$ we can solve the following integral:

$$ \< A \>_i = \int \pi_i(x) A(x) dx $$ 

### Constant-pH simulations

For classical mechanics force fields, a constant $C$ is added to the potential which corrects for the residual between the molecular mechanics potential and the physical process of changing protonation states. It is defined as

$$
C := k_BT  \ln 10 pK_a + \Delta G_{solv}
$$

For constant-pH simulations, we need to add a pH dependency to the potential so that the protonation states are sampled relative to their expected ratios at a given solvent pH. 