- [English](#Installation-Guide)
- [简体中文](#安装指南)

# Installation-Guide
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
Go to [Release](https://github.com/IntelligentlyEverything/MeowMusicServer/releases/latest).
Download files suitable for your system version
Create your own folder cache and music-uploads, create your own .env and refer to [Example](https://github.com/IntelligentlyEverything/MeowMusicServer/blob/master/.env.example) Write the configuration and then right-click to run as administrator.

For API song resources and system song resource settings, you can view metadata resource file examples on your own: https://github.com/IntelligentlyEverything/MeowMusicServer/blob/master/music-uploads/metadata.json.example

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

For API song resources and system song resource settings, you can view metadata resource file examples on your own: https://github.com/IntelligentlyEverything/MeowMusicServer/blob/master/music-uploads/metadata.json.example

# 安装指南
# 通过发布文件安装
## Linux
前往[发布](https://github.com/IntelligentlyEverything/MeowMusicServer/releases/latest).

``` sh
mkdir MeowMusicServer
cd MeowMusicServer
mkdir music-uploads # 创建本地音乐文件夹
mkdir cache # 创建缓存文件夹
wget https://github.com/IntelligentlyEverything/MeowMusicServer/releases/download/{version}/MeowMusicServer_linux_{architecture} # 下载与你硬件相符架构的发布文件
echo "WEBSITE_NAME={Your_WebSite_Name}" >> .env # 设置站点名称
echo "WEBSITE_DESC={Your WebSite Description}" >> .env # 设置站点简介
echo "WEBSITE_FAVICON=favicon.ico" >> .env # 设置站点图标
echo "HOME_URL={Your Website URL:PORT}" >> .env # 设置站点地址
echo "PORT=2233" >> .env # 设置站点端口
echo "API_CACHE_TIME=24" # 设置API缓存时间，单位是小时
chmod +x MeowMusicServer_linux_{architecture} # 为发布文件增加权限
./MeowMusicServer_linux_{architecture} # 运行
```

对于API资源和直链讯息资源的设定，请查看Metadata文件设定示例: https://github.com/IntelligentlyEverything/MeowMusicServer/blob/master/music-uploads/metadata.json.example

## Windows
前往[发布](https://github.com/IntelligentlyEverything/MeowMusicServer/releases/latest)
下载符合你系统架构的发布文件
自行创建文件夹cache和music-uploads，查看[示例](https://github.com/IntelligentlyEverything/MeowMusicServer/blob/master/.env.example)创建配置
右键以管理员身份运行即可

对于API资源和直链讯息资源的设定，请查看Metadata文件设定示例: https://github.com/IntelligentlyEverything/MeowMusicServer/blob/master/music-uploads/metadata.json.example

# 通过源代码安装
请先配置好Golang运行环境

``` sh
git clone git@github.com:IntelligentlyEverything/MeowMusicServer.git
go mod tidy
echo "WEBSITE_NAME={Your_WebSite_Name}" >> .env # 设置站点名称
echo "WEBSITE_DESC={Your WebSite Description}" >> .env # 设置站点简介
echo "WEBSITE_FAVICON=favicon.ico" >> .env # 设置站点图标
echo "HOME_URL={Your Website URL:PORT}" >> .env # 设置站点地址
echo "PORT=2233" >> .env # 设置站点端口
echo "API_CACHE_TIME=24" # 设置API缓存时间，单位是小时
go run .
```

对于API资源和直链讯息资源的设定，请查看Metadata文件设定示例: https://github.com/IntelligentlyEverything/MeowMusicServer/blob/master/music-uploads/metadata.json.example