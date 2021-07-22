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