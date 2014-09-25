### Requirement
 1. Sphinx : http://sphinx-doc.org/
 1. numpy-doc (Sphinx extension) : https://github.com/numpy/numpydoc
 1. scipy-sphinx-theme : https://github.com/scipy/scipy-sphinx-theme

### Procedure
**1. Install sphinx**
<pre><code>
`easy_install -U Sphinx`
</pre></code>

or 

<pre><code>
`pip Sphinx install`
</pre></code>

**2. Add ”Modifies” and “Creates” to nampydoc default headers**
* Open docscrapy.py in numpydoc folder and modify
 1. Line 108 : Add "'Creates': [ ]," and " 'Modifies': [ ],"
 1. Line 295 : Add "'Creates','Modifies'"
 <pre><code>
 `if section in ('Parameters', 'Returns', 'Raises', 'Warns', 'Other Parameters', 'Attributes', 'Methods', 'Creates', 'Modifies'):`
 </pre></code>
 1. Line 397: Add "'Creates','Modifies'"
   <pre><code>
   `for param_list in ('Parameters', 'Returns', 'Other Parameters', 'Raises', 'Warns','Creates','Modifies'):`
   </pre></code>
* Open docscrape_sphinx.py in numpydoc folder and modify
 1. Line 227 and 228: Add
  <pre><code>
    `out += self._str_param_list('Creates')`
    `out += self._str_param_list('Modifies')`
  </pre></code>
* Open traitsdoc.py in numpydoc folder and modiry
 1. Line 71-72 : Add 
  <pre><code>
  "'Creates': [ ]," and "'Modifies': [ ],"
  </pre></code>
 1. Line 93: Add 'Creates', 'Modifies'
  <pre><code>
  `for param_list in ('Parameters', 'Traits', 'Methods', 'Returns','Raises', 'Creates', 'Modifies'):`
  </pre></code>
* I have done the same modifications to the files in build\lib\numpydoc.

**3. Install numpydoc**
<pre><code>
`python setup.py install`
</pre></code>
**4. Create rst files for each classes using sphinx-apidoc**
 1. cd same level as nansat folder
 1. Create ‘temp’ folder with rst files
  <pre><code>
  `sphinx-apidoc - F - - separate - o temp nansat`
  </pre></code>
 1. Delete setup.py and sample_nansatBasemap.py in the temp folder
 1. Open nansat.rst file in the temp folder and delete ‘setup’ and ’sample_nansatBasemap’.

**5. Create html for each class using scipy-sphinx-theme**
 1. Copy scipy-sphinx-theme to the same level as nansat folder. (call ‘class‘ floder)
 1. Delete all rst files in the class folder and copy all rst files in the temp folder.
 1. Modify all nansat class rst files in the class folder (e.g. nansat.domain.rst, nansat.figure.rst etc…) as:
 
 From :
  <pre><code>
  .. automodule:: nansat.mosaic
  :members:
   :undoc-members:
   :show-inheritance:
  </pre></code>
 To:
  <pre><code>
  .. autoclass:: nansat.Mosaic
  
  </pre></code>

 1. Open conf.py and change and add parameters
<pre><code>
project = u'Nansat'
copyright = u'2013, Nansen Center'
version = '0.1' 
release = '0.1'
autoclass_content = 'class'
numpydoc_show_class_members = False
html_theme_options = {
    "edit_link": False,
    "sidebar": None,
    "scipy_org_logo": True,
    'navigation_links': False,
    "rootlinks": [("https://github.com/nansencenter/nansat/", "GitHub")],
}
html_use_modindex = False
html_use_index = False
html_show_sourcelink = False
</pre></code>

 1. Modify _theme/scipy/layout.html 

  1. Line28:
    <pre><code>
    `<a href="../{{ pathto(master_doc) }}">{{ shorttitle|e }}</a>`
    </pre></code>
  1. Line165-166:
    <pre><code>
    `<a href="{{ pathto('../index') }}">`
    `<img style="border: 0;" alt="SciPy" src="{{ pathto('_static/img/nansat_logo.gif', 1) }}"></a>`
    </pre></code>
      
 1. Put nansat_logo.gif in _build/html/_static/img folder
 

 1. Modify Makefile as:
  1. Line 50:
    <pre><code>
    `-rm -rf $(BUILDDIR)/$(DIR)/*`
    </pre></code>
  1. Line 53:
    <pre><code>
    `$(SPHINXBUILD) -b html $(ALLSPHINXOPTS) $(BUILDDIR)/html/$(DIR)`  
    </pre></code>
  1. Line 55:
    <pre><code>
    `@echo "Build finished. The HTML pages are in $(BUILDDIR)/html/$(DIR)."`
    </pre></code>

 1. Add GoogleAnalytics code to the end of all pages.
   
    Create '_templates' folder under 'method' folder and add layout.html as:
    ```
    {% extends "!layout.html" %}

    {% block footer %}
    {{ super() }}
    <script>
      (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
      (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
      m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
      })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

      ga('create', 'UA-43252602-1', 'nansencenter.github.io');
      ga('send', 'pageview');

    </script>
    {% endblock %}
    ```

 1. Compile
  <pre><code>
  `make html DIR=classes`
  </pre></code>
 1. You will find html files in _build/html/classes

**6. Create html for each method using scipy-sphinx-theme**
 1. Copy scipy-sphinx-theme to the same level as nansat folder. (call ‘method‘ floder)
 1. Delete all rst files in the method folder and copy all rst files in the temp folder.
 1. Modify all nansat module rst files in the class folder (e.g. nansat.domain.rst, nansat.figure.rst etc…) as:

  From:
  <pre><code>
  .. automodule:: nansat.mosaic
  :members:
   :undoc-members:
   :show-inheritance:
  </pre></code>
  To:
  <pre><code>
  .. automodule:: nansat.mosaic
  :members:
  :no-undoc-members:
  :inherited-members:
  </pre></code>
 
 1. Modify nansat.rst
  From:
  <pre><code>
  .. automodule:: nansat
  :members:
   :undoc-members:
   :show-inheritance:
  </pre></code>
  To:
  <pre><code>
  .. automodule:: nansat
  :members:
  :no-undoc-members:
  :inherited-members:
  </pre></code>

 1. Open conf.py and change and add parameters
  <pre><code>
  project = u'Nansat'
  copyright = u'2013, Nansen Center'
  version = '0.1' 
  release = '0.1'
  autoclass_content = 'init'
  numpydoc_show_class_members = True
  html_theme_options = {
      "edit_link": False,
      "sidebar": None,
      "scipy_org_logo": False,
      'navigation_links': True,
      "rootlinks": [("https://github.com/nansencenter/nansat/", "GitHub")],
  }
  html_use_modindex = True
  html_use_index = True
  html_show_sourcelink = True
  </pre></code>
 1. Modify layout.html (Line166) as:
  <pre><code>
  `src="{{ pathto('_static/img/nansat_logo.gif', 1) }}"`
  </pre></code>
 1. Put nansat_logo.gif in _build/html/_static/img folder

 1. Modify index.rst as:

  <pre><code>
  `Nansat documentation`
  `=====================`
  .. toctree::
     :maxdepth: 4
  
  `Classes`
  `========`
  `Domain <classes/nansat.domain.html>`_
  `Nansat <classes/nansat.nansat.html>`_
  `VRT <classes/nansat.vrt.html>`_
  `GeolocationArray <classes/nansat.geolocationarray.html>`_
  `Figure <classes/nansat.figure.html>`_
  `NansatMap <classes/nansat.nansatmap.html>`_
  `NansatShape <classes/nansat.nansatshape.html>`_
  `Mosaic <classes/nansat.mosaic.html>`_

  `Methods`
  `========`
  `Domain <nansat.domain.html>`_
  `Nansat <nansat.nansat.html>`_
  `VRT <nansat.vrt.html>`_
  `GeolocationArray <nansat.geolocationarray.html>`_
  `Figure <nansat.figure.html>`_
  `NansatMap <nansat.nansatmap.html>`_
  `NansatShape <nansat.nansatshape.html>`_
  `Mosaic <nansat.mosaic.html>`_

  `Indices and tables`
  `==================`
  `* :ref:`genindex``
  `* :ref:`modindex``
  `* :ref:`search``
  </pre></code>

 1. Add GoogleAnalytics code to the end of all pages.
   
    Create '_templates' folder under 'method' folder and add layout.html as:
    ```
    {% extends "!layout.html" %}

    {% block footer %}
    {{ super() }}
    <script>
      (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
      (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
      m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
      })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

      ga('create', 'UA-43252602-1', 'nansencenter.github.io');
      ga('send', 'pageview');

    </script>
    {% endblock %}
    ```

 1. Compile
  <pre><code>
  `make html`
  </pre></code>
 1. You will find html files in _build/html

 1. Copy ‘ classes’ folder in class/_build/html  into method/ _build/html

