## Sphinx
Sphinx is a static documentation generator. You write the webpages in reStructuredText (.rst) or Myst Markdown (.md), and Sphinx converts them into HTML. It can also inspect Python modules (autodoc) and convert the docstrings into HTML. Sphinx also supports pre-built themes for .css styling. We use the [PyData theme](https://pydata-sphinx-theme.readthedocs.io/en/stable/index.html).

__Features:__

- Parses .rst / .md documents
- Builds HTML
- Supports cross-references, math, and theming
- Uses autodoc to pull docstrings directly from source code
- Uses [autosummary](https://www.sphinx-doc.org/en/master/usage/extensions/autosummary.html) to generate stub pages for modules/classes/functions 

The result is a static site served to users.

## Read the Docs hosting
_Read the Docs_ is a free hosting service that builds and serves the documentation with Sphinx.
It:

- Watches the remote repository
- On every push, checks out the repo, installs dependencies, and runs `sphinx-build`

No manual deployment step is needed.

## Updating the documentation

A typical workflow may be something like,

1. Edit content
- .rst / .md pages in /docs or,
- docstrings in the code-base or,
- examples Jupyter notebook

2. Viewing changes
- Build locally using

```bash
cd docs
make html
```

3. commit and push changes to the remote repo
4. RTD automatically updates and publishes the website

Below are guidelines for each part of the workflow.

## Writing Docstrings

We use NumPy-styled docstrings (see [numpydoc](https://numpydoc.readthedocs.io/en/latest/format.html). Sphinx parses this using numpydoc + autodoc. Sphinx is very picky with the syntax of the docstrings. Below is an example describing each part of the docstring: 

### Basic Structure
```python

def new_function(
    param1: np.ndarray, 
    param2: bool = False
    ):
    r"""
    Brief summary in one line.

    Extended explanation, if needed. Keep line length reasonable and
    avoid overly technical notation unless necessary.

    .. versionadded: X.Y.Z
       This is a description about the new things in the function.

    .. versionchanged: X.Y.Z
       This is a description of what changed in the function.

    .. versionremoved: X.Y.Z
       This behavior or parameter no longer exists.
    
    .. deprecated: X.Y.Z
       This thing is no longer supported and will be removed.

    Parameters
    ----------
    param1 : numpy.ndarray of shape (..., 3)
        An array of this, used for that.
 
        .. versionchanged: X.Y.Z
           This is renamed, this parameter behaves differently.

    param2 : bool, optional
        If True, does this. Otherwise, that. Default is False.

    Returns
    -------
    output : ndarray
        Array of this elements defined in that way. Make sure to pay 
        attention to this side case. Expected shapes are 
        
        - ``(x, y, *z)`` if this scenario, double backticks render as code literal
        - ``(w, x, y, *z)`` if that scenario

   output2 : int, optional
        This is another possible output, only returned when this happens.

    See Also
    --------
    module_method : This is a description. The module_method is defined in this script.
    class.method  : class is defined in the package somewhere, method is its class method.
    class : class itself somewhere in package

    Notes
    -----
    - You can include math LaTeX 

      .. math:: 
         \mathbf{x} \cdot \mathbf{y} = \mathcal{C}
     
      or use it inline like :math:`\mathbf{v}`.

    - This is a ``code_literal``, this is a `hyperlink <www.something.com>`_ 
    - This is a reference to a :meth:`class_method` or a :class:`class_somewhere_else`

   Examples
   --------
   This is an example, you do this in code
   
   >>> def method(
   ...     param
   ...  )
   >>> x = method(param=[0, 4])
   >>> x.shape
   (5,)

   Then do this thing,
   
   >>> for i in x:
   ...    x[i] -= 1
   >>> x
   [-1, 0, 1, 2, 3] # ouput line

   """

```

Not all of these things are necessary in every docstring, but "Parameters" and "Returns" are always expected. In the docstring, there can be .rst-type syntax as well that Sphinx will render. For example 

__Sphinx roles for linking__
- `:mod:`: modules
- `:class:` : classes
- `:meth:` : method
- `:func:` : functions
- `:attr:` : attributes

__Math__
Using `` :math:`$x+y$` ``, or 
```python
.. math::
    x + y
```

Sphinx is sensitive to the syntax details and the documentation will not render correctly if the expected syntax is broken. Some of this syntax is .rst (e.g., the double dots and math blocks); see [Sphinx's description of reStructured Text](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#rst-primer). Notice some things about the documentation in general

- The indentation level.
- The extra lines around the math block and the `..versionadded` etc. 
- Backticks surrounding .rst `` :meth:`function` ``
- The raw string prefix behind the opening triple quotes `r"""` . This will treat backslashes literally instead as the start of an escape sequence.


### General style

For guidance on the style of numpy docstrings, see the [numpydoc reference](https://numpydoc.readthedocs.io/en/latest/format.html#overview) or [this example](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html#example-numpy). Generally, we expect,

- The order of the sections should be consistent throughout the documentation, and follow the order written above.
- Imperative tone (“Compute X”, not “Computes X”)
- Be concise but informative
- Use See Also links rather than repeating content
- Add reference knowledge where helpful

## Writing .rst files

Each .rst page in docs/source/ represents a different page of the website. `index.rst` is the homepage, and it links to all of the other .rst pages to be included on the site. For example, at the bottom of `index.rst` we have

```rst
.. toctree::
   :maxdepth: 1
   :hidden:

   Home <self>
   About <about>
   install
   usage
   examples
   CHANGELOG
   formalism
   resources
   citation
```

This will list the names of the pages on the navigation bar at the top of the page. What is written in the code is the name of the .rst file, the name that is rendered by default as the top level header. We can also give the name directly using `Name <file>`. See the [Sphinx documentation](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#rst-primer) for instructions on writing .rst.

## Writing example notebooks

Examples are written as Jupyter notebooks and stored in docs/source/examples. We use the `myst-nb` Sphinx extension to generate the .rst for Sphinx to build the static HTML pages. This will render the .ipynb files as .rst, and allow us to use .rst within the markdown cells.
See [MyST-nb documenation](https://myst-nb.readthedocs.io/en/latest/authoring/jupyter-notebooks.html) for syntax details. 

## Building locally
Upon building, the usage.rst file calls `autosummary` which recursively looks through the package and makes .rst files for each class and method in the docs/source/generated folder.

## Troubleshooting

- If you remove a public class or method, there will still be the residual .rst files in docs/source/generated, and you may get an error like

  ```bash
  WARNING: autodoc: failed to import property 'TBModel.removed_property' from module 'pythtb'; the following exception was raised:
  ```

  Just delete the entire /generated directory and rebuild. 