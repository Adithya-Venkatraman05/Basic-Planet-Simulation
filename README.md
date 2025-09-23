### Planet Simulation Project

This project is a physics-based simulation of the solar system, created in Python using the **Pygame** library. The primary learning objective was to familiarize myself with the fundamentals of physics models and their simulation in a programming environment.

The simulation accurately models the orbital mechanics of several planets around the Sun using Newton's law of universal gravitation. Each celestial body is treated as a `Planet` object with attributes for its position, mass, velocity, and color.

#### Key Features and Concepts

* **Orbital Mechanics:** The core of the simulation is the `attraction` method, which calculates the gravitational force between two celestial bodies using Newton's law of universal gravitation ($$F = G \frac{m_1 m_2}{r^2}$$). This force is then used to update the velocity and position of each planet over a set time interval (`TIMESTEP`).
* **Scaling:** To visualize the vast distances in space, the code uses a `SCALE` factor to map astronomical units (AU) to pixels on the screen, making the orbits of the planets viewable within the window.
* **Vector Physics:** The simulation handles gravitational forces as vectors, calculating separate forces and velocities for the x and y axes (`force_x`, `force_y`, `x_vel`, `y_vel`). This allows for the realistic depiction of elliptical orbits.
* **Visualization:** Pygame is used to render the planets as circles and to draw their orbital paths as lines, providing a clear visual representation of their movement. The distance to the Sun is also dynamically displayed for each planet.
