- [English](#API-Docs)
- [简体中文](#API文档)

# API-Docs
API endpoint: HOME_URL/api

Return format: application/json

Request Method: HTTP GET

Request Example: HOME_URL/api?msg=SongName

Parameter list: 
|Parameter|Mandatory or not|Remarks|
|---|---|---|
|msg|yes|Song Title|
|num|no|Number filtering|

The serial number is unique, but it may not start from 1 or be consecutive.

Return example:
``` json
{
  "code": 0,
  "msg": "API Operation successful.",
  "data": [
    {
      "num": 1,
      "song": "",
      "singer": "",
      "album": "",
      "cover": "",
      "music_url": {
        "audition": "",
        "highquality": "",
        "hires": "",
        "lossless": "",
        "standard": "",
        "superquality": ""
      },
      "lyric": {
        "lrc": "",
        "mrc": "",
        "txt": ""
      }
    }
],
  "tips": "Provide by WebName",
  "ip": "127.0.0.1",
  "cache": "2025-09-05T16:53:15+08:00",
  "cache_updating": true
}
```

# API文档
接口地址：HOME_URL/api

返回格式：application/json

请求方式：HTTP GET

请求示例：HOME_URL/api?msg=歌曲名称

参数列表：
|参数|是否必填|备注|
|---|---|---|
|msg|是|歌曲名称|
|num|否|序号筛选|

序号唯一，但是序号不一定从1开始，也不一定连续。

返回示例：
``` json
{
  "code": 0,
  "msg": "API Operation successful.",
  "data": [
    {
      "num": 1,
      "song": "",
      "singer": "",
      "album": "",
      "cover": "",
      "music_url": {
        "audition": "",
        "highquality": "",
        "hires": "",
        "lossless": "",
        "standard": "",
        "superquality": ""
      },
      "lyric": {
        "lrc": "",
        "mrc": "",
        "txt": ""
      }
    }
],
  "tips": "Provide by WebName",
  "ip": "127.0.0.1",
  "cache": "2025-09-05T16:53:15+08:00",
  "cache_updating": true
}
```