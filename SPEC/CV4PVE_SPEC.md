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

版本号与制品坐标（是否沿用上游的 `it.corsinvest.proxmoxve:cv4pve-api-java`）随需求 171 一起确定。确定之前改动只记在 `CHANGELOG.md` 的 `[Unreleased]` 下，`pom.xml` 的版本号保持上游的 `9.2.3`，不产出给 ProxmoxSDK 使用的 jar。
