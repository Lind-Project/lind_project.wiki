## Launching the LIND LAMP stack

Currently only works on Linux

```
docker pull securesystemslab/lind-lamp 
docker run --privileged --ipc=host --cap-add=SYS_PTRACE --cap-add=SYS_ADMIN --name=demo_lind_lamp -p 8888:80 -it securesystemslab/lind-lamp /bin/bash
```

## Connecting to the LIND LAMP Stack

From another terminal you can curl or run the [wrk benchmarker](https://github.com/wg/wrk.git)

```
curl http://localhost:8888/ > out.html 

or 

wrk -t1 -c1 -d30 --timeout 30 http://localhost:8888/
```

## Test Description

The test sets up and runs the entire LAMP stack (Postgres, Nginx, Python w/ Gunicorn + Flask), serving a dynamic HTML page of 2MB. Each request sent on flask generates 2048 database rows and performs INSERT, SELECT and DELETE on the rows.

