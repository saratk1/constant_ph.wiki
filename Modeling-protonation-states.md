### Boltzmann distribution and free energies

The free energy difference $\Delta G_{A,B}$ between two states $A$ and $B$ of a molecular system is defined by the ratio of the partition functions $\mathcal{Z}$:

$$ \Delta G_{A,B} = -k_{B}*T ln \frac{\mathcal{Z}_B}{\mathcal{Z}_A} $$

The partition function is the normalizing constant of the Boltzmann distribution. The Boltzmann distribution is written as  

$$ \pi(x;\theta) = Z(\theta)^{-1} q(x; \theta)$$

with 

$$q(x, \theta) \propto e^{-u(x; \theta)}$$

as the unnormalized probability density with $x$ denotes all dynamical variables in the system (which may include atomic positions, atomic velocities, and box vectors), and $\theta$ denotes the thermodynamic parameters that define the equilibrium probability density (which may include temperature, potential energy function, pressure, chemical potentials for different components, external fields, and so on).

$u(x)$ is the reduced potential. Its general form allows it to be constructed modularly depending on which thermodynamic parameters are relevant. For our purpose, the thermodynamic properties that we want to change are protonation and the tautomeric state. 

We are interested in properties that depend on equilibrium probability densities of interest, $\pi(x;\theta)$, and the thermodynamic variables are protonation $s_{p}$ and tautomeric state $s_{t}$, pressure, reference free energy $g_{p}$ and $g_{t}$, which we can write as   $\pi(x|s_{p}, s_{t}, g_{t}, pH)$.

### Constant-pH simulations

We can model multiple $pK_a$ dependent sites using the expanded ensemble approach. The expanded ensemble method uses bias potentials $\tilde{f_i}$ to modify each potential energy function (for protonation state $i$) as $\tilde{u_i}(x) = u_i(x) - \tilde{f_i}$ to ensure uniform sampling of all protonation states. 

The value of $\tilde{f_i}$ is determined on-the-fly, and, if each of the $N$ states is visited uniformly, the difference in the bias $\Delta \tilde{f_{j}} - \tilde{f_{i}}$ is equal to the difference in free energy $\Delta f_{ij}$.
The biasing potential for constant-pH simulations is pH dependent and can be written as $f_i(pH) = \ln 10 (n_i * pH - \sum_{j\in P_{0,i}} p K_{a}^{j}$ (see equation 6.31 in ref.2 for details).

Using classical mechanics force field, an additional correction term ($g_i$) corrects for the error in the description of the protonation state change. 

### Questions to consider

1. While a neural network can learn this correction term from specific QM training data, it seems appropriate to train the potential on bulk phase calibration simulations for the correction terms (in line with what we did in the past with tautomer ratios).   
2. Is expanded ensemble (with SAMS) and NCMC the correct approach? Is grand canonical non-equilibrium Monte Carlo better suited?
3. Which neural network has the functional form suitable to model charged systems (and which training set to use)?
4. What is the best way to ensure a net neutral system?

### Infrastructure

I propose to use openMM-torch and 

#### References
1. Zhang, Si, David F. Hahn, Michael R. Shirts, and Vincent A. Voelz. 2021. “Expanded Ensemble Methods Can Be Used to Accurately Predict Protein-Ligand Relative Binding Free Energies.” Journal of Chemical Theory and Computation 17 (10): 6536–47.
2. Rustenburg, Ariën S. 2019. “QUANTIFYING PROTONATION STATE EFFECTS IN PROTEIN-LIGAND INTERACTION”