<img src="https://groups.csail.mit.edu/locomotion/drake/logo_w_text.jpg" width="80%"/>
<!---<img src="https://raw.github.com/wiki/RobotLocomotion/drake/images/logo_w_text.jpg" width="80%"/>-->

Drake ("dragon" in Middle English) is a toolbox maintained by the <a href="http://groups.csail.mit.edu/locomotion/">Robot Locomotion Group</a> at the MIT Computer Science and Artificial Intelligence Lab (CSAIL). It is a collection of tools for analyzing the dynamics of our robots and building control systems for them in MATLAB and C++, with a heavy emphasis on optimization-based design/analysis.  

While there are an increasing number of simulation tools available for robotics, most of them function like a black box: commands go in, sensors come out.  Drake aims to simulate even very complex dynamics of robots (e.g. including friction, contact, aerodynamics, ...), but always with an emphasis on exposing the structure in the governing equations (sparsity, analytical gradients, polynomial structure, uncertainty quantification, ...) and making this information available for advanced planning, control, and analysis algorithms.  Drake provides interfaces to high-level languages (MATLAB, Python, ...) to enable rapid-prototyping of new algorithms, and also aims to provide solid open-source implementations for many state-of-the-art algorithms.  Finally, we hope Drake provides many compelling examples that can help people get started and provide much needed benchmarks.   We are excited to accept user contributions to improve the coverage.

Here is a quick summary of capabilities:
- Simulation
  - Rigid-body dynamics including contact/collisions (hybrid+LCP) and kinematic loops
  - Basic aerodynamics/fluid dynamics
  - Sensor models (lidar, depth camera, imu, contact force/torque; cameras coming soon)
  - Hand-derived models for many canonical control dynamical systems
  - Easily add your own models/components
  - Some support for stochastic models
  - For all of the above we aim to expose sparsity and provide analytical gradients / symbolic analysis
  - Primary limitations: code is optimized for analysis / planning / control design (as opposed to speed, generality)
- Analysis
  - Find fixed points / trim conditions
  - Local stability/sensitivity analysis (via linearization / semi-definite programming)
  - Region of attraction analysis using sums-of-squares optimization 
  - Finite-time verification (e.g. forward/backward reachability analysis)
  - Uncertainty quantification (coming soon)
- Planning 
  - Rich/fast inverse kinematics
  - Trajectory optimization (kinematic and dynamic) -- many state-of-the-art algorithms here
  - Basic RRT/RRT* functionality
  - Gait planning for walking robots
  - Grasp optimization for manipulation
  - Feedback motion planning 
  - Huge, rich library of constraints used by all of the above
- Feedback Control Design
  - LQR design for fixed-points / along trajectories  
  - Sums-of-squares-based feedback design
  - Quadratic programming whole-body control for humanoids
  - Value iteration algorithms (for low dimensional systems)
- State Estimation (coming soon)
  - Recursive filter design (Kalman Filters, Luenberger observers)
  - "Smoothing" estimators for nonlinear systems
- System Identification (coming soon)
  - Least-squares "equation error" minimization for rigid body systems (with automatic extraction of identifiable lumped parameters)
  - Nonlinear "simulation error" minimization 
- Many examples / benchmarks / model systems
  - Acrobot, Cart-Pole, Bouncing balls, ...
  - Quadrotors and Fixed-Wing UAVs
  - Walking Robots
  - Manipulation
  - Humanoids (most notably including the bulk of our codebase for Atlas from <a href="http://drc.mit.edu">MIT's Entry in the DARPA Robotics Challenge</a>)
  - Wheeled vehicle models (coming soon)
- Other 
  - Advanced visualization tools, including parts of our user interface from the DARPA Robotics Challenge (with more coming soon)
  - Hardware / network interfaces  

Most of these models/tools are described in <a href="https://people.csail.mit.edu/russt/underactuated/underactuated.html?chapter=drake">the companion textbook from an MIT course/MOOC</a>.  We've also recently started populating the <a href="http://drake002.csail.mit.edu/drake/gallery.html">Drake Gallery</a> (contributions welcome!).

We hope you find this tool useful.   Please engage us <a href="https://github.com/RobotLocomotion/drake/issues">via the issues tool</a> with comments, questions, success stories, and frustrations.  And please contribute your best bug fixes, features, and examples!

<strong>Citing Drake:</strong>

If you would like to cite Drake in your academic publications, we suggest the following BibTeX citation:
```
@misc{drake,
 author = "Russ Tedrake",
 title = "Drake: A planning, control, and analysis toolbox for nonlinear dynamical systems",
 year = 2014,
 url = "http://drake.mit.edu"
}
```

<strong>Next steps:</strong>
<ul>
<li>Visit the [[Installation and QuickStart]]  page to get started.</li>
<li>Visit the <a href="http://underactuated.csail.mit.edu/underactuated.html?chapter=drake">Introduction and Examples</a> user guide.</li>
<li>Visit the [[FAQ]] for answers to common questions.</li>
<li>Visit the [[Documentation]] page for the more complete documentation.</li>
<li>Sign up for our (extremely low traffic) <a href="https://mailman.mit.edu:444/mailman/listinfo/drake-users">users mailing list</a>.</li> 

</ul>
