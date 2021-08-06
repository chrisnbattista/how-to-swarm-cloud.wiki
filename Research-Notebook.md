Jul 22, 2021
- Created a new data generation script which creates two-body orbits with much more tractable numerical sizes (G~1)
- Modified learn_v5.py to use the above new data
- Discovered that while it demonstrates position hold behavior on the correct parameter, loss is not zero - investigating
- Corrected errors in code leading to: ~0 loss at correct value, and the algorithm moving towards the correct value of G
- Begin thinking about how to extend the gravity case to two variables, establish and graph convergence
- Convergence demonstrated, established need for two variable problem to test performance of Hamiltonian regularization term
- Building out testing suite to try with normally distributed G guesses and graph convergence
- Testing suite works well but need more compute infrastructure to parallelize many. System seems to learn parameter from +/- 100% value within 20 training sample trajectories. Think that single step may actually be able to substitute for entire trajectory...
- Built visualization for reconstruction error. Need to develop quantification

Jul 29, 2021
- Suspected the asymmetric learning rate was due to a bug in the gradient computation code. Found the bug. Running tests to see if learning is symmetric now.
- Made important switch as advised by Dr. Song. Changed from looping through many trajectories from systems started with different ICs, to chopping up a single trajectory with a single set of ICs into many smaller trajectory segments. Used segments as samples (trying with 100 segments from overall 10,000 timestep trajectory.) Learns unbelievably faster. Purpose of switch was to better fit application (single shot learning).
- Asymmetry problem seems to be fixed.
- Added capability to trace bundle of trajectories. Next step here is to trace them as the system trains.

Aug 6, 2021
- Changed loss functions to 1) be weighted by term and 2) use percentage errors.
- Tried Adam optimizer and found superior performance; coded stopping condition.
- Noted occasional spikes in error.
- Realized that percentage error is affected by case specifics e.g. far from origin. Changing to percentage error in difference from ICs.