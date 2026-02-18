<!DOCTYPE html>
<html>
<head>
<style>
    body { font-family: "Google Sans Text", sans-serif; line-height: 1.5; color: #333; max-width: 800px; margin: 20px auto; }
    h4 { font-family: "Google Sans", sans-serif; margin-top: 24px; margin-bottom: 12px; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; }
    th, td { border: 1px solid #ddd; padding: 12px; text-align: left; vertical-align: top; }
    th { background-color: #f8f9fa; font-weight: bold; }
    ul { padding-inline-start: 20px; }
    li { margin-bottom: 8px; }
</style>
</head>
<body>

<p><b>ARAP</b> is a geometric optimization method. It treats the soft body as a mesh where each local neighborhood (cell) tries to stay "rigid" while the global shape is deformed by external handles (like a robot arm).</p>

<h4><b>1. Technical Implementation Details</b></h4>
<ul>
    <li><b>Local-Global Iteration:</b> The algorithm alternates between finding the best rigid rotation for each local cell and then stitching those cells together into a globally consistent mesh.</li>
    <li><b>Energy Minimization:</b> It minimizes a quadratic energy functional that penalizes stretching and shearing, ensuring the object maintains its "detail" even when heavily bent.</li>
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
            <td><b>Detail Preservation:</b> Excellent for artistic or "realistic enough" visual feedback in manual teleoperation.</td>
            <td><b>No Internal Physics:</b> Like Shape Matching, it does not calculate real internal pressure or material properties.</td>
        </tr>
        <tr>
            <td><b>Interactivity:</b> Very responsive to user/robot "handles" or manipulation points.</td>
            <td><b>Iterative Cost:</b> Requires multiple linear system solves per frame, which can be expensive for high-poly meshes.</td>
        </tr>
    </tbody>
</table>

</body>
</html>