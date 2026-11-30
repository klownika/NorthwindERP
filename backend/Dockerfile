# Etapa 1: compilar y publicar
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish NorthwindERP/src/NorthwindERP.API/NorthwindERP.API.csproj -c Release -o /app

# Etapa 2: solo el runtime y lo publicado
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .
EXPOSE 8080
# Escucha en el puerto de PORT (lo define Railway) o en 8080 si no existe
ENTRYPOINT ["sh", "-c", "ASPNETCORE_URLS=http://+:${PORT:-8080} exec dotnet NorthwindERP.API.dll"]
