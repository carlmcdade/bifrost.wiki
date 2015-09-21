<td style="vertical-align:top; padding-left:5px">
 
 <div id="wikiheader">
 
 <img id="star_img" src="https://ssl.gstatic.com/codesite/ph/images/star_off.gif" style="cursor:pointer" onclick="_CS_toggleStar(this,
 {'scope': 'wiki',
 'user': '_CURRENT_USER',
 'item': 'mypeb:ErlangAsAFastKeyValueStoreForPHP'
 });" height="15" width="15">
 
 <span style="font-size:120%;font-weight:bold">ErlangAsAFastKeyValueStoreForPHP</span>
 &nbsp;
 <div> 
 
 
 <br>
 
 <a class="label" style="padding-top: 2px" href="/p/mypeb/w/list?q=label:Featured" title="Listed on project home page">Featured</a>
 
 
 
 <div id="wikiauthor" style="float:right">
 Updated <span title="Tue Mar  9 21:21:33 2010">
 Mar 9, 2010</span>
 
 by 

 <a class="userlink" href="/u/115538745150514938674/">videlalv...@gmail.com</a>
 
 </div>
 </div>
 </div>
 
 <div id="wikicontent">
 <div class="vt" id="wikimaincol">
 <h1><a name="Erlang_as_a_Fast_Key_Value_Store_for_PHP"></a>Erlang as a Fast Key Value Store for PHP<a href="#Erlang_as_a_Fast_Key_Value_Store_for_PHP" class="section_anchor"></a></h1><p>In this post I want to show you some of the neat things that can be done with the PHP-Erlang Bridge extension: A Key Value Store. </p><p>Erlang comes packed with a Key Value store in the form of the ETS module. This is database is pretty fast and efficient for storing the Erlang terms in memory. </p><p>I tried a proof of concept with the PHP extension and I obtained impressive results: Storing 150.000+ items in the ETS in 1 second! All that running on my Macbook Pro. </p><p>What I did was to write a PHP class wrapping the calls to the Erlang ETS module like for example: </p><pre class="prettyprint"><span class="kwd">public</span><span class="pln"> </span><span class="kwd">function</span><span class="pln"> insert</span><span class="pun">(</span><span class="pln">$key</span><span class="pun">,</span><span class="pln"> $value</span><span class="pun">)</span><span class="pln"><br></span><span class="pun">{</span><span class="pln"><br>&nbsp;$x </span><span class="pun">=</span><span class="pln"> peb_encode</span><span class="pun">(</span><span class="str">"[~a, {~a, ~s}]"</span><span class="pun">,</span><span class="pln"> array</span><span class="pun">(</span><span class="pln">array</span><span class="pun">(</span><span class="pln"><br>&nbsp; &nbsp; &nbsp;$this</span><span class="pun">-&gt;</span><span class="pln">name</span><span class="pun">,</span><span class="pln"><br>&nbsp; &nbsp; &nbsp;array</span><span class="pun">(</span><span class="pln">$key</span><span class="pun">,</span><span class="pln"> $value</span><span class="pun">)</span><span class="pln"><br>&nbsp; &nbsp;</span><span class="pun">)));</span><span class="pln"><br>&nbsp;$result </span><span class="pun">=</span><span class="pln"> peb_rpc</span><span class="pun">(</span><span class="str">"ets"</span><span class="pun">,</span><span class="pln"> </span><span class="str">"insert"</span><span class="pun">,</span><span class="pln"> $x</span><span class="pun">,</span><span class="pln"> $this</span><span class="pun">-&gt;</span><span class="pln">link</span><span class="pun">);</span><span class="pln"><br>&nbsp;</span><span class="kwd">return</span><span class="pln"> peb_decode</span><span class="pun">(</span><span class="pln">$result</span><span class="pun">);</span><span class="pln"><br></span><span class="pun">}</span></pre><p>Maps to this call in Erlang: </p><pre class="prettyprint"><span class="pun">&gt;</span><span class="pln"> ets</span><span class="pun">:</span><span class="pln">insert</span><span class="pun">(</span><span class="pln">tablename</span><span class="pun">,</span><span class="pln"> </span><span class="pun">{</span><span class="pln">key</span><span class="pun">,</span><span class="pln"> value</span><span class="pun">}).</span></pre><p>You can see the full code example here: <a href="http://gist.github.com/324043" rel="nofollow">http://gist.github.com/324043</a> </p><p>So here are the steps: </p><p>- Install the PEB extension from source - Start Erlang with this Command: erl -sname node -setcookie abc - Create the ETS table: ets:new(test, [set, named_table, public]). - Save the gist to a file and run it: php ets.php </p><p>So while this is a very simple proof of concept, I just wanted to illustrate some of the cool things that can be done with this extension. For example the speed of encoding/decoding from Erlang to PHP is pretty decent as well as the communication speed. </p><p>Please let me know your thoughts about it in the comments. </p><p>Article Taken from: <a href="http://obvioushints.blogspot.com/2010/03/erlang-as-fast-key-value-store-for-php.html" rel="nofollow">http://obvioushints.blogspot.com/2010/03/erlang-as-fast-key-value-store-for-php.html</a> </p>
 </div>
 </div>
 </td>