<html>
<body>
This page explains the concepts and formulae you need to compute the theoretical and practical maximum DPI (dots per inch) for any laser engraver. It covers optical limits (laser spot size), mechanical limits (motion step resolution), and practical recommendations (line overlap and usable DPI for clean results).

***

<!--StartFragment--><h1 data-start="252" data-end="299">DPI Calculation — Theory, Formulae &amp; Workflow</h1>
<p data-start="301" data-end="432">This section explains how to calculate the <strong data-start="344" data-end="367">maximum theoretical</strong> and <strong data-start="372" data-end="396">practical usable DPI</strong> for any laser engraver, using only:</p>
<ul data-start="434" data-end="516">
<li data-start="434" data-end="456">
<p data-start="436" data-end="456">Laser spot size (mm)</p>
</li>
<li data-start="457" data-end="490">
<p data-start="459" data-end="490">Mechanical step resolution (mm)</p>
</li>
<li data-start="491" data-end="516">
<p data-start="493" data-end="516">Optional overlap factor</p>
</li>
</ul>
<p data-start="518" data-end="562">Everything reduces to one base relationship:</p>
<pre class="overflow-visible! px-0!" data-start="564" data-end="596"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>DPI = 25.4 / distance_mm</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="598" data-end="627">Because <strong data-start="606" data-end="626">1 inch = 25.4 mm</strong>.</p>
<hr data-start="629" data-end="632">
<h2 data-start="634" data-end="684">1️⃣ Mechanical Resolution (Theoretical Maximum)</h2>
<p data-start="686" data-end="737">If the motion system can reliably move in steps of:</p>
<pre class="overflow-visible! px-0!" data-start="739" data-end="774"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>s = mechanical_step_size_mm</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="776" data-end="823">Then the maximum theoretical mechanical DPI is:</p>
<pre class="overflow-visible! px-0!" data-start="825" data-end="858"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>DPI_mechanical = 25.4 / s</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="860" data-end="868">Example:</p>
<pre class="overflow-visible! px-0!" data-start="870" data-end="929"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>s = 0.01 mm</span><br><span>DPI_mechanical = 25.4 / 0.01 = 2540 DPI</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="931" data-end="1031">⚠️ This is only the motion limit. It does NOT mean the laser can physically produce dots that small.</p>
<hr data-start="1033" data-end="1036">
<h2 data-start="1038" data-end="1081">2️⃣ Optical Resolution (Spot Size Limit)</h2>
<p data-start="1083" data-end="1146">The real physical limit comes from the <strong data-start="1122" data-end="1145">laser spot diameter</strong>.</p>
<p data-start="1148" data-end="1151">If:</p>
<pre class="overflow-visible! px-0!" data-start="1153" data-end="1181"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>d = spot_diameter_mm</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1183" data-end="1188">Then:</p>
<pre class="overflow-visible! px-0!" data-start="1190" data-end="1220"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>DPI_optical = 25.4 / d</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1222" data-end="1230">Example:</p>
<pre class="overflow-visible! px-0!" data-start="1232" data-end="1287"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>d = 0.08 mm</span><br><span>DPI_optical = 25.4 / 0.08 = 318 DPI</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1289" data-end="1380">This means you cannot produce visually distinct dots smaller than ~318 DPI without overlap.</p>
<hr data-start="1382" data-end="1385">
<h2 data-start="1387" data-end="1431">3️⃣ Rectangular Spots (Different X and Y)</h2>
<p data-start="1433" data-end="1477">Some diode modules produce non-square spots.</p>
<p data-start="1479" data-end="1482">If:</p>
<pre class="overflow-visible! px-0!" data-start="1484" data-end="1543"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>d_x = horizontal spot size</span><br><span>d_y = vertical spot size</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1545" data-end="1550">Then:</p>
<pre class="overflow-visible! px-0!" data-start="1552" data-end="1597"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>DPI_x = 25.4 / d_x</span><br><span>DPI_y = 25.4 / d_y</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1599" data-end="1658">The usable DPI is limited by the <strong data-start="1632" data-end="1657">larger spot dimension</strong>.</p>
<hr data-start="1660" data-end="1663">
<h2 data-start="1665" data-end="1710">4️⃣ Practical Engraving DPI (With Overlap)</h2>
<p data-start="1712" data-end="1783">For smooth grayscale and clean fills, you usually engrave with overlap.</p>
<p data-start="1785" data-end="1792">Define:</p>
<pre class="overflow-visible! px-0!" data-start="1794" data-end="1832"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>f = overlap factor (0 &lt; f ≤ 1)</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<ul data-start="1834" data-end="1911">
<li data-start="1834" data-end="1858">
<p data-start="1836" data-end="1858">f = 1.0 → no overlap</p>
</li>
<li data-start="1859" data-end="1885">
<p data-start="1861" data-end="1885">f = 0.75 → 25% overlap</p>
</li>
<li data-start="1886" data-end="1911">
<p data-start="1888" data-end="1911">f = 0.5 → 50% overlap</p>
</li>
</ul>
<p data-start="1913" data-end="1927">Line interval:</p>
<pre class="overflow-visible! px-0!" data-start="1929" data-end="1958"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>line_interval = d × f</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1960" data-end="1974">Practical DPI:</p>
<pre class="overflow-visible! px-0!" data-start="1976" data-end="2014"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>DPI_practical = 25.4 / (d × f)</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="2016" data-end="2038">Example (50% overlap):</p>
<pre class="overflow-visible! px-0!" data-start="2040" data-end="2130"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>d = 0.08 mm</span><br><span>f = 0.5</span><br><br><span>line_interval = 0.04 mm</span><br><span>DPI_practical = 25.4 / 0.04 = 635 DPI</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="2132" data-end="2233">⚠️ In reality, heat diffusion and material burn will limit useful DPI before this theoretical number.</p>
<hr data-start="2235" data-end="2238">
<h2 data-start="2240" data-end="2271">5️⃣ Final DPI Selection Rule</h2>
<p data-start="2273" data-end="2301">The usable engraving DPI is:</p>
<pre class="overflow-visible! px-0!" data-start="2303" data-end="2345"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>min(DPI_mechanical, DPI_practical)</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="2347" data-end="2370">Then adjusted based on:</p>
<ul data-start="2371" data-end="2448">
<li data-start="2371" data-end="2390">
<p data-start="2373" data-end="2390">Material behavior</p>
</li>
<li data-start="2391" data-end="2404">
<p data-start="2393" data-end="2404">Burn spread</p>
</li>
<li data-start="2405" data-end="2431">
<p data-start="2407" data-end="2431">Power modulation quality</p>
</li>
<li data-start="2432" data-end="2448">
<p data-start="2434" data-end="2448">Visual testing</p>
</li>
</ul>
<hr data-start="2450" data-end="2453">
<h2 data-start="2455" data-end="2483">Typical Real-World Ranges</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Spot Size | Typical Useful DPI <cr>
-- | --
0.10 mm | 200–250 DPI
0.08 mm | 250–350 DPI
0.06 mm | 300–400 DPI

</div></div>
<p data-start="2634" data-end="2747">Above ~400 DPI, many diode systems show diminishing visual improvement on wood and acrylic due to thermal spread.</p>
<!--EndFragment-->
</body>
</html>