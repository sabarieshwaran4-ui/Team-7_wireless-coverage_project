TEAM - 7 • Applied Engineering Mathematics Assignment
Area-Based Coverage Estimation of Wireless Networks Using Double Integration
Analytical Derivation, 2D Riemann Sum Discretization, and Interactive Web Simulation

Team Members: Nandita K • Ashwin S • Kaviyarasi.S • Preethi S • Sabari P • Thiyash S

Interactive Demonstration: https://bejewelled-brioche-4d52fe.netlify.app/

1. Abstract
Estimating the effective geographic coverage of wireless communication towers is a fundamental problem in network planning and resource optimization. When multiple base stations operate across a bounded region, overlapping signal zones and boundary clipping make simple geometric summation inaccurate. This project models spatial wireless signal propagation over a 100 m × 100 m service region and applies double integration to compute both the total covered area and the mean signal intensity. We validate our numerical 2D midpoint Riemann sum implementation against the exact analytical polar integral (A = πR2) for a single interior tower, and extend the formulation to arbitrary multi-tower layouts using superposition and the inclusion–exclusion principle.

2. Problem Statement & Objectives
Given a rectangular service domain Ω = [0, 100] × [0, 100] m2 containing one or more wireless transmitters located at (xi, yi), the goal is to quantify the portion of Ω receiving a signal intensity S(x, y) greater than or equal to a minimum usable threshold Smin.

Formulate the spatial coverage area and mean signal strength as double integrals over the service region.
Derive an exact closed-form area for a single isotropic tower using polar coordinate transformation.
Implement a 2D midpoint Riemann sum numerical solver to evaluate irregular multi-tower and boundary-clipped configurations.
Analyze numerical convergence and approximation error as the mesh resolution N × N increases.
Provide an interactive, browser-based demonstration tool for real-time visualization and parameter exploration.
3. Mathematical Formulation
3.1 Domain and Coverage Indicator Function
Let Ω = [0, 100] × [0, 100] represent the service area with total area Atotal = 10,000 m2. To classify every point (x, y) ∈ Ω as covered or uncovered, we define the binary indicator function f(x, y):

TEAM - 7 • Area-Based Coverage Estimation Using Double Integration
Page 1 of 3
f(x, y) = 1  if S(x, y) ≥ Smin,   and   f(x, y) = 0  otherwise.
The total covered area Acovered and uncovered dead-zone area Adead are then expressed as:

Acovered = &iint;Ω f(x, y) dA = ∫0100 ∫0100 f(x, y) dx dy
Dead-zone area: Adead = Atotal − Acovered  •  Coverage ratio: η = (Acovered / Atotal) × 100%
3.2 Analytical Verification via Polar Coordinates
For a single isotropic base station strictly inside Ω with effective coverage radius R, transforming from Cartesian to polar coordinates (x = r cos θ, y = r sin θ, dA = r dr dθ) yields the exact closed-form integral:

A = ∫02π ∫0R r dr dθ = ∫02π [ r2 / 2 ]0R dθ = πR2
For the default radius R = 28 m, the exact analytical coverage area is π × 282 ≈ 2,463.01 m2.
3.3 Numerical Discretization (2D Midpoint Riemann Sum)
For multi-tower layouts or regions clipped by the boundaries of Ω, an analytical closed form is generally intractable. We partition [0, 100] × [0, 100] into an N × N uniform grid of sub-rectangles with step size Δx = Δy = 100 / N and cell area ΔA = Δx · Δy. Evaluating at each cell midpoint (xi, yj):

&iint;Ω f(x, y) dA ≈ ∑i=1N ∑j=1N f(xi, yj) Δx Δy
Mean signal intensity: S̄ = (1 / Atotal) &iint;Ω S(x, y) dA
3.4 Multi-Node Superposition & Inclusion–Exclusion
When multiple towers produce overlapping coverage regions C1, C2, …, Ck, summing their individual areas double-counts intersections. Defining the composite field by superposition S(x, y) = maxk Sk(x, y) naturally enforces the inclusion–exclusion principle so overlapping regions are counted strictly once:

A(C1 ∪ C2) = &iint; f1 dA + &iint; f2 dA − &iint; (f1 · f2) dA
TEAM - 7 • Area-Based Coverage Estimation Using Double Integration
Page 2 of 3
4. Team Contribution
Team Member	Primary Responsibility
Nandita K	Problem formulation & domain modeling
Ashwin S	Polar coordinate analytical derivation
Kaviyarasi.S	2D midpoint Riemann sum discretization
Preethi S	Multi-node superposition & inclusion–exclusion analysis
Sabari P	Interactive web simulator design & deployment
Thiyash S	Convergence verification & report documentation
5. Interactive Web Simulator Overview
To demonstrate the mathematical concepts interactively during presentation, the team developed a self-contained web-based simulation tool hosted at the link above. It runs completely in the browser and requires no external libraries or server-side computation. Key capabilities include:

Real-Time Spatial Heatmap: Visualizes signal intensity S(x, y) over the 100 m × 100 m domain using a scientific Viridis colormap with continuous legend scaling.
Interactive Tower Placement: Users can click to deploy new towers, drag existing nodes to observe boundary clipping and overlap effects, or load preset configurations (Single Tower, Dual Overlap, Optimal Grid).
Dynamic Parameter Controls: Sliders adjust grid resolution (N from 10 to 100), effective coverage radius (R), signal decay exponent (α), and coverage threshold (Smin) with instant recalculation of the double integral.
Live Verification & Convergence Table: Benchmarks the numerical Riemann sum against the exact polar value πR2 and displays error reduction across increasing grid resolutions.
6. Conclusion
Double integration provides a rigorous and flexible framework for quantifying wireless network coverage across bounded regions. The analytical polar derivation confirms the correctness of the numerical 2D midpoint Riemann sum, while mesh refinement demonstrates steady error reduction as grid resolution N increases. Together with the interactive simulator, this model offers an intuitive engineering tool for evaluating tower placement, minimizing dead zones, and verifying multi-node overlap effects.

TEAM - 7 • Area-Based Coverage Estimation Using Double Integration
Pa
