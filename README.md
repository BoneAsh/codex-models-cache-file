# codex-models-cache-file
cc-switch v3.16版本开始支持本地路由转发功能，但当～/.codex文件夹下没有models_cache.json文件时，会出现路由开启失败，且写入auth与config文件失败的问题
## usage
将models_cache.json放置到～/.codex文件夹下  
重启cc-switch， 再查看即可  

ps: 本文件也可以通过`codex debug models --bundled > ~/.codex/models_cache.json`生成
## warning
本文件取自互联网，请仔细鉴别文件安全性
