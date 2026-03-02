<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">

</head>

<body>

<h1>How to Calculate Maximum DPI for a Laser Engraver</h1>

<p>
This page explains how to calculate the <strong>maximum theoretical</strong> and 
<strong>practical usable DPI</strong> for any laser engraver.
</p>

<p>All calculations are derived from a single fundamental rule:</p>

<pre><code>DPI = 25.4 / distance_mm</code></pre>

<p>Because 1 inch = 25.4 mm.</p>

<hr>

<h2>1. Mechanical Resolution (Theoretical Limit)</h2>

<p>If the motion system can reliably move in steps of:</p>

<pre><code>s = mechanical_step_size_mm</code></pre>

<p>Then:</p>

<pre><code>DPI_mechanical = 25.4 / s</code></pre>

<p>Example:</p>

<pre><code>s = 0.01 mm
DPI_mechanical = 25.4 / 0.01 = 2540 DPI</code></pre>

<div class="note">
Mechanical resolution does NOT guarantee optical resolution. 
The laser spot is usually the limiting factor.
</div>

<hr>

<h2>2. Optical Resolution (Spot Size Limit)</h2>

<p>If the laser spot diameter is:</p>

<pre><code>d = spot_diameter_mm</code></pre>

<p>Then:</p>

<pre><code>DPI_optical = 25.4 / d</code></pre>

<p>Example:</p>

<pre><code>d = 0.08 mm
DPI_optical = 25.4 / 0.08 ≈ 318 DPI</code></pre>

<p>
You cannot produce distinct visible detail smaller than the spot size.
</p>

<hr>

<h2>3. Rectangular Spots (Different X and Y)</h2>

<p>Some diode modules produce non-square spots.</p>

<pre><code>d_x = horizontal spot size
d_y = vertical spot size

DPI_x = 25.4 / d_x
DPI_y = 25.4 / d_y</code></pre>

<p>
The usable DPI is limited by the larger spot dimension.
</p>

<hr>

<h2>4. Practical Engraving DPI (With Overlap)</h2>

<p>
To achieve smoother grayscale fills, overlap between lines is usually required.
</p>

<p>Define an overlap factor:</p>

<pre><code>f = overlap factor (0 &lt; f ≤ 1)</code></pre>

<ul>
<li>f = 1.0 → no overlap</li>
<li>f = 0.75 → 25% overlap</li>
<li>f = 0.5 → 50% overlap</li>
</ul>

<p>Line interval:</p>

<pre><code>line_interval = d × f</code></pre>

<p>Practical DPI:</p>

<pre><code>DPI_practical = 25.4 / (d × f)</code></pre>

<p>Example (50% overlap):</p>

<pre><code>d = 0.08 mm
f = 0.5

line_interval = 0.04 mm
DPI_practical = 25.4 / 0.04 = 635 DPI</code></pre>

<div class="note">
In reality, heat diffusion and material burn limit usable DPI 
before reaching theoretical overlap values.
</div>

<hr>

<h2>5. Final DPI Selection Rule</h2>

<pre><code>usable_DPI = min(DPI_mechanical, DPI_practical)</code></pre>

<p>
Then adjust based on:
</p>

<ul>
<li>Material behavior</li>
<li>Burn spread</li>
<li>Laser power modulation quality</li>
<li>Real-world test engraving</li>
</ul>

<hr>

<h2>Typical Real-World Ranges</h2>

<table>
<tr>
<th>Spot Size</th>
<th>Typical Useful DPI</th>
</tr>
<tr>
<td>0.10 mm</td>
<td>200–250 DPI</td>
</tr>
<tr>
<td>0.08 mm</td>
<td>250–350 DPI</td>
</tr>
<tr>
<td>0.06 mm</td>
<td>300–400 DPI</td>
</tr>
</table>

<p>
Above ~400 DPI, many diode systems show diminishing visible improvement 
due to thermal spread.
</p>

<hr>

<h2>Example: Sculpfun S10</h2>

<p>
Specifications (manufacturer listings):
</p>

<ul>
<li>Mechanical accuracy: 0.01 mm</li>
<li>Work area: 390 × 400 mm</li>
<li>Advertised spot size: 0.06–0.08 mm (varies by listing)</li>
</ul>

<h3>Mechanical DPI</h3>

<pre><code>DPI_mechanical = 25.4 / 0.01 = 2540 DPI</code></pre>

<h3>Optical DPI Range</h3>

<pre><code>For 0.06 mm spot:
DPI = 25.4 / 0.06 ≈ 423 DPI

For 0.08 mm spot:
DPI = 25.4 / 0.08 ≈ 318 DPI</code></pre>

<h3>Recommended Starting Range</h3>

<ul>
<li>Start testing at 300 DPI</li>
<li>Increase to 350–400 DPI for fine detail if material allows</li>
<li>Reduce DPI for cutting or heavy burn materials</li>
</ul>

<p>
Mechanical resolution (2540 DPI) is far above optical capability. 
The real limit is defined by spot size and material behavior.
</p>

<hr>

<h2>References</h2>

<ul>
<li>
Sculpfun Official Product Page (S10 Specifications)  
<br>
<a href="https://www.sculpfun.com/products/sculpfun-s10-laser-engraver-machine" target="_blank">
https://www.sculpfun.com/products/sculpfun-s10-laser-engraver-machine
</a>
</li>

<li>
Sculpfun S10 User Manual (PDF)  
<br>
<a href="https://naylampmechatronics.com/img/cms/001191/User%20Manual%20of%20SCULPFUN%20S10%20Laser.pdf" target="_blank">
User Manual PDF
</a>
</li>

<li>
LightBurn Forum – Understanding Line Interval & DPI  
<br>
<a href="https://forum.lightburnsoftware.com/t/understanding-line-interval-dpi-for-engraving/13110" target="_blank">
https://forum.lightburnsoftware.com/t/understanding-line-interval-dpi-for-engraving/13110
</a>
</li>

<li>
DPI vs Line Interval Technical Explanation  
<br>
<a href="https://blazexlaser.com/blogs/news/dpi-vs-line-interval-in-laser-engraving-what-really-impacts-quality" target="_blank">
https://blazexlaser.com/blogs/news/dpi-vs-line-interval-in-laser-engraving-what-really-impacts-quality
</a>
</li>

<li>
Laser Resolution / DPI Calculator  
<br>
<a href="https://siukcnc.co.uk/laser-resolution-calculator/" target="_blank">
https://siukcnc.co.uk/laser-resolution-calculator/
</a>
</li>

<li>
Example Retail Listing Showing Spot Size Variants  
<br>
<a href="https://www.amazon.com/dp/B0B24QSMH9" target="_blank">
Amazon Listing (Sculpfun S10)
</a>
</li>

</ul>

</body>
</html>