This page contains instructions for performing Acceptance Testing for the DIST-S1 Interface delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Interface release, currently SAS **v0.0.3**. These instructions assume the user has Docker installed on their local machine.

# Acquiring the DIST-S1 Interface Docker Image

The image is currently hosted on the public Github repository for [https://github.com/opera-adt/dist-s1](dist-s1). No additional credentials should be needed to either clone the repo or pull the SAS Docker image.

# Loading the image into Docker

The first step in running the DIST-S1 image is to load it into Docker via the following command:

    docker pull ghcr.io/opera-adt/dist-s1:0.0.3

This should add the Docker image to your local repository with the name `ghcr.io/opera-adt/dist-s1` and the tag `0.0.3`. 

# Preparing the test data

For the current DIST-S1 Interface delivery, all test data is bundled into the SAS Docker image for use with the built-in unit test suite. No external download or setup of test assets is required for this delivery.

# Executing the unit test suite within the DIST-S1 container

To ensure the downloaded DIST-S1 container is executing as expected, we can run its built-in Python unit test suite from within the container:

    docker run ghcr.io/opera-adt/dist-s1:0.0.3 bash -l -c 'cd dist-s1 && pytest tests'

For this Acceptance Test, all tests within the suite are expected to pass. A passing pytest report should match the following:

```
$ docker run ghcr.io/opera-adt/dist-s1:0.0.3 bash -l -c 'cd dist-s1 && pytest tests'
============================= test session starts ==============================
platform linux -- Python 3.13.0, pytest-8.3.3, pluggy-1.5.0
rootdir: /home/ops/dist-s1
configfile: pyproject.toml
plugins: anyio-4.6.2.post1, cov-6.0.0
collected 3 items

tests/test_main.py .                                                     [ 33%]
tests/test_package.py .                                                  [ 66%]
tests/test_runconfig_model.py .                                          [100%]

============================== 3 passed in 1.44s ===============================
```
