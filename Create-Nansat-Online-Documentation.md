### Requirement
 1. Sphinx : http://sphinx-doc.org/
 1. numpy-doc (Sphinx extension) : https://github.com/numpy/numpydoc
 1. scipy-sphinx-theme : https://github.com/scipy/scipy-sphinx-theme

### Procedure
**1. Install sphinx**
<pre><code>
pip Sphinx install
</pre></code>

**2. Add ”Modifies” and “Creates” to nampydoc default headers**
* Open docscrapy.py in numpydoc folder and modify
 1. Line 108 : Add "'Creates': [ ]," and " 'Modifies': [ ],"
 1. Line 295 : Add "'Creates','Modifies'"
<pre><code>
if section in ('Parameters', 'Returns', 'Raises', 'Warns', 'Other Parameters', 'Attributes', 'Methods', 'Creates', 'Modifies'):
</pre></code>
 1. Line 397: Add "'Creates','Modifies'"
<pre><code>
for param_list in ('Parameters', 'Returns', 'Other Parameters', 'Raises', 'Warns','Creates','Modifies'):
</pre></code>
* Open docscrape_sphinx.py in numpydoc folder and modify
 1. Line 227 and 228: Add
<pre><code>
out += self._str_param_list('Creates')
out += self._str_param_list('Modifies')
</pre></code>
* Open traitsdoc.py in numpydoc folder and modiry
 1. Line 71-72 : Add "'Creates': [ ]," and "'Modifies': [ ],"
 1. Line 93: Add 'Creates', 'Modifies'
<pre><code>
for param_list in ('Parameters', 'Traits', 'Methods', 'Returns','Raises', 'Creates', 'Modifies'):
</pre></code>
* I have done the same modifications to the files in build\lib\numpydoc.

**3. Install numpydoc**
<pre><code>
python setup.py install
</pre></code>

**4. Create rst files for each classes using sphinx-apidoc**
 1. cd parents folder of nansat folder
 1. Create ‘temp’ folder with rst files
<pre><code>
sphinx-apidoc - F - - separate - o temp nansat
</pre></code>
 1. Delete setup.py and sample_nansatBasemap.py in the temp folder
 1. Open nansat.rst file in the temp folder and delete ‘setup’ and ’sample_nansatBasemap’.

**5. Create html for each class using scipy-sphinx-theme**
 1. Copy scipy-sphinx-theme in parents’ folder of nansat. (call ‘class‘ floder)
 1. Delete all rst files in the class folder and copy all rst files in the temp folder.
 1. Modify all nansat class rst files in the class folder (e.g. nansat.domain.rst, nansat.figure.rst etc…) as:

 1. Open conf.py and change (blue) and add (red) parameters

 1. Modify layout.html (Line28) as:
<pre><code>
'<a href="../{{ pathto(master_doc) }}">{{ shorttitle|e }}</a>'
</pre></code>
 1. Compile
<pre><code>
make html
</pre></code>
 1. You will find html files in _build/html

