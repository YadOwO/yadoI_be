# 下次发布要做的事

<!-- 上线时要额外做的事（加环境变量、改 nginx、执行 SQL）一条一行写在这里，发布后会挪进 deploy/releases/ -->

- 新增内部只读接口 GET /internal/v1/users/{userId}/summary（注销前数据汇总），不需要新环境变量；要先于 yado_hub 发布。
- 部署流程改成先部署美国（43.153.106.134）、再部署广州（8.163.21.152）：上线前确认广州已重新启用为大陆服务（cn-* 域名，compose、/opt/yado/scripts/deploy-*.sh 和部署钥匙都就绪），否则广州那步会失败，Bark 报「部署失败（大陆）」。
