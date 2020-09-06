
# [linux-nginx](https://github.com/dotnet/AspNetCore.Docs/blob/master/aspnetcore/host-and-deploy/linux-nginx.md)

1. PkgManCnsl `dotnet publish --configuration Release`
2. open published location, zip "netcoreappX.X" folder
3. open Powershell at this folder
4. `scp ./netcoreappX.X.zip/ thomas@10.1.10.237 /home/thomas/Downloads`
5. open MobaXTerm to 10.1.10.237
6. `sudo unzip /home/thomas/Downloads/netcoreappX.Z.zip -d /var/www/content.api/`
