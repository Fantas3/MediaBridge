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
- **增量同步**：全量建立基线，手动增量真增量快速跳过未变化文件、只处理新增/变化，孤儿文件自动清理（大批失效有拦截保护，防误删）
- **定时减量**：定时只清理网盘已移除的失效 `.strm`，不生成新文件，单轮最长 55 分钟、超时停止；生成靠整理后局部扫描，定时/手动整理遇到减量先排队让步，减量结束后自动补跑不丢失
- **整理刮削（走 WebDAV，不共用光鸭登录）**：整理页填 WebDAV 挂载地址与账号后，监控目录、最终目录、分类目录都从 WebDAV 里选，列目录、改名、移动全走 WebDAV，不占用光鸭扫码登录的接口请求、减少封控风险，未登录光鸭也能整理；STRM 生成与播放仍走光鸭登录。转存后 TMDB 识别、标准规则重命名（剧名 (年份) {tmdb-编号} / Season 01 / S01E01）；已正确命名的文件夹也会顺手重命名清掉名字里藏着的零宽等不可见字符，再移动到分类目录，避免生成 STRM 时按名字找不到目录，分类先类型（动漫 / 纪录片 / 综艺等）再地区（华语 / 日韩 / 欧美），自动归档，未命中进最终目录；源目录整树一次列完，不逐层慢慢列
- **整理先识别预检**：识别后先查集号连续性，中间缺集整部直接移最终目录等处理，不逐集整理到一半才发现
- **整理联动生成**：连载剧整理完自动局部生成 STRM 入库；生成设置里勾了下载图片 / NFO / 字幕并保存后，整理后自动生成时同一部剧的附属文件一并下载落地，不用再手动增量/全量；完结剧集号连续即完整进分类（不因 TMDB 总集数更大误判）；中间缺集放最终目录等处理；后续新集正常整理补入已有剧文件夹
- **整理续跑**：失败/被中断的条目进续跑队列，下一轮先续完再整理新条目；容器更新/重启中断整理时启动后自动续跑，手动停止不自动续跑
- **同集去重**：只和分类目录里整理前已有的同集比高码率，源内两套同集不互相淘汰；输给分类目录已有的低码率直接放到最终目录待处理（不单独建回收站文件夹），胜出文件重命名统一格式并补齐画质标签
- **直链预热**：和 115 不同，115 风控宽松一些、签链快；光鸭云盘风控更严，现场签直链需要 1–3 秒，频繁签链还容易触发风控，所以要预热——后台只提前把市面新剧/热播/新入库最新 500 条的直链签好缓存并轮换（新热播进来顶掉旧的），不预热其余条目，慢节奏错峰签防封控；整理运行时预热暂停、整理结束自动恢复；缓存落盘，重启恢复未过期缓存，播放时直接命中、起播秒开，拖动顺畅；没预热到的冷门文件播放时现场签，稍等几秒；首页流动框只显示预热流动、逐条显示片名（签好一条流一行黄色「预热 · 片名 · 已签好」，全部签好也逐条流动），不显示播放流动，预热不写日志、不算播放次数
- **防风控串行节奏**：业务请求同一时刻只发一个、连接复用；整理走 WebDAV 时不套每集停顿；光鸭直连整理读请求间隔 700ms、写/移动间隔 8 秒、每集停顿 15 秒。目录列表缓存减少重复列目录，手动整理监控目录现列不吃旧空缓存。单条请求失败先换新连接快速重试，仍失败快速跳过进续跑队列继续下一条，连续 3 条网络/限流失败停轮；播放取直链走独立快速通道，起播与拖动不受影响
- **插件与日志**：可上传插件；日志中心保留最近 7 天历史、只有手动清空才清；整理运行中可手动停止，成功汇总绿勾显示、失败才红叉；扫描进度实时显示目录数与视频数，手机端不重叠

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
2. **整理**：先填 WebDAV 挂载地址与账号（整理走 WebDAV、不共用光鸭登录，防封控），再从 WebDAV 里选监控目录（转存落点）、最终目录（没命中分类时进这里，低码率落败也直接放这里待处理）、分类文件夹（最多 10 条，选好立即保存、除非手动删除一直保留），填 TMDB API Key，开「整理后自动生成 STRM」；生成设置里勾选下载图片 / NFO / 字幕并保存后，整理联动生成时会一并下载
3. **媒体服务器**：把 `/strm` 输出目录加为媒体库，扫描后即可播放

## 更新

```bash
docker compose pull && docker compose up -d --force-recreate
```

更新后刷新网页即可。

## 常见问题

**起播慢？** 新文件可能在冷存储，后台预热签好直链后恢复秒播。

**整理会触发风控吗？** 整理走 WebDAV 挂载，不共用光鸭扫码登录、不打光鸭整理接口，生成与播放才走光鸭；整理时预热暂停。播放起播与拖动不受影响。

**网盘删了本地还在？** 定时减量会自动清理失效 `.strm`；手动增量一次也会当场清理。

**追更新一集放哪？** 转存到监控目录，整理后自动进已有剧文件夹并生成 STRM。

**已重命名好的剧不生成 STRM？** 文件夹名里可能藏零宽等不可见字符，重新整理一次会重命名清干净再进分类并联动生成。

**最终目录被删了？** 下一轮整理会自动重建最终目录再整理，不会整轮跳过。

欢迎反馈问题与建议。
