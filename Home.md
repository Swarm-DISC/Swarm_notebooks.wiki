## Notes on scripted execution of notebooks

Using [nbconvert](https://nbconvert.readthedocs.io/en/latest/execute_api.html):
```
jupyter nbconvert --to notebook --inplace --execute --ExecutePreprocessor.timeout=1200 notebooks/*
```
This executes all notebooks in-place, overwriting the previous state of the output cells.

Another option is [jupyter-cache](https://jupyter-cache.readthedocs.io/en/latest/index.html) (which caches the executed state in a separate location and intelligently determines if that needs to be updated) - this is used by [jupyter-book](https://jupyterbook.org/intro.html), which is in turn used by [nbmake](https://github.com/treebeardtech/nbmake). nbmake is a plugin for pytest, with possibility for parallel execution, and by using jupyter-book, offers some extra control on the generated notebook html [using notebook cell metadata](https://jupyterbook.org/content/execute.html?highlight=allow_error#dealing-with-code-that-raises-errors). The problem with these is that the tqdm progress bars from viresclient get messed up (appear many times instead of just once at 100%) - [possible solution?](https://github.com/tqdm/tqdm/issues/506#issuecomment-373126698).

Non-automated initial jupyter book is at https://vigilant-kirch-b18653.netlify.app - transitioning to swarm.magneticearth.org for permanent location, pending approval

Recipe to compile book locally, using nbconvert (storing executed state inplace):
```
git clone https://github.com/Swarm-DISC/Swarm_notebooks.git
cd Swarm_notebooks
docker run -v $(pwd):/home/jovyan -u root -e VIRES_TOKEN=$VIRES_TOKEN \
	registry.gitlab.eox.at/esa/vires_vre_ops/vre-swarm-notebook:0.7.5 \
	bash -c \
	'
	      export CDF_LIB=/opt/conda/lib && \
	      pip install --upgrade viresclient && \
	      viresclient set_token https://vires.services/ows $VIRES_TOKEN && \
	      viresclient set_default_server https://vires.services/ows && \
	      pip install jupyter-book --ignore-installed && \
	      pip install --upgrade nbconvert && \
	      jupyter nbconvert --to notebook --inplace --execute --ExecutePreprocessor.timeout=1200 notebooks/* && \
	      jupyter-book build .
	'
```

Alternative using nbmake (benefitting from parallelisation; jupyter-cache), notes:
```
pip install nbmake[html] pytest-xdist[psutil] --ignore-installed
pip install --upgrade jupyter-book
pytest --numprocesses 2 --nbmake
```
should store the executed state in jupyter-cache, then use
```
jupyter-book build .
````
to build the book from the cache. Might need `jupyter-book clean .` to fix things between builds