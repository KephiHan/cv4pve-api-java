# cv4pve-api-java（KephiHan fork）说明

本仓库是 [Corsinvest/cv4pve-api-java](https://github.com/Corsinvest/cv4pve-api-java) 的公开 fork，供 ProxmoxSDK 的多版本 PVE 兼容版本使用（FreeMyKvm 需求 171）。这里只放上游没有、ProxmoxSDK 又必需的改动，其余与上游保持一致，以便跟随上游升级。

## 上游基线

| 项 | 值 |
|---|---|
| 上游 | `Corsinvest/cv4pve-api-java`，许可证 MIT |
| 基线 | `master` 的 `940513d`；`src/` 与 `pom.xml` 与上游 tag `v9.2.3` 相同 |
| Java | 17 |
| 消费方 | ProxmoxSDK 新版本（需求 171） |

旧 fork `KephiHan/cv4pve-api-java-7.4.0-dbyoem`（基于上游 7.4.0，GPL-3.0-only）继续服务 ProxmoxSDK `7.4.0-dby-3.x`，与本仓库没有代码继承关系。

## 与上游的差异

| # | 差异 | 原因 |
|---|---|---|
| 1 | `PveClientBase` 新增 `getTicketPVEAuthCookie()`、`getTicketCSRFPreventionToken()`、`setTicket(ticket, csrfPreventionToken)`，测试在 `LoginTest` | FreeMyKvm 把登录票据缓存在 Redis，多个客户端实例共用，免得每次调用都登录。上游的票据字段是私有的，没有读取和设置的方法 |
| 2 | 请求路径按 URI 规则编码（`PveClientBase.encodePath`），测试在 `RequestTest` | 上游用 `URI.create` 拼接原样的路径。移动磁盘任务的 UPID 含 `>`（`qmmove:8171-virtio1>8172-virtio1`），卷名可能含空格或非 ASCII 字符，都会在发出请求前抛 `IllegalArgumentException`，这类任务的状态读不到。2026-12-07 需求 171 在 PVE 9.2 真机上发现 |

`setTicket` 要求两个值同时给出，或同时为 null（结束会话）。上游只在 CSRF 令牌不为空时才发送票据，只给一个会让请求以未登录身份发出，所以这种情况直接抛 `IllegalArgumentException`。

## 同步上游

```
git fetch upstream --tags
git checkout master
git merge --ff-only upstream/master
git push origin master
```

功能分支并入新的 `master` 后重跑 `mvn test`（默认排除标记为 `live` 的真机测试）。

## 版本与发布

- 制品坐标：`net.dabaiyun:cv4pve-api-java`（2026-12-07 随需求 171 确定）。groupId 与上游不同：上游在 Maven Central 发布 `it.corsinvest.proxmoxve:cv4pve-api-java`，同一坐标会与上游制品混淆。
- 版本号：上游版本加一段 fork 修订号，如 `9.2.3.1`。跟上游升级时前三段随上游，修订号从 1 重新计；只改 fork 自身时修订号加 1。
- 发布：随需求 171 收尾时合并到 `master`、打 tag `v9.2.3.1`、建 GitHub Release；在那之前 `CHANGELOG.md` 的条目留在 `[Unreleased]` 下。开发期间 ProxmoxSDK 用的 jar 只从已提交的功能分支构建。
