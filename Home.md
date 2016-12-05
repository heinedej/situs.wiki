### Let’s use git to retrieve the files we would need to build the Docker image. This would include the Dockerfile and a modified Makefile used during the build process.

git clone https://github.com/heinedej/situs.git

### Change directory to situs

cd situs

docker build -t docker-situs .
docker images
docker history docker-situs

docker run -ti -v /home/heine/docker-situs/data:/situs docker-situs colores emd_2984_low_res_small.ccp4 pdb5a1a_shifted.pdb

### Follow the instructions from https://gitlab.com/heinedej/docker-situs/container_registry
