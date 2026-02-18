<!DOCTYPE html>
<html>
<body>

<p><b>Shape Matching</b> is a geometrically motivated alternative to physically-based simulation. Instead of solving for forces or energy, it attempts to deform a set of particles such that they maintain their original "rest shape" as closely as possible after being moved by external influences.</p>

<h4><b>1. Technical Implementation Details</b></h4>
<ul>
    <li><b>Goal Positions:</b> For each group of particles (clusters), the system calculates an ideal "goal" position that minimizes the distance between the current deformed state and the original rigid shape.</li>
    <li><b>Optimal Rotation:</b> The system uses <b>Polar Decomposition</b> or <b>Procrustes Analysis</b> to find the best-fit rotation and translation that matches the original shape to the current particle cloud.</li>
    <li><b>Linear Blending:</b> The particles are then moved toward these goal positions. The "softness" is controlled by a stiffness parameter (0 to 1) that determines how much of the correction is applied in a single frame.</li>
    <li><b>Region-Based Matching:</b> To allow for complex deformations, the object is divided into overlapping clusters. Each cluster tries to stay rigid, but because they overlap, the entire object behaves like a flexible soft body.</li>
</ul>

<h4><b>2. Advantages and Disadvantages</b></h4>

<table>
    <thead>
        <tr>
            <th>Advantages</th>
            <th>Disadvantages</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><b>Unconditional Stability:</b> It is mathematically impossible for the simulation to "explode" because it always pulls particles back toward a valid shape.</td>
            <td><b>Artificial Feel:</b> It lacks true physical momentum and internal pressure; it can feel "rubbery" or "damped" rather than truly organic.</td>
        </tr>
        <tr>
            <td><b>Ease of Setup:</b> Does not require a mesh—it can work on raw point clouds or disconnected sets of particles.</td>
            <td><b>Limited Accuracy:</b> Not suitable for high-precision engineering tasks where specific material stress data is required.</td>
        </tr>
    </tbody>
</table>

<h4><b>3. Application in Robotics Context</b></h4>
<p>Useful for <b>Fast Prototyping</b> and <b>Visual Feedback</b>. It is frequently used in Unity plugins like <b>Obi Softbody</b> to maintain the structural integrity of a soft object while allowing it to bend and squish under robot contact.</p>

</body>
</html>