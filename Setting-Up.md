* This is a page devoted to setting up the environment to run the code, specifically in editable mode, as the project is still in development. *

First, create a Conda environment with the necessary version of node: \
`conda create -n jupyterlab-ext --override-channels --strict-channel-priority -c conda-forge -c nodefaults jupyterlab=4 nodejs=20 git copier=9 jinja2-time`

Then, activate the environment: \
`conda activate jupyterlab-ext`

Install the python dependencies and point the local Jupyter lab to the extension build:\
`pip install -ve .`\
`jupyter labextension develop --overwrite .`\
NOTE: These should obviously be run within the project directory.

There tends to be weird package issues, and if this is the case or you have a node_modules or .yarn/cache directory in this project folder already, run the following code:\
`rm -rf node_modules`\
`rm -rf .yarn/cache`

Now, install yarn:\
`conda install yarn`

Install necessary dependencies:\
`yarn install`

Now build the extension (to be repeated whenever a change has been saved):\
`yarn run build`

Run Jupyter Lab in the same environment, and the extension should be there.