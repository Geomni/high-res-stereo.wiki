## Docker Run On Omen
```bash
docker run -it --gpus all -v ~/high-res-stereo/model:/workspace/model -v ~/high-res-stereo/data:/workspace/data -v ~/.aws:/root/.aws --shm-size="8G" <docker image>
```

## Setup Instance
[https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#installing-on-amazon-linux](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#installing-on-amazon-linux)
