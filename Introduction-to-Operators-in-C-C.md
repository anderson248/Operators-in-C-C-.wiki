<div>Introduction tutorial for C and C++ programmers detailing how the various unary and binary operators work, and the effects that using them can bring.</div>
</div>
</div>
</div>
<h3 class="dynamic">Introduction</h3>
<p>This tutorial article is an introduction to unary and binary operators. A binary operator is one that has a parameter on either side, while a unary operator has only one parameter. After reading this article, the reader should understand the usage of operators in C and C++ programming well enough to decipher some of the obfuscated code that is often found in third party projects that they might inherit.</p>
<h3 class="dynamic">Operators</h3>
<p>The principle operators in C based languages are:</p>
<ul>
<li>+</li>
<li>-</li>
<li>/</li>
<li>*</li>
<li>=</li>
<li>&lt;&lt;</li>
<li>&gt;&gt;</li>
</ul>
<p>The first five basic operators need very little introduction : they are the standard mathematical operators for addition, subtraction, division and multiplication, along with the traditional equals sign used to assign the result of the calculation to a variable. In other words:</p>
<ul>
<li class="CodeSample">int nInteger = 3 + 1;</li>
</ul>
<p>However, the following would not work:</p>
<ul>
<li class="CodeSample">int nInteger;<br />3 - nInteger = 1; // invalid code</li>
</ul>
<p>The last two operators on the list are left shift and right shift. They allow <a href="https://skywell.software/" rel="dofollow">experienced software developers</a> to actually move the bits in a byte one way or the other. Therefore, if we were to have a number 64, encoded in binary, we could write it thus:</p>
<ul>
<li class="CodeSample">0 1 0 0 0 0 0 0</li>
</ul>
<p>If we were to shift the bits to the left (64 &lt;&lt; 1), we would end up with 128:</p>
<ul>
<li class="CodeSample">1 0 0 0 0 0 0 0</li>
</ul>
<p>If we were to shift the bits to the right (64 &gt;&gt; 1), we would end up with 32:</p>
<ul>
<li class="CodeSample">0 0 1 0 0 0 0 0</li>
</ul>
<p>So, these operators, besides anything else, give us quick access to fast divisions by powers of two, something which can be very useful in programming, especially when combined with Boolean logic.</p>
<h3 class="dynamic">Boolean Logic Operators</h3>
<p>The two principle Boolean logic operators provided in C are:</p>
<ul>
<li>&amp;</li>
</ul>
<p>These are the traditional AND and OR Boolean operations. Taking our example from above, if we were to AND the 64 and 128 values together, we would end up with 0:</p>
<ul>
<li class="CodeSample">1 0 0 0 0 0 0 0<br />AND 0 1 0 0 0 0 0 0<br />= 0 0 0 0 0 0 0 0</li>
</ul>
<p>However, were we to OR these two values together, we would end up with 192:</p>
<ul>
<li class="CodeSample">1 0 0 0 0 0 0 0<br />OR 0 1 0 0 0 0 0 0<br />= 1 1 0 0 0 0 0 0</li>
</ul>
<p>The other common Boolean operator is XOR (eXclusive OR), represented by:</p>
<ul>
<li>^</li>
</ul>
<p>This works as a filter, where a combination of two 1 values will yield 0, but when either input is 1 it will yield 1. So, 192 ^ 128 will yield 64:</p>
<ul>
<li class="CodeSample">1 1 0 0 0 0 0 0<br />XOR 1 0 0 0 0 0 0 0<br />= 0 1 0 0 0 0 0 0</li>
</ul>
<p>Boolean logic operators are binary - they need a parameter each side, like any other mathematical operator. However, binary operators can also be used in a unary fashion.</p>
<h3 class="dynamic">Pre- and Post Increment/Decrement</h3>
<p>Some common uses for the binary operators can be found in simple C programming statements such as for loops:</p>
<div class="CodeSample">for (int i = 0; i &lt; 100;&nbsp;<strong>i++</strong>)</div>
<p>We have placed the post increment operator ++ in bold for ease of identification. Essentially, this piece of code tells the computer to add one to i at each iteration. This is using + as a post increment. That is, the value i is evaluated first, and then one is added to it. So, we could write code such as:</p>
<ul>
<li class="CodeSample">int nX, nY, nZ;<br />nX = 1;<br />nY = 2;<br />nZ = nX + nY++;</li>
</ul>
<p>After execution, nX contains 1, nY contains 3, and nZ contains 3. However, we can also write:</p>
<ul>
<li class="CodeSample">nZ = nX + ++nY;</li>
</ul>
<p>After executing this code, nX contains 1, nY contains 3, but nZ now contains 4. This is because the value of nY has been pre-incremented; one has been added to it before the variable has been evaluated as part of the expression. The - operator can be used in a similar fashion, as a pre or post decrement operator. The other mathematical or Boolean operators can not be used in this way, however, they can be combined with the = operator to achieve some similar behavior.</p>
<h3 class="dynamic">The = Operator</h3>
<p>We can use any of the mathematical operators with the = sign. For example, the following two statements are equivalent:</p>
<ul>
<li>nX += 1;</li>
<li>nX++;</li>
</ul>
<p>These will both compile happily and produce the same result : incrementing nX. However, we can also write:</p>
<ul>
<li class="CodeSample">nX += 2; // add 2<br />nX /= 10; // divide by 10<br />nX *= nX; // square<br />nX ^= 128; // XOR with 128</li>
</ul>
<p>While these can be useful, they should be used with care, as it is easy to lose sight of the original intention of the code, especially if one encounters code such as:</p>
<ul>
<li class="CodeSample">nX /= ++nY + nZ++;</li>
</ul>
<p>This level of obfuscation is all too common in programming where shorthand elegance is often preferred over clarity. However, a compiler may produce more optimized code for the above single line, than for the longhand equivalent:</p>
<ul>
<li class="CodeSample">nY = nY + 1;<br />nX = nX / (nY + nZ);<br />nZ = nZ + 1;</li>
</ul>
<p>With this short guide in hand, most examples should be easily decoded, and possibly even rewritten in cases where clarity is more important than efficiency.</p>