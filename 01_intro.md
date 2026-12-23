---
title: Introduction
numbering:
  enumerator: 1.%s
site:
  outline_maxdepth: 2
---

Electron microscopy has become, and will likely continue to become, increasingly important for advancements across a wide range of scientific and engineering disciplines. As many high tech industries continue to size down their components in pursuit for more performance, efficiency, and functionality, the need for increasingly precise imaging and characterization techniques grows accordingly. At these progressively small length scales, conventional optical microscopes face fundamental limitations due to the wavelength of visible light, which restricts their achievable spatial resolution.

Electron microscopy offers an alternative by utilizing electron beams with significantly shorter effective wavelengths, enabling imaging at much higher spatial resolutions. Consequently, industries involved in semiconductor manufacturing, advanced materials, nanotechnology, and microelectronics are increasingly relying on electron microscopy for the inspection, analysis, and characterization of their products and materials.

The design, development, and control of electron microscopes require an in-depth understanding of electron optics and the underlying physical principles. Historically, the design process relied heavily on experimental prototyping, supported by analytical theories developed by researchers such as Scherzer, Schiske, Glaser, Rose, and others [@Scherzer1936; @Schiske1953; @Glaser1941; @Rose1990].

With the gradual advancement of computational capabilities surrounding the 1970s and 1980s, new approaches to the design and optimization of electron optical systems became possible. Numerical methods enabled the simulation of electron trajectories and the prediction of optical aberrations, reducing the reliance on expensive experimental validation. The subsequent development of specialized simulation software, such as General Particle Tracer (GPT) and Electron Optics Design (EOD), further advanced these capabilities. These tools enabled engineers to numerically model, evaluate, and optimize electron optical systems before physical implementation, significantly improving the efficiency and precision of the electron microscope design process [@vanderGeer2001GPT; @EODdevelop2007].

The introduction of modern automatic differentiation frameworks, such as PyTorch, has opened up new possibilities for numerical modeling and optimization. First released in 2016, [PyTorch](https://pytorch.org) introduced a flexible computational framework based on dynamic computational graphs, allowing derivatives to be calculated automatically through complex and large mathematical operation structures [@Paszke2019]. Since many numerical optimization algorithms rely on gradient information to iteratively improve a system's performance, the integration of automatic differentiation into scientific simulation software offers significant opportunities for more advanced and accessible optimization methods.

EM Ray Tracer aims to contribute to the field of electron microscopy simulation and design by combining electron-optical ray tracing and aberration analysis with the automatic differentiation capabilities of PyTorch. By making the simulated electron-optical system differentiable, the software seeks to facilitate the application of gradient-based optimization techniques to electron-optical design. This provides a foundation for exploring more systematic approaches to optimizing electron trajectories, minimizing optical aberrations, and improving the performance of electron-optical systems.
