# **Hydrogen Quantum Orbital Visualizer**

An advanced C++ and Python-based simulation that visualizes the probability density of an electron in a Hydrogen atom according to the Schrödinger Equation. This project renders the various quantum orbitals (s, p, d, f...) as interactive 3D particle clouds, offering deep insight into the probabilistic nature of quantum mechanics.

---

## **1. Physics Fundamentals**

In quantum mechanics, the electron in a hydrogen atom does not follow a definite path like a planet orbiting a star. Instead, it is described by a **wave function** $\psi$, which tells us the probability of finding the electron at any given point in space.

### **The Schrödinger Equation**
The simulation is based on the stationary Schrödinger equation for a single-electron atom:
$$\hat{H}\psi = E\psi$$
For the Hydrogen atom, the potential $V(r)$ is the Coulomb potential between the nucleus and the electron. Solving this in spherical coordinates $(r, \theta, \phi)$ gives us the wave functions for different energy states, identified by three **Quantum Numbers**:

1.  **Principal Quantum Number ($n$):** Determines the energy level and size of the orbital ($n = 1, 2, 3, \dots$).
2.  **Azimuthal Quantum Number ($l$):** Determines the orbital angular momentum and the shape of the orbital ($0 \leq l < n$).
3.  **Magnetic Quantum Number ($m$):** Determines the orientation of the orbital in space ($-l \leq m \leq l$).

---

## **2. Mathematical Model**

 The full wave function is a product of three independent parts:
$$\psi_{n,l,m}(r, \theta, \phi) = R_{n,l}(r) \Theta_{l,m}(\theta) \Phi_m(\phi)$$
Or more commonly written using **Spherical Harmonics**:
$$\psi_{n,l,m}(r, \theta, \phi) = R_{n,l}(r) Y_l^m(\theta, \phi)$$

### **The Radial Part $R_{n,l}(r)$**
The radial distribution is defined by:
$$R_{n,l}(r) = \sqrt{\left(\frac{2}{na_0}\right)^3 \frac{(n-l-1)!}{2n(n+l)!}} e^{-\rho/2} \rho^l L_{n-l-1}^{2l+1}(\rho)$$
Where:
- $a_0$ is the Bohr radius.
- $\rho = \frac{2r}{na_0}$.
- $L_{n-l-1}^{2l+1}(\rho)$ are the **Associated Laguerre Polynomials**.

### **The Angular Part $Y_l^m(\theta, \phi)$**
The shapes and orientations are given by the Spherical Harmonics:
$$Y_l^m(\theta, \phi) = (-1)^m \sqrt{\frac{(2l+1)}{4\pi} \frac{(l-m)!}{(l+m)!}} P_l^m(\cos \theta) e^{im\phi}$$
Where:
- $P_l^m(\cos \theta)$ are the **Associated Legendre Polynomials**.

### **Probability Density**
The visual representation shows the probability density $P$, which is the square of the magnitude of the wave function:
$$P(r, \theta, \phi) = |\psi_{n,l,m}(r, \theta, \phi)|^2$$
The simulation renders particles at positions sampled from this distribution.

---

## **3. Simulation & Rendering Logic**

### **How it Works**
1.  **Monte Carlo Sampling:** The simulation generates thousands (or millions) of particle coordinates. It uses **Inverse Transform Sampling** (via Cumulative Distribution Functions) for $r$ and $\theta$ to ensure the cloud matches the theoretical probability density.
2.  **Particle Cloud Representation:** Unlike a solid mesh, a particle cloud accurately conveys that the electron is "everywhere at once" until measured. Denser regions of the cloud correspond to higher probabilities.
3.  **Real-time GPU Rendering:** Uses OpenGL to render thousands of spheres. It includes custom shaders to handle lighting and color mapping.

### **Why it looks like it does**
- **Heatmap (Inferno):** The default coloring uses an "Inferno" map (Black $\to$ Purple $\to$ Red $\to$ Orange $\to$ White). Bright white areas indicate where the electron is most likely to be found.
- **Phase Visualization:** In some modes, the color represents the **quantum phase** (the $e^{im\phi}$ part). This shows the "rotation" of the wave function's complex phase, which is responsible for angular momentum.
- **Probability Flow:** For states where $m \neq 0$, the wave function has a complex component that creates a "flow" or current. The simulation can visualize these flow lines, showing how the "probability fluid" circulates the nucleus.

---

## **4. Interactive Controls**

When running the realtime visualizer, use the following keys to interact with the atom:

| Key | Action |
|-----|--------|
| **W / S** | Increase / Decrease Principal Quantum Number (**n**) |
| **E / D** | Increase / Decrease Orbital Quantum Number (**l**) |
| **R / F** | Increase / Decrease Magnetic Quantum Number (**m**) |
| **T / G** | Increase / Decrease Particle Count |
| **Q** | Toggle Quantum Phase Visualization |
| **1** | Toggle Probability Density (Blue-White) |
| **2** | Toggle Angular Momentum (Red-Green) |
| **3** | Toggle Radial Distribution (Red-Green) |
| **4** | Toggle Wave Function Phase (Purple-Blue) |
| **0** | Reset to Default Intensity Visualization |
| **Mouse** | Rotate Camera |
| **Scroll** | Zoom In / Out |

---

## **5. Building the Project**

### **Requirements**
- C++ Compiler (C++17 or newer)
- [CMake](https://cmake.org/)
- [Vcpkg](https://vcpkg.io/)
- OpenGL / GLFW / GLEW / GLM

### **Build Steps**
1. Clones the repository:
   ```bash
   git clone https://github.com/harshilparekh874/atomsim.git
   cd atomsim
   ```
2. Install dependencies:
   ```bash
   vcpkg install
   ```
3. Configure and Build:
   ```bash
   cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=[path_to_vcpkg]/scripts/buildsystems/vcpkg.cmake
   cmake --build build
   ```
4. Run the executable found in the `build/` directory.

### **Debian/Ubuntu Workaround**
If you don't use vcpkg:
```bash
sudo apt update
sudo apt install build-essential cmake libglew-dev libglfw3-dev libglm-dev libgl1-mesa-dev
cmake -B build -S .
cmake --build build
```
