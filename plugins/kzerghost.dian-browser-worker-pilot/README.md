# 癫影每日大包解锁 0.4.13

本版恢复 0.4.5 的本地浏览器流程。插件通过 Muvyo 定时运行，配套的 dian-bridge 在你的 NAS 或服务器上登录网站、核对历史并补齐当天剩余额度。每天最多五包，不转存。

**「立即运行」会发起正式解锁，第一包就可能扣积分。** 本版只有一个每日任务，移除了 Browserless、单包测试和其他测试任务。

## 安装或更新

1. 已有部署先停用定时任务和独立的本地测试插件，等旧任务结束并核对待确认记录。备份原 Compose、`profiles` 和 `state`。
2. 按[执行端部署说明](https://github.com/kzerghost/muvyo-addons/blob/main/docs/DEPLOYMENT.md)部署 dian-bridge 0.4.13。升级时沿用原项目、端口、访问密码和数据挂载。选择与原项目一致的 [目录挂载版](https://raw.githubusercontent.com/kzerghost/muvyo-addons/main/deployment/dian-bridge-0.4.13/compose.yaml)或[命名卷版](https://raw.githubusercontent.com/kzerghost/muvyo-addons/main/deployment/dian-bridge-0.4.13/compose.named-volumes.yaml)重建容器。
3. 在 Muvyo 3.14.0 或以上版本刷新仓库，安装或更新「癫影每日大包解锁」。填写执行端地址 `http://NAS地址:8788/api/v1` 和 Compose 中的访问密码。端口按实际映射填写。
4. 选择邮箱或 Telegram 登录。后者需要在 Muvyo 登录 Telegram 并授权机器人。首次运行前检查登录方式、积分开关和定时设置，把单次执行时限设为 300 秒。
5. 刷新「解锁状态」核对执行端版本。只有插件与执行端均为 0.4.13、协议为 5 时才能启动任务。刷新状态本身不会提交解锁。

## 运行与核对

先手动运行一次「每日解锁五包」，确认结果后再开启自动运行。请与签到、转盘等积分活动错开。默认关闭「积分消耗后继续解锁」，检测到扣分或余额减少后停止当天剩余解锁。

登录会话有效时直接复用。遇到额外验证、账号不一致或提交结果不明时停止。失败后 Muvyo 每隔 1 小时最多重试 3 次，每次先核对旧任务与历史。可根据任务编号在 worker 容器日志中查找结果。

[完整插件使用说明](https://github.com/kzerghost/muvyo-addons/blob/main/docs/DIAN.md)
