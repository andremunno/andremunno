# Hi, I'm Andrea

I'm a master's student in Computational Science and Engineering at EPFL. Before that I did my bachelor's in Mathematical Engineering at Politecnico di Milano.

Most of my work is numerical. I solve PDEs with finite elements, write solvers, and spend a fair amount of time figuring out why they don't converge. More recently I've been getting into machine learning, especially where it meets simulation.

What I enjoy most is when the math ends up being used by someone. Right now I'm particularly curious about digital twins in medicine.

## Things I've worked on

**Adaptive proton therapy (IEO, bachelor thesis)**
Together with the proton therapy team at the European Institute of Oncology in Milan, I built a Python pipeline that tracks how a patient's anatomy and dose change during treatment. It registers the daily scans to the planning CT, propagates the contours and computes a few indicators that help clinicians decide whether the plan needs to be adapted. Built on SimpleITK and pydicom.

**Non-Newtonian flows (MOX, Politecnico di Milano)**
Research on finite element methods for p-Stokes problems. I compared Newton and Kačanov iterations and looked at how robust they stay as the fluid goes from shear-thinning to shear-thickening. Written in FEniCS, with PETSc underneath.

**[OpenMP π approximation](https://github.com/andremunno/openmp-pi-approximation)**
A small project I used to learn performance engineering properly. It computes π by numerical integration in C, parallelizes the computation with OpenMP and SIMD, and measures how well it scales. The benchmarks are scripted, so you can rerun them yourself.

**[MateNumerica](https://github.com/andremunno/MateNumerica)**
MATLAB implementations of standard numerical analysis methods, plus small experiments to see how they behave in practice.

## Get in touch

If you're working on something related, I'd be happy to hear about it. You can find me here on GitHub as [@andremunno](https://github.com/andremunno).
