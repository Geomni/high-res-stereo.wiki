## Docker Run On Omen
```bash
docker run -it --gpus all -v /home/piauto/high-res-stereo/model:/workspace/model -v /home/piauto/high-res-stereo/data:/workspace/data -v /home/piauto/.aws:/root/.aws --shm-size="8G" <docker image>
```
