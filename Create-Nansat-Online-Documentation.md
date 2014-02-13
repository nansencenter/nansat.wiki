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



