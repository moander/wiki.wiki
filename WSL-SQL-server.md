# Start SQL server locally on custom port 1434


## Install SQL server

```sh
docker run -p 1435:1433 -d --name sql1 -e ACCEPT_EULA=Y -e 'MSSQL_SA_PASSWORD=Bla_Bla_123' mcr.microsoft.com/mssql/server:2022-latest
```

## Stop SQL server

You can also do this from [Docker Desktop](https://docker.com)

```sh
docker stop sql1
```

<img width="426" alt="image" src="https://github.com/moander/wiki/assets/380191/2f4bd7a1-1bec-4940-a05e-c552e4e9386a">

## Delete server

```sh
docker rm sql1
```

