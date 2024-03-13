# Start SQL server locally on custom port 1434


## Install SQL server

```sh
docker run -p 1434:1433 -d --name sql1 -e ACCEPT_EULA=Y -e 'MSSQL_SA_PASSWORD=Bla_Bla_123' mcr.microsoft.com/mssql/server:2022-latest
```

## Stop SQL server

You can also do this from [Docker Desktop](https://docker.com)

```sh
docker stop sql1
```

## Delete server

```sh
docker rm sql1
```

## Connect from VS Code

### Install extension `ms-mssql.mssql`:

<img width="375" alt="image" src="https://github.com/moander/wiki/assets/380191/75641727-53a2-44f3-bf4f-cd7bf5564eaf">

### Click SQL server icon on the left side vscode drawer:

<img width="181" alt="image" src="https://github.com/moander/wiki/assets/380191/678f5b3d-fd78-4635-bba6-0355f445765f">

### Add connection:

Enter this connection string and press enter twice:

```
server=localhost,1434; user id=sa; password=Bla_Bla_123; encrypt=true; trustServerCertificate=true
```

1. <img width="395" alt="image" src="https://github.com/moander/wiki/assets/380191/23dbf814-92f4-4b0c-9c61-50eb667f402b">
2. <img width="526" alt="image" src="https://github.com/moander/wiki/assets/380191/b5b47d50-7b9c-4974-adeb-44d9b0b08c25">

### Browse tables

<img width="371" alt="image" src="https://github.com/moander/wiki/assets/380191/11310bf4-94dc-49ff-8238-30543b894e0c">

## Docker Desktop

You can start / stop the SQL server from [Docker Desktop](https://docker.com) as well:

<img width="426" alt="image" src="https://github.com/moander/wiki/assets/380191/2f4bd7a1-1bec-4940-a05e-c552e4e9386a">

