### Download _k223d_
To make a clone of the repository _k223d_ can be done using the following commands:
```
git clone https://github.com/s-murfy/k223d.git
```

## Compile k223d
_k223d_ is written in fortran and requires a fortran compiler in order to build an executable. A makefile is provided which is currently set up to compile for gfortran. However if you have an Intel Fortran compiler, open the make file and uncomment the two relavent ifort FC and FCFLAGS lines and comment the gfortran ones. To compile the k223d type in the terminal:
```
cd k223d/codes 
make 
```
The _k223d_ should now compile. To date this has been tested using gfortran and Intel Fortran, the makefile can be easily manipulated to include other compilers. In the case of the docker example below, gfortran  libraries are preloaded into the docker environment. 

## Running Notebooks
This involves two steps 
1. Compile _k223d_ (outlined above)
2. Start a jupyter notebook

## Open notebook 
After compiling _k223d_ compiled the Jupyter notebooks can be opened. These are found in `notebook` folder. There are two examples provided: in the folder `planar_eg` the file _planar_mesh.ipynb_ is a workflow on how to produce a planar mesh, run _k223d_ and view the results. In the folder `EFSM_eg` the file _read_EFSM20.ipynb_ provides an example on how to read a mesh from the EFSM database, remesh it, run _k223d_, view the results and generate an file that can be viewed in QGIS. 


# Using a Docker Container
There are two approaches that can be used to run _k223d_ through docker. Both methods will require the installation of [docker](https://www.docker.com)
The first and easier is to pull a container from Docker Hub at the following [repository](https://hub.docker.com/repository/docker/shanemurphy190/k223d/). The second is to build the docker image on your computer. To do this follow the instructions below. 


### Build Docker Image
This can be done two ways, the first through a terminal in Docker or in a terminal of the operating system. In both cases the Docker software needs to be running. 
1. navigate to the k223d folder with the dockerfile. 
2. Type the following into the prompt:
    ```
    DOCKER_BUILDKIT=1 docker build -t k223d-image .
    ```
    if this gives an error, it is possible the BUILDKIT is already setup in which case the following will work:
    ```
    docker build -t k223d-image .
    ```
    Another source of error can be caused by having a VPN active when attempting to build the image. 

3. Compiling of the image can take a few minutes     

### Start container
With the container built we can now start the image. 

To do so, either press play in docker, after which a window will appear for optional settings, click down and add `8888` for the `host port` option.

<img src="images/docker_option_settings.png" alt="example of how to set the external port" width="300"/>

- In terminal the following command achieves the same results :

```
docker run -p 8888:8888 -v $(pwd):/app k223d-image
```

In both cases lines of text are streamed to the screen either in docker or in the terminal. In this text look for the two lines with `http://` 

<img src="images/ip_location.png" alt="address for notebook" width="500"/>

Copy one of them into the internet browser to start the jupyter notebook. Generally `http://127.0.0.0.1` works best. 

# Running Notebooks
This involves two steps 
1. Compile _k223d_
2. Start a jupyter notebook

### Compile k223d
_k223d_ is written in fortran and there needs to be compiled with a fortran compiler. In the case of the docker example we will use gfortran whose libraries are preloaded in the docker environment. To compile the k223d, click on the terminal images in the notebook. And type the following commands:
```
cd codes 
make 
```
The _k223d_ should now compile without generating errors. 

### Open notebook 
After compiling _k223d_ compiled the Jupyter notebooks can be opened. These are found in `notebook` folder. There are two examples provided: in the folder `planar_eg` the file _planar_mesh.ipynb_ is a workflow on how to produce a planar mesh, run _k223d_ and view the results. In the folder `EFSM_eg` the file _read_EFSM20.ipynb_ provides an example on how to read a mesh from the EFSM database, remesh it, run _k223d_, view the results and generate an file that can be viewed in QGIS. 

## Exporting/Importing files from a container
If you want to copy a file created by _k223d_ or by one of the Notebooks, right click on the file in the notebook and select download and a copy of the file will be put in your Downloads folder. 

To import files inside the container, start the container and use the _docker cp_ command in a terminal to copy the file in. Below is an example of how to copy the file `test.txt` into the `/notebook/EFSM_eg` folder within in container:
```
docker cp test.txt ContainerID:app/notebook/EFSM_eg
```





