<!DOCTYPE html>
<html>

<head>
    <style>
        table { border-collapse: collapse; width: 100%; }
        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
        th { background-color: #f2 f2 f2; }
        .tag { font-size: 0.8em; color: #555; font-style: italic; }
    </style>
</head>

<body>

<h2>Soft Body Simulation Master Guide</h2>
<p>This guide compares 11 different techniques for simulating deformable objects in Unity, ranging from high-fidelity engineering models to hyper-optimized visual approximations.</p>

<h3><b>1. Comparison Matrix: <a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Common-Soft-Body-Simulation-Techniques-in-Unity">Techniques at a Glance</a></b></h3>

<table>
    <thead>
        <tr>
            <th>Technique</th>
            <th>Primary Strength</th>
            <th>Primary Disadvantage</th>
            <th>Ideal Robotics Use Case</th>
            <th>Pick When...</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Finite-Element-Method-(FEM)"><b>FEM</b></a><br><span class="tag">Physical</span></td>
            <td>Highest physical accuracy and stress/strain data.</td>
            <td>Extreme computational load; needs volumetric meshes.</td>
            <td>Surgical simulation; surgical robotics.</td>
            <td>Precision is more important than frame rate.</td>
        </tr>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Position%E2%80%90Based-Dynamics-(PBD)"><b>PBD</b></a><br><span class="tag">Geometric</span></td>
            <td>Exceptional stability; won't "explode".</td>
            <td>Stiffness is iteration-dependent.</td>
            <td>Stable grasping and manipulation.</td>
            <td>You need reliable, non-glitchy interaction.</td>
        </tr>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Mass%E2%80%90Spring-Systems"><b>Mass-Spring</b></a><br><span class="tag">Physics</span></td>
            <td>Computational efficiency; easy to script.</td>
            <td>Numerical instability; lacks volume conservation.</td>
            <td>Tactile sensor skin approximation.</td>
            <td>You need a fast, simple implementation.</td>
        </tr>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Material-Point-Method-(MPM)"><b>MPM</b></a><br><span class="tag">Hybrid</span></td>
            <td>Handles cutting, tearing, and melting seamlessly.</td>
            <td>High memory bandwidth; grid-resolution dependent.</td>
            <td>Simulating cutting biological tissues.</td>
            <td>Objects must break or change topology.</td>
        </tr>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/As%E2%80%90Rigid%E2%80%90As%E2%80%90Possible-(ARAP)-Deformation"><b>ARAP</b></a><br><span class="tag">Optimization</span></td>
            <td>Preserves artistic and visual detail.</td>
            <td>No internal pressure or material properties.</td>
            <td>Visual feedback for manual teleoperation.</td>
            <td>"Realistic enough" visuals are the priority.</td>
        </tr>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Neural---Data%E2%80%90Driven-Simulation"><b>Neural (GNN)</b></a><br><span class="tag">Data-Driven</span></td>
            <td>Learns complex, un-programmable friction.</td>
            <td>"Black box" nature; requires massive datasets.</td>
            <td>Sim-to-real transfer for AI training.</td>
            <td>You have real-world data but no math model.</td>
        </tr>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Reduced-Order-Modeling-(ROM)"><b>ROM</b></a><br><span class="tag">Mathematical</span></td>
            <td>FEM-level accuracy at real-time speeds.</td>
            <td>Cannot handle states outside the training set.</td>
            <td>High-speed robot control loops.</td>
            <td>The deformation range is known and fixed.</td>
        </tr>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Shape-Matching"><b>Shape Matching</b></a><br><span class="tag">Geometric</span></td>
            <td>Unconditional stability; works with point clouds.</td>
            <td>Artificial, rubbery feel; limited accuracy.</td>
            <td>Fast prototyping; visual "squishiness".</td>
            <td>You need a quick setup for point-cloud data.</td>
        </tr>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Skinned-Mesh-Bone-Physics"><b>Bone Physics</b></a><br><span class="tag">Performance</span></td>
            <td>Extreme performance; animation compatible.</td>
            <td>Non-physical; no volume preservation.</td>
            <td>Secondary dynamics like cables and hoses.</td>
            <td>You are targeting VR or Mobile platforms.</td>
        </tr>
        <tr>
            <td><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Unity-Cloth-Component"><b>Unity Cloth</b></a><br><span class="tag">Built-in</span></td>
            <td>Optimized native C++ performance.</td>
            <td>Strictly limited to 2D surfaces (shells).</td>
            <td>Protective coverings; joint sleeves.</td>
            <td>Simulating thin fabrics or protective skins.</td>
        </tr>
    </tbody>
</table>

<hr>

<h3><b>2. Core Implementation Frameworks</b></h3>
<p>In Unity, the above techniques are typically powered by one of these two backend frameworks:</p>
<ul>
    <li><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Compute-Shaders"><b>Compute Shaders (GPU):</b></a> Used for massive scalability, handling hundreds of thousands of particles in parallel. Ideal for <b>PBD</b> or <b>Mass-Spring</b> when high vertex counts are required.</li>
    <li><a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Unity-Job-System-&-Burst-Compiler"><b>Job System & Burst (CPU):</b></a> Core of Unity's DOTS; provides native-speed, multithreaded performance for physics calculations. Ideal for <b>PBD</b> or <b>Bone Physics</b> when CPU tasks like AI and ROS communication are also active.</li>
</ul>

<hr>

<h3><b>3. Selection Logic: When to Pick What?</b></h3>
<ol>
    <li><b>Need Engineering Data?</b> Use <a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Finite-Element-Method-(FEM)"><b>FEM</b></a>. It is the only method that provides rigorous internal stress/strain metrics.</li>
    <li><b>Need Real-Time Interaction?</b> Use <a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Position%E2%80%90Based-Dynamics-(PBD)"><b>PBD</b></a> or <a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Mass%E2%80%90Spring-Systems"><b>Mass-Spring</b></a>. PBD is preferred for stability, while Mass-Spring is simpler for basic setups.</li>
    <li><b>Need to Cut the Object?</b> Use <a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Material-Point-Method-(MPM)"><b>MPM</b></a>. It naturally handles topological changes that break mesh-based systems.</li>
    <li><b>Need High FPS on Mobile/VR?</b> Use <a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Skinned-Mesh-Bone-Physics"><b>Skinned Mesh Bone Physics</b></a>. It bypasses vertex calculations entirely for massive performance gains.</li>
    <li><b>Training an AI Agent?</b> Use <a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Reduced-Order-Modeling-(ROM)"><b>Reduced Order Modeling</b></a> or <a href="https://github.com/asyasusen/Realistic-Enough-Soft-Body-Simulation-in-Virtual-Environments-for-Robotics/wiki/Neural---Data%E2%80%90Driven-Simulation"><b>Neural Simulators</b></a>. These provide the high-speed, low-dimensional states required for efficient reinforcement learning.</li>
</ol>

</body>
</html>