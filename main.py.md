main.py defines all of the functions necessary to plot the orbits of the planets through time.

First, the initial positions and velocities of the solar system objects are determined by using 'initial_position' and 'initial_velocity' with parameters.py.  

Next, 'F_gravity' and 'F_planets' determine the gravitational forces that each body experiences at an arbitrary time.

Then, using the Velocity Verlet algorithm, 'integrate_orbits' iterates through the forces on each body at each time step and returns the position and velocity vectors for each body at each time step.  These position and velocity vectors are used for plotting, as well as for a VPython simulation in vptools.py.