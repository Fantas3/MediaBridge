# MediaBridge

<p align="center">
  <a href="https://hub.docker.com/r/lyricify/media-bridge"><img src="https://img.shields.io/docker/pulls/lyricify/media-bridge?style=for-the-badge&logo=docker&logoColor=white&label=DOCKER%20PULLS" alt="Docker Pulls"></a><br>
  <a href="https://hub.docker.com/r/lyricify/media-bridge"><img src="https://img.shields.io/badge/DOCKER%20IMAGE-LYRICIFY%2FMEDIA--BRIDGE-blue?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Image"></a><br>
  <img src="https://img.shields.io/badge/VERSION-1.0.0-8A63FF?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/ARCH-AMD64%20%7C%20ARM64-222222?style=for-the-badge" alt="Arch">
</p>

**光鸭云盘 → Emby / Jellyfin / Plex 的 STRM 播放网关，含重命名整理刮削。**

网盘里的电影电视剧不用下载到本地：MediaBridge 把网盘目录生成本地 `.strm` 文件，媒体服务器扫描入库后直链播放，本地只占几 KB。转存到监控目录的新剧会自动识别、重命名、分类归档，整理完自动生成 STRM 入库。

## 功能

- **STRM 生成**：网盘目录生成本地 `.strm`，媒体服务器直链播放，不占本地空间；可附带下载图片 / NFO / 字幕
- **增量同步**：全量建立基线，手动增量补新清旧，孤儿文件自动清理（大批失效有拦截保护，防误删）
- **定时减量**：定时只清理网盘已移除的失效 `.strm`，不生成新文件；生成靠整理后局部扫描
- **整理刮削**：监控目录转存后 TMDB 识别、标准规则重命名（剧名 (年份) / Season 01 / S01E01），按华语 / 日韩 / 欧美 / 动漫 / 纪录片 / 综艺等分类文件夹自动归档，未命中进最终目录
- **整理联动生成**：连载剧整理完自动局部生成 STRM 入库；完结剧集号连续即完整进分类；中间缺集放最终目录等处理；后续新集正常整理补入已有剧文件夹
- **同集去重**：同集多版本优先高码率，低码率移入回收站可恢复
- **直链预热**：和 115 不同，115 风控宽松一些、签链快；光鸭云盘风控更严，现场签直链需要 1–3 秒，频繁签链还容易触发风控，所以要预热——后台提前把直链签好缓存（新入库与热播优先），播放时直接命中、起播秒开，拖动顺畅；没预热到的冷门文件播放时现场签，稍等几秒
- **防风控节奏**：整理与同步放慢节流，请求失败等 3 分钟重试、最多 5 次停本轮；播放起播与拖动不受影响
- **插件与日志**：可上传插件，同步整理明细、最近播放可查；整理运行中可手动停止

## 部署

方式一：Docker Compose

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

```bash
docker compose up -d
```

方式二：docker run 单机命令（不用 Compose 时直接执行这一串）

```bash
docker run -d \
  --name mediabridge \
  --restart unless-stopped \
  -p 31025:31025 \
  -e TZ=Asia/Shanghai \
  -e DATA_DIR=/data \
  -e PORT=31025 \
  -v ./data:/data \
  -v ./strm:/strm \
  lyricify/media-bridge:1.0.0
```

更新时：`docker pull lyricify/media-bridge:1.0.0` 后删旧容器再执行上面命令（挂载目录不变，数据保留）。

启动后打开 `http://你的IP:31025`，首次设置管理员账号，扫码登录光鸭云盘。

## 配置

1. **源目录**：选择要生成 STRM 的网盘目录，填直链域名/IP 和本地输出目录，先全量生成一次建立基线，之后手动增量同步；定时减量填 cron 表达式自动清理失效
2. **整理**：填监控目录（转存落点）、最终目录（没命中分类时进这里）、TMDB API Key，选好分类文件夹（最多 10 条），开「整理后自动生成 STRM」
3. **媒体服务器**：把 `/strm` 输出目录加为媒体库，扫描后即可播放

## 更新

```bash
docker compose pull && docker compose up -d --force-recreate
```

更新后刷新网页即可。

## 常见问题

**起播慢？** 新文件可能在冷存储，后台预热签好直链后恢复秒播。

**整理会触发风控吗？** 整理与同步都放慢节流（每集停顿 30 秒、写请求间隔 15 秒），集数越多耗时越长；播放不受影响。

**网盘删了本地还在？** 定时减量会自动清理失效 `.strm`；手动增量一次也会当场清理。

**追更新一集放哪？** 转存到监控目录，整理后自动进已有剧文件夹并生成 STRM。

欢迎反馈问题与建议。
