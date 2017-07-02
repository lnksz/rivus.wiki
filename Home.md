# quick'n'dirty rivus wiki 
--------------
*Only for small tipps or remarks, not instead of proper docs!*

## Windows Enviroment Set-ups
If no easy standard way of installation is awaylable, then a good plan-b can be: [gohlke](http://www.lfd.uci.edu/~gohlke/pythonlibs/) and on how to install whl-s : [wheel install](https://pip.pypa.io/en/latest/user_guide/#installing-from-wheels)
### Debugging with PyCharm
If the debugging is not running out-of-the-box, for me installing fiona and some geopandas related packages by hand solved the problem. [ [geopandas-win](http://geoffboeing.com/2014/09/using-geopandas-windows/), [fiona-issue](https://github.com/Toblerity/Fiona/issues/402) ]
### Graph libs -- python-igraph
[pycairo](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pycairo) --> [python-igraph](http://www.lfd.uci.edu/~gohlke/pythonlibs/#python-igraph)
### Graph libs -- graph-tools
... meant to work on unixlike OSs. I will have a look at the docker solution.

## Dependency handling -  `TODO create issue`
* Have a look at this conda setup with req.txt -  [scipy-example](https://github.com/kjordahl/SciPy-Tutorial-2015)
* extra pkgs to readme: xlrd, openxls...

## Conda with jupyter

* for interactive matplots: `%matplotlib notebook`
* for seeing and changing among conda-envs `conda install nb_conda`
