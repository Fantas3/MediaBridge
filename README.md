# MediaBridge

[![Docker Pulls](https://img.shields.io/docker/pulls/lyricify/media-bridge)](https://hub.docker.com/r/lyricify/media-bridge)
[![Docker Image Version](https://img.shields.io/docker/v/lyricify/media-bridge?label=version)](https://hub.docker.com/r/lyricify/media-bridge)

光鸭云盘 → Emby / Jellyfin / Plex 的 STRM 播放网关，含重命名整理刮削。

## 功能

- **STRM 生成**：网盘目录生成本地 `.strm`，媒体服务器直链播放，不占本地空间
- **增量同步**：全量基线、定时增量、孤儿文件自动清理
- **整理刮削**：监控目录转存后 TMDB 识别、标准规则重命名、分类归档到华语/日韩/欧美/动漫/纪录片/综艺等文件夹
- **整理联动生成**：连载剧整理完自动局部生成 STRM 入库；完结剧齐集才进分类；中间缺集放最终目录；补集只补缺的集
- **直链预热**：后台预签直链，起播秒开
- **防风控节奏**：整理与同步放慢节流，播放起播与拖动不受影响
- **同名去重**：同集多版本优先高码率，低码率移入回收站
- **插件与日志**：可上传插件，同步整理明细可查

## 部署

```yaml
services:
  mediabridge:
    image: lyricify/media-bridge:latest
    container_name: mediabridge
    restart: unless-stopped
    ports:
      - "31025:31025"
    environment:
      - TZ=Asia/Shanghai
      - DATA_DIR=/data
      - PORT=31025
    volumes:
      - ./data:/data
      - ./strm:/strm
```

启动后打开 `http://你的IP:31025`，扫码登录光鸭云盘，选择源目录，先全量生成一次建立基线，之后增量和定时增量自动同步。媒体服务器把 `/strm` 目录加为媒体库即可。

## 更新

```bash
docker compose pull && docker compose up -d --force-recreate
```

更新后刷新网页，右下角核对 build 号。

## 常见问题

**起播慢？** 新文件可能在冷存储，后台预热签好直链后恢复秒播。

**整理会触发风控吗？** 整理与同步都放慢节流，80 集约 15 分钟；播放不受影响。

**网盘删了本地还在？** 手动增量一次，遍历完整就当场清理失效 .strm 和空目录。

**追更新一集放哪？** 转存到监控目录，整理后自动进已有剧文件夹。

欢迎反馈问题与建议。
