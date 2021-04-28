[Jupyter Book](https://jupyterbook.org/) is used to build and display the notebooks and documentation in HTML. Some reasons to use Jupyter Book:

- Simpler than Sphinx directly:
  - Markdown is simpler than RST so it's easier to write. [MyST](https://jupyterbook.org/content/myst.html) provides a few focussed extensions to MD suitable for this kind of documentation
  - First-class support for notebooks avoids necessity to configure Sphinx extensions to make use of them
  - Limiting to a simple `_toc.yml` and `_config.yml` should make it more maintainable (and more scientist-friendly)
- Good support for the workflow of storing notebooks unexecuted (without outputs), thus providing a cleaner git history and avoiding unnecessary swelling of the repository with large binary blob changes
- Caching of notebook execution between builds helps during development, reducing long waiting times for notebook execution, while not modifying the `.ipynb` file itself