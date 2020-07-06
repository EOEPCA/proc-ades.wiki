You can create a persistence of the deplyed processing services and the results of the processes.

The applications, inside the Docker container, are run by the user `apache` with
id `48`. This information defines the types of permissions that must be assigned to the shared filesystem.

The container paths to share are:

1. /zooservices/
2. /var/www/html/res/
3. /opt/zooservices_user

```sh
cd /tmp/

mkdir zooservices/ zooservices_user/
mkdir -p  res/statusInfos

sudo chown 48:48  zooservices
sudo chown 48:48  res
sudo chown 48:48  res/statusInfos
sudo chown 48:48  zooservices_user
```

and run the ADES container this way

```sh
sudo docker run --rm  -d --name zoo --network host -v $PWD/zooservices_user:/opt/zooservices_user -v $PWD/zooservices:/zooservices/  -v  $PWD/res:/var/www/html/res proc-ades:1.0
```

and now install a new service following the example in the section

The results and the new library can be shown into the folders `res` and `zooservices`

```txt
[folder@host tmp]$ ls res/
eoepcaadesdeployprocess_fea18f9c-a65f-11ea-b533-0242ac110002_error.log   fea18f9c-a65f-11ea-b533-0242ac110002_lenv.cfg
eoepcaadesdeployprocess_fea18f9c-a65f-11ea-b533-0242ac110002.json        fea18f9c-a65f-11ea-b533-0242ac110002.pid
eoepcaadesdeployprocess_fea18f9c-a65f-11ea-b533-0242ac110002.xml         fea18f9c-a65f-11ea-b533-0242ac110002.sid
eoepcaadesdeployprocess_final_fea18f9c-a65f-11ea-b533-0242ac110002.json  statusInfos


[folder@host tmp]$ ls zooservices/
eoepcaadesdeployprocess.zcfg    eo_metadata_generation_1_0.yaml  eo_metadata_generation_1_0.zo  libargo_interface.so  libepcatransactional.zo  main.cfg  wps_status.zo
eoepcaadesundeployprocess.zcfg  eo_metadata_generation_1_0.zcfg  GetStatus.zcfg                 libeoepcaargo.so      longProcess.zcfg         oas.cfg
```
