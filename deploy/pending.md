# 下次发布要做的事

<!-- 上线时要额外做的事（加环境变量、改 nginx、执行 SQL）一条一行写在这里，发布后会挪进 deploy/releases/ -->

- 新增内部只读接口 GET /internal/v1/users/{userId}/summary（注销前数据汇总），不需要新环境变量；要先于 yado_hub 发布。
- 部署流程改成先部署美国（43.153.106.134）、再部署广州（8.163.21.152）：上线前确认广州已重新启用为大陆服务（cn-* 域名，compose、/opt/yado/scripts/deploy-*.sh 和部署钥匙都就绪），否则广州那步会失败，Bark 报「部署失败（大陆）」。广州的 nginx 里，cn-* 的 yadoi-api 域名的 443 server 块要同样加上 `location ^~ /internal/ { deny all; }`（写法同 deploy/releases/2026-11-25.md 第 12 行），先 `nginx -t` 再 reload；验证时从外网对该域名 `curl -s -o /dev/null -w '%{http_code}' -X DELETE https://<cn-* 的 yadoi-api 域名>/internal/v1/users/x` 要返回 403。广州的 yadoi-be .env 是否需要 `INTERNAL_MACHINE_TOKENS`，按 yado_hub 是否调用广州这一台来定：不调用就留空，留空时内部接口一律 401。
