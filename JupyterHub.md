The site https://sur-l-analysis-sit.us/ runs in a [JupyterHub](https://jupyter.org/hub) environment on a [Digital Ocean](https://www.digitalocean.com/) VM instance. It uses [GitHub](https://github.com/) for authentication and [DockerSpawner](https://github.com/jupyterhub/dockerspawner) to spawn JupyterHub single-user servers in [Docker](https://www.docker.com/) containers. The Docker containers run [cl-jupyter](https://github.com/fredokun/cl-jupyter), an enhanced interactive Shell for Common Lisp (based on the Jupyter protocol) by [Frederic Peschanski](https://github.com/fredokun). [Quicklisp](https://www.quicklisp.org/beta/) is pre-installed and so is Kenzo.

The home page of a single-user server looks like this: 
![Home](https://github.com/gheber/kenzo/blob/master/misc/Home.png)
The `notebooks` folder contains the Kenzo handbook Jupyter notebooks and other examples.

To launch a vanilla Common Lisp REPL select `New -> SBCL Lisp`:
![New](https://github.com/gheber/kenzo/blob/master/misc/New.png)

The result should look like this:
![SBCL](https://github.com/gheber/kenzo/blob/master/misc/SBCL.png)
You can then evaluate Lisp expressions as you would in the SBCL REPL. Check out the [`cl-jupyter` documentation](https://github.com/fredokun/cl-jupyter/blob/master/about-cl-jupyter.pdf) for a nice introduction.

