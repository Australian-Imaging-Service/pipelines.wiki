1. Install VS code
1. Clone https://github.com/Australian-Imaging-Service/pipelines repo and add it to a VS code workspace
1. Create Python virtual environment (see https://docs.python.org/3/library/venv.html)
1. Activate the new virtual environment
In VS code
1. Select the Python interpreter from venv (using cmd+shift+p)
1. In the test explorer tab, choose "Configure Python tests" and select Pytest
<br/><img width="280" alt="Screen Shot 2022-07-05 at 4 50 11 pm" src="https://user-images.githubusercontent.com/38680187/177267540-89df7d64-f7c2-4631-9e95-cf94b4877c6b.png"><br/>
1. Install arcana ( `pip install -e /path/to/your/repo` if you want to be able to modify it)