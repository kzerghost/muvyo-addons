# kzerghost 的 Muvyo 插件

Muvyo 第三方插件仓库，由 kzerghost 独立维护。当前发布 **癫影每日大包解锁 0.4.8** 和 **dian-bridge 0.4.8**。

**先将插件和执行端一起更新至 0.4.8。** 暂时关闭原每日计划，按[升级步骤](docs/DEPLOYMENT.md#升级与恢复)重建原项目，保留原密码、端口和存储。

- 默认使用本地 Selenium。选择 Browserless 时，服务地址预填 `https://production-sfo.browserless.io`，在插件「浏览器设置」单独填写 Token。网站登录可使用已登录的 Profile，或单独授权云端 Telegram 自动登录。
- 保存后手动运行「检查执行端能力」「测试连接」「测试登录」。账号核验后，只开启「每日解锁五包」自动运行。首包可能扣分。详见[设置与测试步骤](docs/DIAN.md#先做连接测试)。
- 单包测试可跳过。默认严格免费，不能确认时不提交。主动开启「按正式规则试一包」后才可接受扣分风险。执行端接受测试后当日不再自动补包。

## 安装插件

在 Muvyo「第三方插件 → 插件仓库」添加：

```text
https://github.com/kzerghost/muvyo-addons
```

刷新仓库后安装插件，并在安装窗口确认所需域名、执行端和 Telegram 机器人权限。

| 插件 | 作用 | 需要准备 |
| --- | --- | --- |
| 癫影每日大包解锁 | 每天自动解锁最多五个大包，显示当日进度，并使用 Muvyo 通知发送结果 | 自己的癫影账号及站点认可的解锁资格，配套 dian-bridge 执行端；选择 Telegram 登录时，还需在 Muvyo 登录 Telegram |

- [插件设置与使用说明](docs/DIAN.md)
- [dian-bridge 的作用、Compose 下载与部署步骤](docs/DEPLOYMENT.md)
- [版本记录](CHANGELOG.md)

## dian-bridge 是什么

配套执行端部署在你自己的 NAS 或服务器上。worker 接收插件的加密请求，核对身份、每日额度和历史，并保存防重复提交记录。browser 为本地模式提供按需启动的浏览器。

插件连接 worker 的地址，例如 `http://NAS地址:8788/api/v1`。远程模式仍需这个项目。worker 直接连接 Browserless，云服务能接触浏览器中的账号数据。仅在主动授权并需要登录时，才会交给云浏览器本次新申请的 Telegram 登录链接。

### 下载部署文件

**[下载配套 compose.yaml](https://raw.githubusercontent.com/kzerghost/muvyo-addons/main/deployment/dian-bridge-0.4.8/compose.yaml)** · [查看文件](deployment/dian-bridge-0.4.8/compose.yaml) · [升级已有部署](docs/DEPLOYMENT.md#升级与恢复)

下载后先创建 `profiles`、`state` 两个专用数据目录，在文件开头填写它们的绝对路径和 `DIAN_ACCESS_PASSWORD`，再用 NAS 的容器管理器或 Docker Compose 创建项目。默认路径是 `/volume1/docker/dian-bridge/data/profiles` 和 `/volume1/docker/dian-bridge/data/state`，可以改到自己的持久目录。文件内已包含运行所需的执行端程序，无需另行下载源码目录。

本地会话和任务记录保存在这两个可见目录中。删除项目或容器会保留目录。云端 Profile 由 Browserless 管理。备份、卸载和旧命名卷部署的处理见[数据管理说明](docs/DEPLOYMENT.md#登录资料和记录存在哪里)。

插件和执行端必须同为 **0.4.8（协议 5）**。已有命名卷部署请选择[命名卷版](deployment/dian-bridge-0.4.8/compose.named-volumes.yaml)。

## 使用范围与验证情况

任务使用本人账号和站点授予的资格，通过正常页面完成解锁；每天最多五包，不转存。遇到额外验证、身份不一致或无法确认的提交结果时停止。失败重试由 Muvyo 调度，每次先核对旧任务和网站历史。

本版面向 **Muvyo 3.14.0 及以上版本**。本地测试覆盖模拟站点、模拟云端登录与五包流程、QuickJS 加密通信和本机 Chromium 测试页。尚未用真实账号验证云连接、站点解锁或 NAS 通知。

## 仓库内容

- `index.json`、`index.json.sig`：插件仓库索引与索引签名。
- `plugins/`：加密并签名后的插件、权限清单和说明。
- `deployment/`：可直接下载的配套执行端 Compose 文件。
- `docs/`：安装、使用、升级与恢复说明。

发布目录不包含网站账号、访问密码、登录会话、作者私钥或明文插件入口代码。配套执行端程序随 Compose 分发。

仓库组织参考 [fnyys 的 Muvyo 插件仓库](https://github.com/fnyys6694-arch/muvyo-addon)，发布格式依据 [Muvyo 官方开发指南](https://github.com/thsrite/muvyo-addon-guide)。
