<!DOCTYPE html>
<html>

<body>

<h3><b>Position-Based Dynamics (PBD) for Soft Body Simulation</b></h3>

<p><b>Position-Based Dynamics (PBD)</b> is a simulation method that omits the velocity and force layers of traditional physics in favor of working directly with position constraints. This approach provides a high degree of numerical stability and prevents the "explosions" common in force-based systems, making it the industry standard for real-time applications such as Unity's NVIDIA PhysX and various soft body plugins.</p>

<hr>

<h3><b>1. Technical Implementation Details</b></h3>
<p>The PBD simulation loop differs from traditional Newtonian physics by resolving constraints through an iterative projection process:</p>
<ul>
    <li><b>Prediction Step:</b> For each particle, an initial "candidate" position is calculated using current velocity and external forces (e.g., gravity) via a simple integration step.</li>
    <li><b>Constraint Formulation:</b> Rules are defined as functions <i>C(p1, p2, ... pn) = 0</i>. Common constraints for soft bodies include:
        <ul>
            <li><b>Distance Constraints:</b> Maintain the distance between two particles (simulating a spring/edge).</li>
            <li><b>Volume Constraints:</b> Ensure the total volume of a tetrahedral or closed mesh remains constant during deformation.</li>
            <li><b>Collision Constraints:</b> Prevent particles from penetrating static or dynamic colliders.</li>
        </ul>
    </li>
    <li><b>Iterative Solver (Gauss-Seidel):</b> The system iterates through all constraints multiple times per frame. For each constraint, it calculates the minimal displacement (Δp) required to move the particles back into a valid state that satisfies the constraint equation.</li>
    <li><b>Velocity Update (Second-Order):</b> The final velocity is derived at the end of the step by comparing the original position with the new, corrected position:
        <div class="math-center">$$V_{next} = \frac{P_{corrected} - P_{old}}{\Delta t}$$</div>
    </li>
    <li><b>Damping and Friction:</b> These are typically applied during the position correction phase to simulate energy loss and surface grip.</li>
</ul>

<hr>

<h3><b>2. Advantages and Disadvantages</b></h3>

<table>
    <thead>
        <tr>
            <th>Advantages</th>
            <th>Disadvantages</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><b>Exceptional Stability:</b> Does not suffer from the "stiff spring" instability of force-based systems; it remains stable even with large time steps.</td>
            <td><b>Iteration Dependency:</b> The perceived stiffness of the material is tied to the number of solver iterations; fewer iterations result in "stretchy" behavior.</td>
        </tr>
        <tr>
            <td><b>Robust Collision Handling:</b> Since collisions are treated as hard position constraints, objects rarely clip through one another.</td>
            <td><b>Non-Physical Parameters:</b> It is difficult to map PBD constraints directly to real-world engineering units like Young's Modulus or Pascals.</td>
        </tr>
        <tr>
            <td><b>Versatility:</b> Can easily handle complex constraints like area/volume conservation and cloth self-collision within the same solver.</td>
            <td><b>Computational Cost:</b> Achieving high stiffness requires many iterations, which can increase CPU/GPU load significantly.</td>
        </tr>
    </tbody>
</table>

<hr>

<h3><b>3. Application in Robotics Context</b></h3>
<p>In robotics research and virtual testing, PBD is preferred for:</p>
<ul>
    <li><b>Grasping and Manipulation:</b> Simulating a robot gripper holding a soft object where high-pressure stability is required to prevent the object from glitching through the fingers.</li>
    <li><b>Deformable Object Interaction:</b> Scenarios where the robot must interact with complex shapes like sponges, cushions, or human-like tissue.</li>
    <li><b>Real-Time Control Loops:</b> Providing a stable visual and physical feedback loop for AI training (Reinforcement Learning) where erratic physics behavior could break the training model.</li>
</ul>

<hr>

<h3><b>4. Technical Implementation in Unity</b></h3>
<p>Within the Unity ecosystem, PBD is most effectively implemented using the <b>C# Job System</b> and <b>Burst Compiler</b>. Since the constraint projection for each particle can often be calculated independently or in small batches, this method is highly parallelizable. For "Realistic Enough" simulations, implementing a <b>Volume Constraint</b> using a tetrahedral mesh representation is a common method to achieve realistic 3D squishiness.</p>

</body>
</html>