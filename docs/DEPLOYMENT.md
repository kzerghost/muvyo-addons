# dian-bridge 执行端部署

## 它负责什么

dian-bridge 是“癫影每日大包解锁”插件的配套浏览器执行端，需要部署在你自己的 NAS 或服务器上。

Muvyo 插件负责定时触发、交接登录信息、显示进度和返回通知内容；dian-bridge 负责浏览器运行、网站登录、解锁历史核对、每日额度和防重复提交。一次只处理一个任务，已确认成功的记录不会重复提交；不能确认结果时先查询历史。

执行端由两个容器组成：worker 对插件提供任务接口，browser 运行按需启动的浏览器。任务结束后会清理浏览器进程并请求回收空闲文件缓存。正常空闲时浏览器进程不会一直运行。

## 版本与准备

| 项目 | 当前配套版本或要求 |
| --- | --- |
| Muvyo 插件 | 癫影每日大包解锁 0.4.8 |
| Muvyo | 3.14.0 或以上 |
| dian-bridge | 0.4.8，协议 5，插件与执行端必须同版 |
| 默认部署文件 | 目录挂载版 r1，数据保存在自己填写的两个宿主机目录 |
| 运行环境 | 支持 Compose 的 Docker，或 NAS 的容器项目管理器；可以拉取文件中的 Node 与 Selenium Chromium 镜像 |
| 网络 | Muvyo 能访问执行端的映射端口；执行端能访问所选网站 |

**升级用户直接看[升级与恢复](#升级与恢复)。** 0.4.8 会先检查两端版本与功能，再启动任务。保留原挂载方式、端口和访问密码。


## 1. 下载 Compose 文件

**[下载 compose.yaml](https://raw.githubusercontent.com/kzerghost/muvyo-addons/main/deployment/dian-bridge-0.4.8/compose.yaml)**

也可以[打开仓库中的文件](../deployment/dian-bridge-0.4.8/compose.yaml)，点击 Raw 后保存。请保存为 `compose.yaml`，不要把下载到的网页 HTML 当作 YAML 导入。

Compose 已包含运行所需的程序，会创建 `dian-bridge` 项目及 worker、browser 两个容器。无需创建额外源码目录、config.json 或初始化容器。

## 2. 创建数据目录并设置路径、密码

在 NAS 的文件管理器中创建两个专用空目录，例如：

```text
/volume1/docker/dian-bridge/data/profiles
/volume1/docker/dian-bridge/data/state
```

`profiles` 保存浏览器登录会话，`state` 保存任务和防重复提交记录。它们是宿主机上的真实目录，可以在 File Station 中找到。路径可以自己选择，但必须是不同的绝对路径，仅供本项目使用；不要填写整个共享文件夹、其他应用的数据目录，或让两个项目共用同一目录。

打开下载的文件，修改开头的这两行，使其与自己创建的目录一致：

```yaml
x-dian-profiles-path: &dian-profiles-path "/volume1/docker/dian-bridge/data/profiles"
x-dian-state-path: &dian-state-path "/volume1/docker/dian-bridge/data/state"
```

如果使用以上示例路径，这两行可以直接保留。填的是 **NAS或服务器的本机路径**，不是浏览器下载路径或 Windows 的共享访问地址。文件要求目录预先存在；路径拼错或目录未创建时，Docker 会报挂载错误，请先核对目录。

两个服务启动时只处理自己挂载的根目录所有权和所有者读写执行权限，然后降为普通用户，并检查目录是否可写。不递归更改已有文件，不需要手动设置 `777`。这一步不会搬迁旧卷，也不会删除目录中的持久数据。

接着找到访问密码这一行：

```yaml
DIAN_ACCESS_PASSWORD: "CHANGE_ME_TO_RANDOM_32_CHARACTERS"
```

把占位值替换为自己生成的密码：**24–128位，仅使用字母、数字、下划线或短横线，首位为字母或数字；建议随机32位。** 保留引号。稍后在插件“执行端访问密码”中填写同一个值。

密码用于校验并加密插件与执行端之间的任务请求。它不是网站登录密码；网站邮箱、网站密码在插件设置中分别填写。

如果NAS的8788端口已占用，可将 worker 的端口映射改成例如：

```yaml
ports: ["8789:8788"]
```

此时插件连接宿主机8789端口，容器内端口仍是8788。

## 3. 在 NAS 或 Docker 中创建项目

### 群晖 Container Manager

1. 将修改好的 `compose.yaml` 放在准备保存项目文件的目录。
2. 打开 Container Manager → 项目 → 新增，选择该目录和已有 Compose 文件；不同 DSM 版本的导入入口名称可能略有差异。
3. 项目名使用 `dian-bridge`，创建并启动项目，等待镜像下载和两个服务健康检查完成。
4. 检查 worker、browser 两个容器均正常运行。首次拉取镜像可能需要较长时间。

### Docker Compose

在保存 `compose.yaml` 的目录执行：

```sh
docker compose -f compose.yaml up -d
docker compose -f compose.yaml ps
```

两种方式选择一种即可。浏览器服务只在项目内部提供接口，插件使用 worker 的映射端口。

## 4. 把地址填回插件

打开 Muvyo 中的插件设置，填写：

| 设置项 | 填写方法 |
| --- | --- |
| 执行端地址 | `http://NAS地址:8788/api/v1`，将“NAS地址”替换为 Muvyo 能访问的NAS或服务器地址 |
| 执行端访问密码 | 第2步写入 `DIAN_ACCESS_PASSWORD` 的同一个值 |

如果改用8789映射端口，地址对应为 `http://NAS地址:8789/api/v1`。必须保留末尾 `/api/v1`。填写的是从 **Muvyo 所在环境** 可以访问的地址；公网地址需按 Muvyo 要求使用HTTPS。

地址保存和联网限制由 Muvyo 检查。外部端口能够在你的电脑打开，不一定代表 Muvyo 容器也能访问；连接失败时先核对两者之间的网络和防火墙。

然后按[插件使用说明](DIAN.md)填写网站登录、300秒时限、每日执行时间与通知。

## Browserless 连接与网站登录

远程模式仍使用这套 Compose。执行端地址继续指向 NAS。插件「浏览器设置」中选择 Browserless，服务地址默认为 `https://production-sfo.browserless.io`，API Token 在单独的密钥框填写。请确认 worker 能通过 443 端口访问 [Browserless 共享节点](https://docs.browserless.io/overview/connection-urls)，网络允许 WebSocket 升级。

「测试连接」和网站任务都通过加密 RPC 将 Token 交给 worker。worker 使用 [Chromium WebSocket](https://docs.browserless.io/baas/connection-url-patterns) 连接云浏览器，认证参数只用于建连。请勿记录或分享完整连接 URL。Token 无需写入 Compose。测试连接也可能消耗云服务额度。

使用已登录的 [Browserless Profile](https://docs.browserless.io/baas/features/authenticated-profiles)，或在插件中单独授权云端 Telegram 自动登录。云服务可访问云浏览器中的网站数据，获授权时还可接触本次一次性登录链接。本地浏览器目录和网站密码不会上传。登录方式、授权和每日任务见[插件使用说明](DIAN.md#先做连接测试)。

## 登录资料和记录存在哪里

| 宿主机目录（默认值） | 内容 | 更新时如何处理 |
| --- | --- | --- |
| `/volume1/docker/dian-bridge/data/profiles` | 本地 Selenium 的会话、Cookie、网站存储和浏览器缓存。云端 Profile 由 Browserless 管理 | 保留 |
| `/volume1/docker/dian-bridge/data/state` | 任务结果、账号身份指纹、每日解锁与防重复提交记录 | 保留 |

如果修改了文件开头的路径，以自己填写的路径为准。默认目录挂载版不会创建 `dian-bridge_profiles`、`dian-bridge_state` 命名卷，也不把这两类数据留在容器可写层中。

**删除项目、删除容器、重新下载 Compose 或执行 `docker compose down`，都不会自动删除这两个宿主机目录。** 执行端目前没有按天清除历史任务记录或自动删除整个浏览器资料目录的功能，需要自己关注目录占用。任务结束后的进程退出和空闲内存回收，处理的是运行内存，不等于清除磁盘数据。

### 备份与卸载

- **备份**：等待任务结束，在插件中暂时关闭自动运行并停止执行端项目，再复制两个完整目录；妥善保存访问密码和原 Compose。备份可能含登录会话，应按账号资料保管。
- **恢复或重建**：恢复两个目录及其中的文件所有权、权限，在 Compose 中指向原路径，保留原访问密码后启动。启动程序不会递归修复备份中已有文件的所有权；出现权限错误时，应先核对恢复方式和原文件权限。
- **暂时停用**：关闭自动运行并停止项目，保留目录，后续可以继续使用。
- **彻底卸载**：先关闭插件自动运行、确认没有待核对的任务，再删除执行端项目。确实不再需要会话和记录时，最后自行删除这两个数据目录。不要通过清空 `state` 来重试结果未知的提交。

### 已有命名卷部署

旧版使用 Docker 命名卷，默认名称为 `dian-bridge_profiles`、`dian-bridge_state`，部分早期配置使用过自定义名称。删除旧容器通常仍会保留这些卷。

使用命名卷的用户可下载 [0.4.8 命名卷版](../deployment/dian-bridge-0.4.8/compose.named-volumes.yaml)，将原项目名、访问密码和两个卷的映射带入新文件。使用前请确认解析出的卷名与原部署一致。

**切换到默认目录挂载文件不会复制旧卷内容。** 需要保留登录和台账时，应停机备份并迁移两个卷的完整内容及所有权后再切换；完成核对前保留旧卷。打算彻底全新部署时，也要先确认旧任务结果，再单独清理属于旧项目且没有任何容器引用的卷。不要执行全局卷清理。

### 运行权限

默认目录挂载版以root进行挂载根目录的短暂初始化，然后将 worker 降为UID/GID `1000:1000`、browser 降为镜像自带的 `seluser`；业务进程会校验自己已降权且有效、保留 capabilities 均为空。初始化及负责信号转发的init仅保留目录所有权、切换用户/组和发送停止信号所需的能力，不挂载Docker接口。健康检查也会先降权。

worker 根文件系统只读；browser 需要可写运行环境。两个服务限制提权。Compose 默认启用 `BROWSER_NO_SANDBOX=true` 以兼容部分NAS内核；这会关闭 Chromium 自身沙箱，容器隔离仍保留。

## 升级与恢复

### 将已有执行端升级到 0.4.8

1. 等待当前任务结束，暂时关闭插件的每日自动运行，并保留一份原 Compose。
2. 下载与当前存储方式相同的 0.4.8 Compose。把原项目名、`DIAN_ACCESS_PASSWORD`、端口映射，以及原 `profiles` 和 `state` 路径或卷映射填入新文件。
3. 替换原项目的 Compose 并重建容器。群晖可在 Container Manager 中更新并重建原项目。命令行可在原项目目录执行 `docker compose -f compose.yaml up -d`。普通重启仍会运行旧容器内的程序。
4. 检查两个服务均健康。打开 `http://NAS地址:8788/health`，按实际端口查看 `version` 为 `0.4.8`、`protocol` 为 `5`。在 Muvyo 刷新仓库、更新插件，先保留每日计划关闭。原登录会话、任务和防重复记录会通过持久存储复用。完成手动测试后，再按需恢复原计划。

### 验证升级提示和日志

打开「解锁状态」并刷新，再手动运行「检查执行端能力」。应显示单包上限 1 次、严格免费、当日暂停。若只升级了插件，测试任务会提示升级执行端，不会调用原每日任务。

重建原项目后，再刷新「解锁状态」，核对当前执行端为 0.4.8。下一次任务完成后，可以在 worker 容器日志中查看 `dian_job_finished`。如果任务失败，任务结果和「解锁状态」会显示原因和错误码。已建立 worker 任务的失败可用同一个任务编号对照两处记录。刷新「解锁状态」后，也可以在 Muvyo 的插件日志中查看补记的失败。

### 恢复与故障记录

如需回退，先停止所有计划并确认没有结果待核对。回退执行端后 0.4.8 插件会因版本不符而停止任务。旧版本对暂停标记和单包记录的处理可能不同。请保留原数据和访问密码，在核对完成前不要恢复自动任务。

执行端 0.4.8 的每轮结果会写入 worker 容器日志。可在 Container Manager 里打开 `dian-bridge-worker-1` 的日志，或在原项目目录执行 `docker compose -f compose.yaml logs --tail=50 worker`，按插件显示的任务编号筛选。日志只记录诊断字段，包括错误码、阶段、可用的 HTTP 状态、提交状态和计数。连接或认证失败时，优先看 Muvyo 的任务结果，因为请求可能尚未建立 worker 任务。

宿主重试时会先查旧任务与网站历史，请保留 `state`。插件版本恢复与执行端独立，普通仓库安装不支持直接降级插件。

当前没有承诺一键自动回退。遇到问题可在仓库提交 Issue，并附版本、脱敏错误和发生时间。
