### Requirement
 1. Sphinx : http://sphinx-doc.org/
 1. numpy-doc (Sphinx extension) : https://github.com/numpy/numpydoc
 1. scipy-sphinx-theme : https://github.com/scipy/scipy-sphinx-theme

### Procedure (if it is the first time...)
**1. Install sphinx**

**2. Download and install numpy-doc**
* Download numpy-doc 
* Replace the all files in documentation/numpydoc (branch60).
* Install numpy-doc

**3. Create html for each class using scipy-sphinx-theme**
* Copy scipy-sphinx-theme to the parents' folder of nansat folder.
* Rename the folder as 'class'
* Replace and add all files in documentation/sphinx-scipy-theme/class (branch60).
* Compile as:
  `make html DIR=classes`

**4. Create html for each method using scipy-sphinx-theme**
* Copy scipy-sphinx-theme to the parents' folder of nansat folder.
* Rename the folder as 'method'
* Replace and add all files in documentation/sphinx-scipy-theme/method (branch60).
* Compile as:
  `make html`
* copy class/_build/html/classes folder into method/_build/html

### Procedure (update)
**1. Update html for classes**
* cd class
* `make html DIR=classes`

**2. Update html for methods**
* cd method
* `make html`
* copy class/_build/html/classes folder into method/_build/html


If you modify numpydoc and scipy-sphinx-theme by yourself, see: 
https://github.com/nansencenter/nansat/wiki/Setting-Numpydoc-and-scipy-sphinx-theme-to-create-Nansat-Online-Documentation