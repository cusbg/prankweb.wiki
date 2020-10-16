# Bulk import of p2rank predictions into prankweb
We need p2rank runtime from docker image. To get there follow [deploy tutorial](./P2Rank-Online-Deploy-Server) but do not run the docker compose command.
Instead run following command:
```
docker run -v /data/p2rank-pdbe:/data/p2rank-pdbe --user=1002 -it --rm  p2rank-online_p2rank-web-runtime bash
```
Where you replece path of the mounted volume and user id (UID) to match your setup.


