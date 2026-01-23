<html>
<body>
<!--StartFragment--><h2 data-start="200" data-end="244">1️⃣ What “timing” really means in an FPGA</h2>
<p data-start="246" data-end="285">The critical path of an FSM is usually:</p>
<pre class="overflow-visible! px-0!" data-start="287" data-end="349"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>State FFs → </span><span><span class="hljs-keyword">next</span></span><span>-</span><span><span class="hljs-keyword">state</span></span><span> combinational logic → State FFs
</span></span></code></div></div></pre>
<p data-start="351" data-end="372">So timing depends on:</p>
<ul data-start="373" data-end="477">
<li data-start="373" data-end="413">
<p data-start="375" data-end="413"><strong data-start="375" data-end="390">Logic depth</strong> (number of LUT levels)</p>
</li>
<li data-start="414" data-end="454">
<p data-start="416" data-end="454"><strong data-start="416" data-end="433">Routing delay</strong> (wires between LUTs)</p>
</li>
<li data-start="455" data-end="477">
<p data-start="457" data-end="477"><strong data-start="457" data-end="477">Fan-in / fan-out</strong></p>
</li>
</ul>
<hr data-start="479" data-end="482">
<h2 data-start="484" data-end="523">2️⃣ Binary FSM: why timing suffers ❌</h2>
<h3 data-start="525" data-end="564">Binary encoding example (10 states)</h3>
<pre class="overflow-visible! px-0!" data-start="565" data-end="602"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-verilog"><span>state = 4'b0110; // S6
</span></code></div></div></pre>
<p data-start="604" data-end="622">To detect a state:</p>
<pre class="overflow-visible! px-0!" data-start="623" data-end="654"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-verilog"><span>if (state == S6)
</span></code></div></div></pre>
<h3 data-start="656" data-end="673">Hardware cost</h3>
<p data-start="674" data-end="698">That comparison becomes:</p>
<ul data-start="699" data-end="775">
<li data-start="699" data-end="713">
<p data-start="701" data-end="713">4 XNOR gates</p>
</li>
<li data-start="714" data-end="740">
<p data-start="716" data-end="740">AND tree to combine them</p>
</li>
<li data-start="741" data-end="755">
<p data-start="743" data-end="755">More routing</p>
</li>
<li data-start="756" data-end="775">
<p data-start="758" data-end="775">Deeper logic cone</p>
</li>
</ul>
<p data-start="777" data-end="833">➡️ <strong data-start="780" data-end="805">Multi-level LUT logic</strong><br>
➡️ <strong data-start="809" data-end="833">Longer critical path</strong></p>
<hr data-start="835" data-end="838">
<h2 data-start="840" data-end="881">3️⃣ One-hot FSM: why timing improves ✅</h2>
<h3 data-start="883" data-end="903">One-hot encoding</h3>
<pre class="overflow-visible! px-0!" data-start="904" data-end="948"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-verilog"><span>state = 10'b0000010000; // S6
</span></code></div></div></pre>
<p data-start="950" data-end="968">To detect a state:</p>
<pre class="overflow-visible! px-0!" data-start="969" data-end="998"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-verilog"><span>if (state[S6])
</span></code></div></div></pre>
<h3 data-start="1000" data-end="1017">Hardware cost</h3>
<ul data-start="1018" data-end="1083">
<li data-start="1018" data-end="1047">
<p data-start="1020" data-end="1047"><strong data-start="1020" data-end="1047">Single flip-flop output</strong></p>
</li>
<li data-start="1048" data-end="1061">
<p data-start="1050" data-end="1061">No decoding</p>
</li>
<li data-start="1062" data-end="1083">
<p data-start="1064" data-end="1083">No comparison logic</p>
</li>
</ul>
<p data-start="1085" data-end="1138">➡️ <strong data-start="1088" data-end="1108">Zero logic depth</strong><br>
➡️ <strong data-start="1112" data-end="1138">Shortest possible path</strong></p>
<hr data-start="1140" data-end="1143">
<h2 data-start="1145" data-end="1190">4️⃣ FPGA LUT architecture LOVES one-hot 🔥</h2>
<p data-start="1192" data-end="1213">FPGAs are built from:</p>
<ul data-start="1214" data-end="1279">
<li data-start="1214" data-end="1230">
<p data-start="1216" data-end="1230"><strong data-start="1216" data-end="1230">Flip-flops</strong></p>
</li>
<li data-start="1231" data-end="1258">
<p data-start="1233" data-end="1258"><strong data-start="1233" data-end="1249">6-input LUTs</strong> (Xilinx)</p>
</li>
<li data-start="1259" data-end="1279">
<p data-start="1261" data-end="1279">Fast local routing</p>
</li>
</ul>
<h3 data-start="1281" data-end="1302">Why this matters:</h3>
<ul data-start="1303" data-end="1420">
<li data-start="1303" data-end="1349">
<p data-start="1305" data-end="1349">One-hot FSMs use <strong data-start="1322" data-end="1349">more FFs but fewer LUTs</strong></p>
</li>
<li data-start="1350" data-end="1379">
<p data-start="1352" data-end="1379">FPGAs have <strong data-start="1363" data-end="1379">abundant FFs</strong></p>
</li>
<li data-start="1380" data-end="1420">
<p data-start="1382" data-end="1420">LUT depth, not FF count, limits timing</p>
</li>
</ul>
<p data-start="1422" data-end="1451">📌 <strong data-start="1425" data-end="1450">Cummings’ key insight</strong>:</p>
<blockquote data-start="1452" data-end="1514">
<p data-start="1454" data-end="1514"><em data-start="1454" data-end="1514">“In FPGAs, flip-flops are free; LUT levels are expensive.”</em></p>
</blockquote>
<hr data-start="1516" data-end="1519">
<h2 data-start="1521" data-end="1555">5️⃣ Next-state logic comparison</h2>
<h3 data-start="1557" data-end="1571">Binary FSM</h3>
<pre class="overflow-visible! px-0!" data-start="1572" data-end="1631"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-verilog"><span>next_state = (state == S3 &amp;&amp; jmp) ? S4 : S5;
</span></code></div></div></pre>
<p data-start="1633" data-end="1642">Requires:</p>
<ul data-start="1643" data-end="1683">
<li data-start="1643" data-end="1655">
<p data-start="1645" data-end="1655">Comparator</p>
</li>
<li data-start="1656" data-end="1661">
<p data-start="1658" data-end="1661">MUX</p>
</li>
<li data-start="1662" data-end="1683">
<p data-start="1664" data-end="1683">Multiple LUT levels</p>
</li>
</ul>
<hr data-start="1685" data-end="1688">
<h3 data-start="1690" data-end="1705">One-hot FSM</h3>
<pre class="overflow-visible! px-0!" data-start="1706" data-end="1766"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-verilog"><span>if (state[S3] &amp;&amp; jmp)
  nextstate[S4] = 1'b1;
</span></code></div></div></pre>
<p data-start="1768" data-end="1777">Requires:</p>
<ul data-start="1778" data-end="1816">
<li data-start="1778" data-end="1788">
<p data-start="1780" data-end="1788">AND gate</p>
</li>
<li data-start="1789" data-end="1816">
<p data-start="1791" data-end="1816">Single LUT (often merged)</p>
</li>
</ul>
<hr data-start="1818" data-end="1821">
<h2 data-start="1823" data-end="1866">6️⃣ Measured effect (real-world numbers)</h2>
<p data-start="1868" data-end="1888">Typical improvement:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Encoding | Max Frequency
-- | --
Binary | ~150–250 MHz
One-hot | ~300–600 MHz

</div></div>
<p data-start="1995" data-end="2047">(Design + device dependent, but trend is consistent)</p>
<hr data-start="2049" data-end="2052">
<h2 data-start="2054" data-end="2083">7️⃣ Timing closure benefit</h2>
<p data-start="2085" data-end="2230">One-hot FSMs:<br>
✔ Reduce critical path length<br data-start="2128" data-end="2131">
✔ Reduce logic fan-in<br data-start="2152" data-end="2155">
✔ Improve routing predictability<br data-start="2187" data-end="2190">
✔ Make <strong data-start="2197" data-end="2230">static timing analysis easier</strong></p>
<p data-start="2232" data-end="2291">This is why Vivado often <strong data-start="2257" data-end="2281">auto-chooses one-hot</strong> for FSMs.</p>
<hr data-start="2293" data-end="2296">
<h2 data-start="2298" data-end="2339">8️⃣ Trade-off: when NOT to use one-hot</h2>
<p data-start="2341" data-end="2441">❌ ASIC designs (FFs are expensive)<br data-start="2375" data-end="2378">
❌ Very large FSMs (100s of states)<br data-start="2412" data-end="2415">
❌ Power-critical designs</p>
<p data-start="2443" data-end="2479">✔ Perfect for <strong data-start="2457" data-end="2479">FPGA control logic</strong></p>
<hr data-start="2481" data-end="2484">
<h2 data-start="2486" data-end="2525">9️⃣ CummingsICU2002 Rule of Thumb 🧠</h2>
<blockquote data-start="2527" data-end="2586">
<p data-start="2529" data-end="2586"><strong data-start="2529" data-end="2552">FPGA FSMs → One-hot</strong><br data-start="2552" data-end="2555">
<strong data-start="2557" data-end="2586">ASIC FSMs → Binary / Gray</strong></p>
</blockquote>
<hr data-start="2588" data-end="2591">
<h2 data-start="2593" data-end="2611">🔚 Bottom line</h2>
<p data-start="2613" data-end="2764"><strong data-start="2613" data-end="2657">One-hot encoding removes decoding logic.</strong><br data-start="2657" data-end="2660">
<strong data-start="2660" data-end="2706">Removing logic shortens the critical path.</strong><br data-start="2706" data-end="2709">
<strong data-start="2709" data-end="2764">Shorter path = higher Fmax = easier timing closure.</strong></p><!--EndFragment-->
</body>
</html>