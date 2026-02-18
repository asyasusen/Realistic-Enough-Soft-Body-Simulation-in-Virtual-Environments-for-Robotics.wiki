<!DOCTYPE html>
<html>
<body>

<p><b>Skinned Mesh Bone Physics</b> is a high-performance approximation of soft body deformation that leverages the standard skeletal animation pipeline. Instead of simulating the physics of thousands of individual vertices, this method simulates a small number of "bones" or transforms within a hierarchy. The deformation of the mesh is then handled by the engine's built-in linear blend skinning (LBS) algorithms.</p>

<hr>

<h3><b>1. Technical Implementation Details</b></h3>
<p>The implementation follows a hybrid workflow between 3D modeling and real-time procedural physics:</p>
<ul>
    <li><b>Rigging and Skinning:</b> A 3D model is authored with a skeletal hierarchy. Each vertex in the mesh is assigned "weights" to specific bones (typically up to 4 bones per vertex). When a bone moves, the surrounding mesh deforms according to these weights.</li>
    <li><b>Procedural Spring Motion:</b> Instead of using fixed animations, the bones are controlled by a script (e.g., <i>Dynamic Bone</i> or <i>Jiggle Physics</i>) that treats each bone as a particle in a chain:
        <ul>
            <li><b>Elasticity:</b> Bones attempt to return to their "bind pose" (relative local position and rotation).</li>
            <li><b>Inertia:</b> When the parent object (the robot) moves, the bones "lag" behind or overshoot based on mass and drag coefficients.</li>
        </ul>
    </li>
    <li><b>Constraint Logic:</b> The movement of these bones is governed by simplified physics equations:
        <div class="math-center">$$\theta_{final} = \theta_{target} + \text{SpringForce}(\Delta \theta) + \text{Damping}(\omega)$$</div>
    </li>
    <li><b>Collision Approximation:</b> Collisions are not calculated per-vertex. Instead, simple primitives (Sphere or Capsule Colliders) are attached to the bones or environment. When a collision is detected, the bone's transform is adjusted to stay outside the collider, which indirectly deforms the "skin" (mesh).</li>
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
            <td><b>Extreme Performance:</b> Simulating 10–20 bones is orders of magnitude faster than simulating thousands of vertices, making it ideal for real-time mobile or VR applications.</td>
            <td><b>Non-Physical Deformation:</b> The "softness" is purely visual; there is no calculation of internal stress, volume preservation, or true material properties.</td>
        </tr>
        <tr>
            <td><b>Animation Compatibility:</b> Soft-body effects can be layered on top of keyframed or procedurally generated animations seamlessly.</td>
            <td><b>Rigging Overhead:</b> Requires a technical artist to manually rig the mesh and paint weights in external software like Blender or Maya.</td>
        </tr>
        <tr>
            <td><b>Stability:</b> Unlike vertex-level simulations, bones cannot "explode" or lose their structural integrity, as they are constrained by a hierarchy.</td>
            <td><b>Low Collision Fidelity:</b> Because collision is handled by a few bone-aligned capsules, the mesh may visually clip through objects between the bones.</td>
        </tr>
    </tbody>
</table>

<hr>

<h3><b>3. Application in Robotics Context</b></h3>
<p>In robotics simulation, Skinned Mesh Bone Physics is used for:</p>
<ul>
    <li><b>Secondary Dynamics:</b> Visualizing the swaying of hydraulic hoses, electrical cables, or flexible antennas on a mobile robot.</li>
    <li><b>Soft External Casing:</b> Approximating the "jiggle" of rubberized bumpers or protective silicone skins during high-acceleration maneuvers.</li>
    <li><b>Human-Robot Interaction:</b> Simulating the soft-tissue movement of a human character's limbs when interacted with by a robotic arm, providing a visual cue of contact without the cost of FEM.</li>
</ul>

<hr>

<h3><b>4. Technical Implementation in Unity</b></h3>
<p>To implement this method in Unity:</p>
<ol>
    <li><b>Component:</b> Utilize the <code>SkinnedMeshRenderer</code> to handle the rendering and deformation.</li>
    <li><b>Logic:</b> Use the <b>Unity Animation Rigging</b> package (specifically the <i>Damped Transform</i> or <i>Spring</i> constraints) to create procedural bone movement without external assets.</li>
    <li><b>Optimization:</b> Set the <b>Skin Weights</b> in Project Settings to "4 Bones" or "2 Bones" to balance deformation quality and GPU performance.</li>
</ol>

</body>
</html>