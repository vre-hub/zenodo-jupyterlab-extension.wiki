* This is a page devoted to setting up the environment to run the code. *

First, create a Conda environment with the necessary version of node: \n
`conda create -n jupyterlab-ext --override-channels --strict-channel-priority -c conda-forge -c nodefaults jupyterlab=4 nodejs=20 git copier=9 jinja2-time`