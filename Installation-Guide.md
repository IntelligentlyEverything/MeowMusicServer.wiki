- [English](#Installation Guide)
- [简体中文](#安装指南)

# Installation Guide

# Run through executable files
## Linux
Go to [Release](https://github.com/IntelligentlyEverything/MeowMusicServer/releases/latest).

``` sh
mkdir MeowMusicServer
cd MeowMusicServer
mkdir music-uploads # Create a local song folder
mkdir cache # Create cache folder
wget https://github.com/IntelligentlyEverything/MeowMusicServer/releases/download/{version}/MeowMusicServer_linux_{architecture} # Download a version that matches your hardware architecture
echo "WEBSITE_NAME={Your_WebSite_Name}" >> .env # Set your website name
echo "WEBSITE_DESC={Your WebSite Description}" >> .env # Set your website description
echo "WEBSITE_FAVICON=favicon.ico" >> .env # Set your website favicon
echo "HOME_URL={Your Website URL:PORT}" >> .env # Set your website URL
echo "PORT=2233" >> .env # Set your website port
echo "API_CACHE_TIME=24" # Set cache times, measured in hours
chmod +x MeowMusicServer_linux_{architecture} # Add execution permission
./MeowMusicServer_linux_{architecture} # run
```

For API song resources and system song resource settings, you can view metadata resource file examples on your own: https://github.com/IntelligentlyEverything/MeowMusicServer/blob/master/music-uploads/metadata.json.example

## Windows
Go to [Release](https://github.com/IntelligentlyEverything/MeowMusicServer/releases/latest). Download files suitable for your system version
Create your own folder cache and music maps, create your own. env and refer to [Example](https://github.com/IntelligentlyEverything/MeowMusicServer/blob/master/.env.example) Write the configuration and then right-click to run as administrator.

#  Run through source code
Please customize the Golang runtime environment first.

``` sh
git clone git@github.com:IntelligentlyEverything/MeowMusicServer.git
go mod tidy
echo "WEBSITE_NAME={Your_WebSite_Name}" >> .env # Set your website name
echo "WEBSITE_DESC={Your WebSite Description}" >> .env # Set your website description
echo "WEBSITE_FAVICON=favicon.ico" >> .env # Set your website favicon
echo "HOME_URL={Your Website URL:PORT}" >> .env # Set your website URL
echo "PORT=2233" >> .env # Set your website port
echo "API_CACHE_TIME=24" # Set cache times, measured in hours
go run .
```

# 安装指南
