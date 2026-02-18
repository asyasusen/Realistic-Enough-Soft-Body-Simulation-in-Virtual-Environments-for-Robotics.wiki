<!DOCTYPE html>
<html>

<body>

<p><b>Reduced Order Modeling</b> (also known as Model Order Reduction) is a mathematical technique used to simplify high-fidelity models (like FEM) into a lower-dimensional "latent space." It is used when a robot's controller needs to predict complex deformations in microseconds.</p>

<h4><b>1. Technical Implementation Details</b></h4>
<ul>
    <li><b>Offline Training:</b> A high-resolution FEM simulation is run thousands of times to observe its dominant "modes" of deformation (often using Principal Component Analysis or Proper Orthogonal Decomposition).</li>
    <li><b>Dimensionality Reduction:</b> The system identifies a few key "basis vectors" that represent 99% of the object's movement.</li>
    <li><b>Online Execution:</b> Instead of solving for 10,000 vertices, the simulation only solves for 10–20 "modal weights," which are then re-projected back into the high-poly mesh for visualization.</li>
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
            <td><b>Bypass Complexity:</b> Offers FEM-level accuracy at the speed of a simple particle system.</td>
            <td><b>Limited to "Known" States:</b> The simulation cannot handle deformations that were not included in the offline training set.</td>
        </tr>
        <tr>
            <td><b>Control Ready:</b> The low-dimensional state is perfect for integration with PID or MPC (Model Predictive Control) robot controllers.</td>
            <td><b>Complex Pre-computation:</b> Requires a significant amount of time and processing power to "train" the model before use.</td>
        </tr>
    </tbody>
</table>

</body>
</html>