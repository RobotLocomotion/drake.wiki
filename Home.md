Visit the [Installation and QuickStart](Installation-and-QuickStart) page to get started. 

Visit the [FAQ](FAQ) for answers to common questions.

<h3>About Drake</h3>

Drake ("dragon" in Middle English) is a toolbox written by the <a href="http://groups.csail.mit.edu/locomotion/">Robot Locomotion Group</a> at the MIT Computer Science and Artificial Intelligence Lab (CSAIL). It is a collection of tools for analyzing the dynamics of our robots and building control systems for them in MATLAB.  It deals with general nonlinear systems (including hybrid systems), but also contains specialized tools for multi-link rigid-body dynamics with contact.   You might want to use Drake in your own research in order to, for example:
<ul>
  <li> Analyze the stability of your systems - e.g., by automatically computing Lyapunov functions for global or regional (region of attraction analysis) using Sums-of-Squares optimization,
  <li> Design nonlinear feedback controllers for complicated (nonlinear, underactued) dynamical systems,
  <li> Perform trajectory and feedback-motion planning for complicated (nonlinear, underactuated) dynamical systems, or
  <li> Compute invariant "funnels" along trajectories (derived from your own motion planning software) for robust motion planning.  
</ul>
Drake also contains supporting methods for visualization, identification, estimation, and even hardware interfaces; making it our complete robotics software package.  It has been used by the Robot Locomotion Group and a handful of collaborators, but now we are attempting to open up the code to the broader community.  

Drake is implemented using a hierarchy of MATLAB classes which are designed to expose and exploit available structure in input-output dynamical systems.  While some algorithms are available for general nonlinear systems, specialized algorithms are available for polynomial dynamical systems, linear dynamical systems, etc.; many of those algorithms operate <em>symbolically</em> on the governing equations.  The toolbox does a lot of work behind the scenes to make sure that, for instance, feedback or cascade combinations of polynomial systems remain polynomial.  The toolbox also provides a parser that reads Universal Robot Description Format (URDF) files which makes it easy to define and start working with rigid-body dynamical systems.  Drake uses the Simulink solvers for simulation of dynamical systems, and connects with a number of external tools (some relevant dependencies are listed below) to facilitate design and analysis.  

We hope you find this tool useful.   Please engage us on the <a href="/forum">forums</a> with comments, questions, success stories, and frustrations.  

<strong>Requirements:</strong>
<ul>
  <li> MATLAB version 7.6 or above 
  <li> Simulink 
  <li> a compiler for MATLAB (e.g., the matlab compiler, gcc, or visual studio)
</ul>

<strong>Dependencies</strong> (required for some algorithms)
<ul>
  <li><a href="http://www.mathworks.com/products/parallel-computing/">MATLAB Parallel Computing Toolbox</a></li>
  <li> <a href="http://sedumi.ie.lehigh.edu/">SeDuMi</a> - a freely available optimization toolbox for semidefinite programming
  <li> <a href="http://www.sbsi-sol-optimize.com/asp/sol_product_snopt.htm">SNOPT</a> - a commercial solver for large-scale sparse nonlinear optimization problems.  Note: a free student version <a href="http://cam.ucsd.edu/~peg/Software.html">available</a>, but it has a limit on problem size.
  <li> <a href="https://code.google.com/p/lcm/">LCM</a> - a freely available lightweight communications and marshaling toolbox for interprocess communication
</ul>
