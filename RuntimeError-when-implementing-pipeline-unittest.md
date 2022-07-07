There was a timeout connecting to GitHub when trying to build docker image from the YAML specs for smriprep.  

The issue was resolved by this trick: cloning Neurodocker locally and installing it in our local virtual environment (venv) (it will be good when Pydra and Neurodocker make new releases so we can stick to the PyPI version).