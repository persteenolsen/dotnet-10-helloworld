# dotnet-10-hello-world

A Hello World Web API created by .NET 10.0.100

# Create a global json

dotnet new globaljson --sdk-version 10.0.100 --force

# Functionality of the Web App

- Just a Hello World Web API

# Tech used for creating the Web App

- A .NET 10 Web API
- A traditional Webhotel for hosting
- VS Code

# Development

dotnet run

# Production

Create a self contained build for production at the remote server / traditionel web hotel

dotnet publish helloworld.csproj --configuration Release --runtime win-x86 --self-contained

Upload the build to remote server

At my remote servers the web.config needs to be without the folowing:

hostingModel="inprocess"

# Development certificate

Installed an ASP.NET Core HTTPS development certificate

To trust the certificate, run: dotnet dev-certs https --trust

