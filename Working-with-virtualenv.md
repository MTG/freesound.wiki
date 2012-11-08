<p>&nbsp;</p>
<h1 class="western">Work in a virtualenv [optional]</h1>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Install virtualenv</span></span></p>
<p>It is recommended to install the virtualenv after we install all the  packages for python from freesound github. Otherwise issues can be faced  when installing a specific package to the environment. The solution  will be to install all the packages on python and export them afterwards  in the environment.</p>
<p><br><br></p>
<ol>
<li>
<p>Install virtualenv</p>
<pre class="western"><code class="western">sudo pip install virtualenv virtualenvwrapper</code></pre>
<p>&nbsp;</p>
</li>
<li>
<p>Create a virtualenv [freesound]</p>
<p>You can specify the [–no-site-packages] option not to inherit 	the  libraries from previous Python installations. But then you will 	have to  install the python packages into the freesound environment.</p>
<p>You can also use the option [--distribute] for working with 	Python module distributors.</p>
<pre class="western">mkdir -p /srv/python-environments<br>cd /srv/python-environments<br>virtualenv --distribute freesound</pre>
</li>
<li>
<p>Activate the virtual environment and use it</p>
<pre class="western">source freesound/bin/activate</pre>
</li>
<li>Use yolk to list the packages in the virtual environment</li>
<pre class="western">pip install -E freesound yolk</pre>
<p style="margin-bottom: 0in;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List installed packages</p>
<pre class="western">yolk -l</pre>
<p>You can deactivate the environment using deactivate command.</p>
<p>&nbsp;</p>
</ol>
<p style="margin-bottom: 0in;"><em>References: </em></p>
<p style="margin-left: 0.51in; margin-bottom: 0in;"><a href="http://www.saltycrane.com/blog/2009/05/notes-using-pip-and-virtualenv-django/"><em>http://www.saltycrane.com/blog/2009/05/notes-using-pip-and-virtualenv-django/</em></a></p>
    