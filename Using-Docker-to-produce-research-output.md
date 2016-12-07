### Let’s use git to retrieve the files we would need to build the Docker image. This would include the Dockerfile and a modified Makefile used during the build process. Also included in this repository are the two data files we would be using to test.

git clone https://github.com/heinedej/situs.git

### Change directory to situs
cd situs

### Build the Docker image
docker build -t docker-situs:<_student-id_> .

### List available images
docker images

### Show information for all the layers in the image
docker history docker-situs:<_student-id_>

### Run the container and generate ouput
docker run -ti -v /home/<_student-id_>/situs/data:/situs docker-situs:<_student-id_> colores emd_2984_low_res_small.ccp4 pdb5a1a_shifted.pdb

### Push Docker image to Gitlab registry (Only instructor)
Follow the instructions from https://gitlab.com/heinedej/docker-situs/container_registry

### Deposit the code to Zenodo
Follow instructions at https://guides.github.com/activities/citable-code/

### Export Docker image and upload to Zenodo
docker save registry.gitlab.com/heinedej/docker-situs > docker-situs.tar
gzip docker-situs.tar
https://zenodo.org/deposit/new


docker save registry.gitlab.com/heinedej/docker-situs > docker-situs.tar
gzip docker-situs.tar
https://zenodo.org/deposit/new

 
