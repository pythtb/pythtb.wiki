## Building

While cd'd in the docs/ directory, type 

```bash
make html
```

to make the static HTML pages. 

Alternatively use

```bash
make dirhtml
```

to retain the directory structure and not see the .HTML in the URL. This requires you to launch the pages on localhost.

Upon building, the usage.rst file calls `autosummary` which recursively looks through the package and makes .rst files for each class and method in the docs/source/generated folder.

## Examples

Examples are written as Jupyter notebooks and stored in docs/source/examples. We use the `myst-nb` Sphinx extension to generate the .rst for Sphinx to build the static HTML pages.

## Troubleshooting

If you remove a public class or method, there will still be the residual .rst files in docs/source/generated, and you may get an error like

```bash
WARNING: autodoc: failed to import property 'TBModel.removed_property' from module 'pythtb'; the following exception was raised:
```

Just delete the entire /generated directory and rebuild. 