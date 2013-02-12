<p> Download Flex sdk version 3.6 from http://www.adobe.com/cfusion/entitlement/index.cfm?e=flex3sdk </p>

<p> You will need the 'mxmlc' executable (in '/path/to/flex3sdk/bin/') to compile the .as files. You can add it to your PATH by editing the ~/.bashrc file:
<pre> gedit ~/.bashrc & </pre>
<p> Add the following line to the bottowm of the file:</p>
<pre>export PATH=path/to/flex3sdk/bin/:$PATH</pre>
<p> Save and close.</p>


<p>Specify the version of your flash player in the /flex3sdk/frameworks/flex-config.xml by modifying the target-player tag</p>
<pre>    &lt;target-player&gt;11.1.0&lt;/target-player&gt;
</pre>
<p>You also have to make sure that there is a corresponding PlayerGlobal (.swc) file in the /path/to/flex3sdk/X where X corresponds to the version of the target player. You can download the playerglobal.swc from http://www.adobe.com/support/flashplayer/downloads.html </p>

<p> To compile <pre>myActionscript.as</pre> execute the following in a command shell:</p>
<pre> mxmlc myActionscript.as</pre>

<p> Note that all the .swf files are kept in the media/swf/ folder. Therefore, after compilation you have to move the file in the media/swf folder</p>