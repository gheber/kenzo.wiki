The site https://sur-l-analysis-sit.us/ runs in a [JupyterHub](https://jupyter.org/hub) environment on a [Digital Ocean](https://www.digitalocean.com/) VM instance. It uses [GitHub](https://github.com/) for authentication and [DockerSpawner](https://github.com/jupyterhub/dockerspawner) to spawn JupyterHub single-user servers in [Docker](https://www.docker.com/) containers. The Docker containers run [cl-jupyter](https://github.com/fredokun/cl-jupyter), an enhanced interactive Shell for Common Lisp (based on the Jupyter protocol) by [Frederic Peschanski](https://github.com/fredokun). [Quicklisp](https://www.quicklisp.org/beta/) is pre-installed and so is Kenzo.

![Home](https://github.com/gheber/kenzo/blob/master/misc/Home.png)


