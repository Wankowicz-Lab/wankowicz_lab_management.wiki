Accre is the cluster system managed by Vanderbilt. This is where we will do most of our CPU and GPU-based computing (think bioinformatic analyses, qFit development, machine learning etc.). More info here: [ACCRE](https://help.accre.vanderbilt.edu/index.php?title=Overview).

Once you have requested access, go [here to log in for the first time](https://help.accre.vanderbilt.edu/index.php?title=First_Time_Account_Setup).

MAKE SURE YOU RESET YOUR PASSWORD (accre_password change)

## **Environments**

The majority of our work involves managing Conda environments (alternatively, miniconda or mamba) or Python Virtual Enviroments. You can install either conda/miniconda/mamba using:

Miniconda: `wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`<br>
Conda/Mamba: `wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh`

You can then install them by running `bash <shell_installer_file_you_just_downloaded>`

After this you want to run `miniforge/bin/conda init` and then exit and relogin to your shell.

You can then create or activate your conda environment (`conda create -n my_env` and `conda activate my_env`).

An easier method to create virtual environments is using Python `venv`, natively or through `uv`.

Vanilla python venv:

`python -m venv /path/to/desired/venv`<br>
You can activate the environment by: `source /path/to/desired/venv/bin/activate`

Using `uv`:

`uv` is a rust-based python package manager that tends to run `venv` and `pip` install much faster.

Install `uv`: `pip install uv`<br>
Install venv using uv: `uv venv --python 3.12.0`<br>
Activate environment: `source /path/to/venv/bin/activate`

You can then install packages by using `uv pip install package_name`

## **Running Jupyter Notebooks:**

You can run a jupyter notebook through the [visualization portal](http://portal.accre.vanderbilt.edu/), although we’ve been having trouble launching conda environments with it.

The other way to run a notebook is through submitting a job to ACCRE.

**Running a Notebook without Visualization portal:**

* Create a SLURM script that launches a jupyter-notebook on a compute node as below:

```
#!/bin/bash
#SBATCH --job-name=jupyter
#SBATCH --output=jupyter_output.out
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=12G
#SBATCH --time=12:00:00
#SBATCH --partition=production

#the partition and configurations can be adjusted based on need. The above requests 4 cpu cores

XDG_RUNTIME_DIR=""

#below code is in case you have miniforge installed, change the path below if you have a different package manager or a venv
source ~/miniforge3/etc/profile.d/conda.sh 
conda activate water #replace with your desired environment (make sure jupyter is installed in the env)

cd $HOME
jupyter-notebook --ip=$(hostname -i) --port=8898 
#the port number is arbitrary, you should pick a random port number (between 1000 and 65536)
```

* Run this script (you can name it `jupyter.slurm`) with `sbatch jupyter.slurm`
* Once the script is running, check the output jupyter_output.out  It should look something like this:

```
[I 2024-10-01 11:20:50.598 ServerApp] jupyter_lsp | extension was successfully linked.
[I 2024-10-01 11:20:50.607 ServerApp] jupyter_server_terminals | extension was successfully linked.
[I 2024-10-01 11:20:50.617 ServerApp] jupyterlab | extension was successfully linked.
[I 2024-10-01 11:20:50.626 ServerApp] notebook | extension was successfully linked.
[I 2024-10-01 11:20:51.766 ServerApp] notebook_shim | extension was successfully linked.
[I 2024-10-01 11:20:51.889 ServerApp] notebook_shim | extension was successfully loaded.
[I 2024-10-01 11:20:51.892 ServerApp] jupyter_lsp | extension was successfully loaded.
[I 2024-10-01 11:20:51.893 ServerApp] jupyter_server_terminals | extension was successfully loaded.
[I 2024-10-01 11:20:51.918 LabApp] JupyterLab extension loaded from /panfs/accrepfs.vampire/home/srivasv/miniforge3/envs/water/lib/python3.10/site-packages/jupyterlab
[I 2024-10-01 11:20:51.918 LabApp] JupyterLab application directory is /panfs/accrepfs.vampire/home/srivasv/miniforge3/envs/water/share/jupyter/lab
[I 2024-10-01 11:20:51.919 LabApp] Extension Manager is 'pypi'.
[I 2024-10-01 11:20:51.938 ServerApp] jupyterlab | extension was successfully loaded.
[I 2024-10-01 11:20:51.944 ServerApp] notebook | extension was successfully loaded.
[I 2024-10-01 11:20:51.944 ServerApp] Serving notebooks from local directory: /panfs/accrepfs.vampire/home/srivasv
[I 2024-10-01 11:20:51.944 ServerApp] Jupyter Server 2.14.2 is running at:
[I 2024-10-01 11:20:51.944 ServerApp] http://10.0.32.63:8898/tree?token=ecb71fba4f6312851e97ccc2a19904ebfb672b5dec465c54
[I 2024-10-01 11:20:51.944 ServerApp]     http://127.0.0.1:8898/tree?token=ecb71fba4f6312851e97ccc2a19904ebfb672b5dec465c54
[I 2024-10-01 11:20:51.944 ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[W 2024-10-01 11:20:51.963 ServerApp] No web browser found: Error('could not locate runnable browser').
[C 2024-10-01 11:20:51.963 ServerApp] 
    
    To access the server, open this file in a browser:
        file:///panfs/accrepfs.vampire/home/srivasv/.local/share/jupyter/runtime/jpserver-24203-open.html
    Or copy and paste one of these URLs:
        http://10.0.32.63:8898/tree?token=ecb71fba4f6312851e97ccc2a19904ebfb672b5dec465c54
        http://127.0.0.1:8898/tree?token=ecb71fba4f6312851e97ccc2a19904ebfb672b5dec465c54
[I 2024-10-01 11:20:52.008 ServerApp] Skipped non-installed server(s): bash-language-server, dockerfile-language-server-nodejs, javascript-typescript-langserver, jedi-language-server, julia-language-server, pyright, python-language-server, python-lsp-server, r-languageserver, sql-language-server, texlab, typescript-language-server, unified-language-server, vscode-css-languageserver-bin, vscode-html-languageserver-bin, vscode-json-languageserver-bin, yaml-language-server
```

* The above message means that a jupyter server is running on node <insert_job_node_id>. Now, we just have to tunnel into the node that is running this server on node 8898 (or whatever port you specified)
* Open a fresh terminal and login by: `ssh -L 8000:cn1261:8898 vunetid@login.accre.vanderbilt.edu` Here, 8000 is the port on your local computer (you can pick it), cn1261 is the node the launched job is running on, you can check this with `squeue -u vunetid`. 8898 is the jupyter port we've specified in the first script.
* Once you login, open a browser on you computer and type localhost:8000 (or whatever node you specified in the ssh login). It will ask for a passkey, which can be seen in the jupyter output file with the line `http://10.0.32.63:8898/tree?token=ecb71fba4f6312851e97ccc2a19904ebfb672b5dec465c54`. The passkey is everything after `token=`.
