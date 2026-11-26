# 维护者接手与HomeCore协议

先读根README、样式规范和交互回归说明，再按本文定位服务端与外部适配。当前Git主分支可能比本机长期运行副本更新；在独立工作树验证新版本，不能将旧工作区的差异直接覆盖到远端。

## 1. 架构和数据

| 模块 | 责任 |
|---|---|
| `web/server.mjs` | HTTP接口、QQ资料查询、SOAP控制、房间协调、歌单导入及状态汇总 |
| `web/sonos-discovery.mjs` | SSDP与拓扑、设备恢复、分组协调 |
| `web/queue-safety.mjs` | 队列指纹、过期项校验和无错误曲目操作 |
| `web/qq-session.mjs` | QQ网页会话、扫码、账号切换、私有持久化 |
| `web/play-history.mjs` / `data-dir.mjs` | 按账号最近播放与私有存储位置 |
| `web/public/app.js` | 页面交互、房间/请求代次、状态与操作同步 |
| `transport-sync.mjs` | 预期播放状态和当前操作追踪 |
| `playlist-cache.mjs` / `library-navigation.mjs` | 账号/歌单缓存、查询与浏览位置恢复 |
| `dialog-interactions.mjs` | 弹框外部关闭、编辑与手势约束 |
| `web/style-assets.mjs` / `public/styles/` | 受控样式清单、拼接与组件样式 |
| `web/scripts/verify-ui.cjs` | 虚构数据HTTP服务和浏览器交互验证 |

服务使用Node内置模块；Playwright仅用于可选浏览器验证。数据位于SONOS_DATA_DIR，默认web目录。`.qq-session.json`含Cookie，`.play-history.json`含个人播放记录，均不提交。浏览器localStorage另有按账号/歌单隔离的缓存，不等同服务端凭据或音频离线存储。

## 2. HomeCore稳定接口

HomeCore只连接显式配置的本机HTTP地址，不从本项目读取QQCookie。它使用：

| 接口 | 适配用途 | 需要保留的语义 |
|---|---|---|
| `GET /api/rooms` | 房间和设备选择 | 稳定房间ID、名称、组与可控成员，不能仅凭显示名猜目标 |
| `GET /api/status?room=ID` | 播放与音量读回 | 返回目标房间、当前状态及音量；旧房间响应不能当新房间成功 |
| `POST /api/control?room=ID` | 播放、暂停、上一首/下一首、音量 | 本机白名单action/value，实际音箱结果和未知结果应区分 |

HomeCore的相对音量先读取目标房间再计算，不能因为别的房间变化写错对象。播放控制跟随Sonos分组协调器；音量可能针对具体房间，不能统一发到任意发现的IP。

更广的网页API包含歌单、搜索、队列、分组、定时、历史和登录；HomeCore没有获得任意接口调用权限。修改核心rooms/status/control字段需同步HomeCore的test_local_tools、test_relative_volume和test_home_services相关适配验证。

## 3. 后台服务与权限

通用部署模板label为com.sonos-web；HomeCore服务控制固定管理com.knight.sonos-web，并验证当前用户所有的plist。要启用HomeCore启停，由操作人生成匹配的本机LaunchAgent，核对Node绝对路径、server.mjs、工作目录、HOST/PORT及数据目录。不要同时加载两个label占用同一端口。

停止Web服务不等于暂停音箱播放。重启前等后台歌单导入结束，避免半途断开队列任务。源码推送不会自动重启本机进程；不要用读取新文件的静态页面推断服务端已换版本。

服务无用户认证，只用于可信局域网，不直接暴露公网。仅本机需要时设置HOST=127.0.0.1。Cookie手工导入限制localhost，扫码按代码检查局域网来源；网页QQ账号与Sonos App里的QQ播放账号相互独立，网页切换不修改设备会员/版权权限。

## 4. 必须保持的并发约束

- 房间代次、账号、歌单和菜单操作代次在成功、失败及finally都检查，迟到请求不能更新新目标或解锁新操作。
- 状态轮询单飞复用，控制后新操作能使旧轮询失效；命令回执与真实音箱状态确认不是一回事。
- 写请求超时可能已经执行，不自动重复；失败提示应说明先查状态。
- 队列修改使用显示时的曲目指纹与位置校验，过期后要求刷新，不按旧位置操作另一首。
- 从电台等来源切回队列，需要先设置协调器队列URI再Seek/Play；当前已是正确队列时不要重置。
- 会话并发保存串行完成完整JSON和0600权限，不能多个异步写共用临时文件互相覆盖。
- 状态缺少封面或歌曲资料时异步补齐，不能等待完整QQ歌单拖住音箱状态查询。
- 编辑分钟/时间、软键盘变化、内部拖出和取消手势不能误关闭面板。音量只从滑块开始拖动，并保留向上限幅。

详细失败机制与对应测试见[交互回归](interaction-regressions.md)，样式顺序、专用伪元素和手势组合选择器见[样式规范](design-system.md)。

## 5. 验证与故障定位

```sh
cd web
node --test
```

默认测试不控制真实音箱。样式资源测试会在回环地址启动临时HTTP，受限沙箱需允许该监听；node动态库不能加载应先修复解释器，不调整音箱逻辑。

server-behavior测试覆盖队列激活、重用、切换账号后的旧任务阻止、会话并发与元信息异步加载；ui-behavior覆盖房间/操作乱序、音量、定时、搜索、弹框和故障恢复；style-assets验证组件清单和实际HTTP资源；discovery和queue-safety覆盖设备与队列身份。可选 `npm run test:ui` 使用模拟接口和独立临时截图，不连接生产设备，浏览器依赖按README配置。

排错依次区分HTTP服务、房间发现、协调器、音箱播放账号权限、资料查询和浏览器显示。GET根路径200只证明页面可用，rooms返回也不证明特定曲目可播放。已有状态过时必须注明，不能在断线时无限外推进度或反复弹同一错误。

IPv4 SSDP需要UDP1900多播与响应单播，控制需要TCP1400；网络分段或容器桥接失败不等于设备损坏。Linux主机网络与macOS本机部署边界不同。真实iPhone Safari输入、跨音箱并发和第三方QQ接口仍需独立验收。

## 6. 更新与回滚

先核对当前commit、Git状态和后台导入。保存受限的数据目录备份与旧源码，基于远端最新提交在隔离工作树测试；未提交旧副本先保留，不能reset或强推。部署时保持数据目录与端口不变，重启后核对新进程与接口，再验证目标设备。

源码、测试、模板和脱敏文档提交Git；会话、播放记录、实际plist、截图中的真实账号和本机路径不发布。回滚不拿旧会话/播放历史覆盖新的记录。所有NAS终端与容器操作由操作人执行。
