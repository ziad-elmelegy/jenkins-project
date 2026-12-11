FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build

WORKDIR /src

COPY application/worker/Worker.csproj .
RUN dotnet restore "Worker.csproj"

COPY application/worker/ .
RUN dotnet publish "Worker.csproj" -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/runtime:7.0 AS final

WORKDIR /app

COPY --from=build /app/publish .

USER app

ENTRYPOINT [ "dotnet", "Worker.dll" ]