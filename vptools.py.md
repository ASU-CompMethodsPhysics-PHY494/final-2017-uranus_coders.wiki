vptools.py takes the data from 'integrate_orbits' in main.py and puts it into VPython.

VPython is a Python module that allows one to create 3d models.

The function 'simulate' formats the arrays from 'integrate_orbits' to work in VPython, and then creates the objects in the solar system at their initial positions in a 3d space.  

The 'function' solplot then moves the objects through time by updating the positions at each time step.  Additionally, 'solplot' creates a set of timers for the viewer.