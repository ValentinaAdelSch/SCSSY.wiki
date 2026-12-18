<h2>How to read this file</h2>
<ul>
<li>Anything between <code>/*</code> and <code>*/</code> is just a <strong>note</strong>. The computer ignores it. It's there to help you.</li>
<li>Every setting ends with a <code>;</code>. If you delete one by accident, things can stop working.</li>
<li><code>!important</code> means "use this style, no matter what." You can leave it as it is.</li>
</ul>
<hr>
<h2>1. Colors</h2>
<pre><code class="language-css">:root {
    --pink: #ff8ad6;
    --black: #000;
    --pinkc: #dd98c5;
    --pinkst: #ff00d2;
    --red: #f00;
}
</code></pre>
<p><code>:root</code> is the place where we keep our colors. Each color has a name (like <code>--pink</code>), and the code after it (like <code>#ff8ad6</code>) is the color itself.</p>
<p><strong>To change a color:</strong> search "color picker" on Google, pick one you like, copy its code (it starts with <code>#</code>) and paste it in place of the old one.</p>
<h3>Adding a new color</h3>
<p>Want a color that isn't in the list? You can add your own:</p>
<ol>
<li>Inside <code>:root</code>, add a new line with a name that starts with <code>--</code> (two dashes), a <code>:</code>, the color code, and a <code>;</code> at the end:</li>
</ol>
<pre><code class="language-css">:root {
    --pink: #ff8ad6;
    --blue: #4da6ff;
}
</code></pre>
<ol start="2">
<li>To use it, write <code>var(--blue)</code> wherever you want that color:</li>
</ol>
<pre><code class="language-css">color: var(--blue) !important;
text-shadow: 0 0 8px var(--blue) !important;
</code></pre>
<p><strong>Remember:</strong></p>
<ul>
<li>The name must start with <code>--</code> and can't have spaces. Use a dash instead (<code>--light-blue</code>).</li>
<li>Don't forget the <code>;</code> at the end.</li>
<li>The name after <code>var(</code> must be exactly the same as the one you created.</li>
</ul>
<hr>
<h2>2. Font</h2>
<pre><code class="language-css">@import url('https://fonts.googleapis.com/css2?family=VT323&amp;display=swap');
</code></pre>
<p>This loads a pixel-style font called <strong>VT323</strong>, which looks like an old computer screen.</p>
<p><strong>To use another font:</strong> go to <a href="https://fonts.google.com">fonts.google.com</a>, pick one, and replace <code>VT323</code> with its name in two places: here and in the <code>font-family</code> line.</p>
<p>Icons are left alone so they don't break.</p>
<hr>
<h2>3. Text color and glow</h2>
<pre><code class="language-css">text-shadow: 0 0 8px var(--pink) !important;
</code></pre>
<p><code>text-shadow</code> makes the letters glow, a bit like a neon sign. The numbers mean:</p>

Part | What it does
-- | --
first 0 | moves the glow left or right
second 0 | moves the glow up or down
8px | how big and soft the glow is
var(--pink) | the color of the glow


<p>Keep the first two numbers at <code>0</code> and the glow stays right behind the letters. Make <code>8px</code> bigger (like <code>15px</code>) for a stronger glow, or smaller (like <code>3px</code>) for a softer one. Change it to <code>0</code> for no glow.</p>
<hr>
<h2>4. Text size</h2>
<p>Add this line inside the last block (the one with <code>color</code> and <code>text-shadow</code>):</p>
<pre><code class="language-css">font-size: 20px !important;
</code></pre>
<p>Bigger number means bigger letters. Pixel fonts like VT323 look small, so try between <code>18px</code> and <code>24px</code>.</p>
<hr>
<h2>Quick tips</h2>
<ul>
<li>Change <strong>one thing at a time</strong>, so you know what caused a change.</li>
<li>If something looks broken, check that no <code>;</code> is missing.</li>
<li>Save a copy of the original before you start.</li>
</ul></body></html>