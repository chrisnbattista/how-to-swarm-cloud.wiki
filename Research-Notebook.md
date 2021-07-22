Jul 22, 2021
- Created a new data generation script which creates two-body orbits with much more tractable numerical sizes (G~1)
- Modified learn_v5.py to use the above new data
- Discovered that while it demonstrates position hold behavior on the correct parameter, loss is not zero - investigating