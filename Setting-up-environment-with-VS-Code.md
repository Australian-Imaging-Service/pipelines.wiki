### Software
1. Install VS code
2. Install Docker

### Virtual environment
Create and Activate the new virtual environment see [venv](https://docs.python.org/3/library/venv.html)

### GIT
Clone https://github.com/Australian-Imaging-Service/pipelines

### VS code
1. Select the Python interpreter from venv (using cmd+shift+p -> Select: Python interpreter)
1. Check that the virtual environment is activated
1. In the test explorer tab, choose "Configure Python tests" and select **Pytest**

<br/><img width="280" alt="Screen Shot 2022-07-05 at 4 50 11 pm" src="https://user-images.githubusercontent.com/38680187/177267540-89df7d64-f7c2-4631-9e95-cf94b4877c6b.png"><br/>

### Licenses
Some of the packages used in pipelines require a license
* Freesurfer license can be obtained via [Freesurfer registration](https://surfer.nmr.mgh.harvard.edu/registration.html)
* The fMRIPrep pipeline uses a combination of tools from well-known software packages, including FSL, ANTs, FreeSurfer and AFNI. As such, it also requires a Freesurfer license

At the root of Pipelines project, create a `licenses` directory and upload the required licenses there

### Optional
1. Clone other (AIS) GitHub repositories to be able to modify them
1. In order to use the project in editable mode (i.e. setuptools "develop mode") from a local project path, 
use `pip install -e /path/to/your/repo`