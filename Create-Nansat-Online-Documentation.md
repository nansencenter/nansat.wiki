### Requirement
 1. Sphinx : http://sphinx-doc.org/
 1. numpy-doc (Sphinx extension for Nansat) : https://github.com/nansencenter/numpydoc
 1. scipy-sphinx-theme (for Nansat): https://github.com/nansencenter/scipy-sphinx-theme

### Procedure (if it is the first time...)
#### 1. Install sphinx

#### 2. Download and install numpy-doc
* Download ```cd ~/; git clone git@github.com:nansencenter/numpydoc.git```
* Use version for Nansat ```cd numpydoc; git checkout nansat```
* Install: ```sudo python setup.py install```

#### 3. Switch to the master branch of nansat ```cd ~/nansat; git checkout master```

#### 4. Create html for each method using scipy-sphinx-theme
* Download scipy-sphinx-theme for Nansat: ```cd ~/; git clone git@github.com:nansencenter/scipy-sphinx-theme.git```
* Use configuration to create API for Nansat methods:
  ```cd scipy-sphinx-theme; git checkout nansat-method```
* Generate HTML ```make html```

#### 5. Create html for each class
* Use configuration to create API for Nansat classes:
  ```git checkout nansat-class```
* Generate HTML in subdir ```make html DIR=classes```

#### 6. Deploy generated HTML online
* Switch to gh-pages branch of Nansat: ```cd ~/nansat; git checkout gh-pages```
* Copy generated HTML here: ```cp ~/scipy-sphinx-theme/_build/html/* ./ -r```
* Commit changes: ```git commit -am regenerating API-reference for Nansat 0.5'
* Push new HTML to github: git push origin gh-pages```

If you modify numpydoc and scipy-sphinx-theme by yourself, see: 
https://github.com/nansencenter/nansat/wiki/Setting-Numpydoc-and-scipy-sphinx-theme-to-create-Nansat-Online-Documentation