# 癫影每日大包解锁 0.4.8

插件按北京时间统计当天已有记录，使用本人账号和站点授予的资格补齐至多五包。每次提交后核对历史、扣分和余额，不转存资源。

## 从旧版更新

先暂停每日计划，按[执行端部署说明](https://github.com/kzerghost/muvyo-addons/blob/main/docs/DEPLOYMENT.md#升级与恢复)用同一种挂载方式的 **dian-bridge 0.4.8** 重建原项目。保留原密码、端口、`profiles` 和 `state`。在 Muvyo 刷新仓库，将插件也更新到 **0.4.8**。

执行端地址仍填 `http://NAS地址:8788/api/v1`，执行端访问密码与 Compose 一致。建议将单次执行时限设为 300 秒。

## 选择浏览器

- **本地 Selenium** 默认复用 NAS 登录会话。会话失效后使用邮箱密码或本地 Telegram 登录。
- **Browserless 远程浏览器** 使用 `https://production-sfo.browserless.io`。在插件「浏览器设置 → Browserless Token」填写 API Token。云服务会按套餐计费，并能访问云浏览器内的站点数据。

使用远程模式时，还需选择网站登录方式。

1. **Profile**。在 Browserless 中用本人账号登录对应网站并保存 Profile，填写其名称。第一次使用请运行「测试登录」核验账号。
2. **云端 Telegram**。先在 Muvyo 登录 Telegram，允许插件使用 `madowchat_bot`。单独开启「授权云端 Telegram 自动登录」后，若云会话未登录，插件才可为本次任务申请新链接并交给云浏览器。Browserless 能接触此链接。该授权默认关闭，独立于本地 Telegram 设置。

## 启用自动解锁

保存后依次手动运行「检查执行端能力」「测试连接」「测试登录」。使用已登录的 Profile 或本地会话时可再运行「只读检查」。只使用云端 Telegram 时跳过只读检查。

**只给「每日解锁五包」打开自动运行**，与签到、转盘错开。首包可能扣分，默认检测到扣分或余额减少即停。遇到真人验证或提交结果不明也会停止。请看「解锁状态」里的实际新增数和原因。

「测试解锁一个大包」可跳过。默认严格免费，网站未保证零扣分时不提交。只有主动开启「按正式规则试一包（可能扣分）」才允许按正式规则试一次。执行端接受单包测试后，今天不再自动补包。

[完整设置、费用说明与故障排查](https://github.com/kzerghost/muvyo-addons/blob/main/docs/DIAN.md)
