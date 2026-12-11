# 历史线索与内容模板

观察日期：2026-10-16。来自当日上游提交、远端 tags、Release PR、公开 Releases 和 PyPI；未逐次核验所有历史 Actions。使用时刷新配置、版本和状态。

## 历史观察

- 较早版本有直接修改版本号的提交；近期通常用 release 分支和 PR 合入 main，命名大小写并不完全固定。
- v1.5.3 Release PR 主要修改版本和双语 README；v1.5.4、v1.5.5、v1.6.0 还包含回归修复、依赖或测试调整。
- v1.5.3 Release PR 合并提交为 `e95f9979`，tag 指向后续提交 `85e2e8e`；Release PR 合并点不自动等于发布点。
- 当日远端 v1.5.4、v1.5.5、v1.6.0 分别指向 `7061da6a`、`0e40a865`、`cc914ee4`。
- 2024-11-07 提交 `d2e92f93` / PR #465 引入 Release 发布事件触发 PyPI 和 Docker。
- 当日 PyPI 工作流使用 Python 3.10、Hatch、wheel 安装/导入/CLI 冒烟，版本从 `__init__.py` 动态读取。
- Docker 发布 `datajuicer/data-juicer:vX.Y.Z` 和 `latest`；文档响应 main/tag push；OSS 独立同步 `latest`，定时为北京时间周二 00:00。
- 全量回归支持手动触发，定时为北京时间周五 07:00。已存在独立 ElasticJuicer pytest 步骤，不能仅凭 unittest discovery 否定其 CI 接入。
- 公告、PR 合并、Release、PyPI 上传日期可能不同，不能相互代替。

## v1.6.1 观察（2026-10-19）

- Release PR #1101，tag `v1.6.1` 指向其合并提交 `abb9e498`。全量回归 [run 38873038803](https://github.com/datajuicer/data-juicer/actions/runs/38873038803)：standalone 2878 tests（skipped 70），Ray 172 tests（skipped 16），ElasticJuicer pytest 143 passed，耗时约 3 小时 23 分。Release 触发的 PyPI 发布一次成功。
- v1.6.0 的 PyPI 自动发布因 Twine 不支持 `Metadata-Version: 2.5` 失败，之后从 `release/publish-v1.6.0`（`27bb553d`）手动补发；#1069 将发布 action 升到 `v1.14.2` 修复。
- 已知问题（v1.6.4 起已修复）：PyPI 1.5.3–1.6.1 的 sdist 缺 `data_juicer/ops/deduplicator/tokenize.pyx`、`minhash.cpp`（由 #851 引入，最早可追溯到 v1.4.5），从 sdist 构建 wheel 会在 `hatch_build.py` 失败；wheel 由源码树构建，不受影响。#1225 补齐了 sdist 源文件，并把发布流程改为 sdist → cibuildwheel 构建 cp310–cp313 原生 wheel，另建纯 Python fallback wheel，上传前校验三类产物。
- OSS 每周定时同步在 2026-09-28、10-05、10-12 连续被取消。
- v1.5.5、v1.6.0、v1.6.1、v1.6.4 的 Release 只附纯 wheel；v1.6.4 起 PyPI 另有原生 wheel，但不附到 Release。
- v1.6.1 Release Notes 维护者预写 draft 约 1200 词，补齐后精简为约 720 词，经用户认可。

## v1.6.2–v1.6.4 观察（2026-12-10）

- v1.6.4：Release PR #1380 squash 合并为 `2f21b2fa02`，tag `v1.6.4` 指向该提交。全量回归 [run 48455333676](https://github.com/datajuicer/data-juicer/actions/runs/48455333676) 在 `b8c2952040` 上通过（`unittest-single`、`unittest-dist`）。
- 统计口径实例：候选提交时算得 74 PRs、16 位作者、260 files、+12,736/−856；Publish 后按 tag 重算为 75 PRs、16 位作者、263 files、+12,766/−884，据此更新了线上 body。
- 本轮 75 个 PR 中 commit 作者多于 PR author 的只有 4 个：#1218、#1223、#1224（EvanDuuu + Qirui-jiao）与 #1211（EvanDuuu + Dludora + cmgzn）。Qirui-jiao、Dludora 为 org member 兼 collaborator，markyyds 为 collaborator（非 org member），均属内部；markyyds 在本轮范围内不是任何 PR 的 author、commit 作者或 reviewer。
- PyPI 产物 6 个：cp310–cp313 的 `manylinux_2_24/2_28_x86_64` 原生 wheel（各含 `minhash`、`tokenize` 两个 `.so`，`Root-Is-Purelib: false`，auditwheel 附带 `libgomp`）、`py3-none-any` 纯 wheel（521 条目、无 `.so`）与 sdist。原生 wheel 条目数多于纯 wheel 的部分主要是 zip 目录项与 `py_data_juicer.libs/`。
- Docker 发布 attempt 1 失败于 Dockerfile 安装 `recognize-anything` 一步：清华镜像拉取 `torch==2.15.0`（约 1 GB）connect timeout，此前同层其他大包已下载约 44 分钟。原样重跑失败 job 后 attempt 2 成功，07:45→16:55 UTC 共 9h10m，其中 `pushing layers` 约 6.8 小时，`v1.6.4` 与 `latest` 同为 `sha256:760e23ad6af5…`。
- 文档 Pages 部署成功，站点版本列表出现 1.6.4。
- 发版分支带入两个用户可见修复：上游 cryptography 44+ 删除 `Fernet._signing_key`/`_encryption_key`，`decrypt_after_reading` 直接报错（改为把原始 Base64 key 传给子进程）；PDF/DOCX 抽取出的 .txt 被后续解密循环二次解密触发 InvalidToken。

## 用户指定的执行约定

- 全量回归应在分支推送后，在 GitHub 手动触发；不要尝试用本地资源跑全量。
- 全量回归通常需要约 3 小时。此耗时来自用户的操作经验，是排期估计，不是完成时限或已验证的性能保证。
- 选择承载候选 SHA 的仓库和分支，确认 workflow run 的 SHA；如需重跑，先推送修复再触发。远端不可用时报告阻塞，不以本地全量替代。

## 凭据与推送惯例

- gh 当前账号可能无写权限：调用统一加 `GH_TOKEN=$(gh auth token --user <有写权限的账号>)`，不打印 token，不改全局 gh 配置。
- git push 用 per-command credential helper（`git -c credential.helper= -c 'credential.https://github.com.helper=…' push`），不写入全局配置。
- 推送与 API 调用间歇失败（TLS reset、connection timed out、empty reply、代理拒绝）时原样重试；push 可加 `-c http.version=HTTP/1.1 -c http.lowSpeedLimit=1 -c http.lowSpeedTime=30`。
- 本机可能访问不到 `hub.docker.com`；镜像验收改用构建日志中的 manifest 推送记录与 digest。

## 公告与 README 内容惯例

- News 描述要短、语言平实：发版摘要一行，展开条目通常保持 3 条，更早的归档到 `docs/news.md`、`docs/news_zh.md`。
- 模型或关联项目发布除 News 外，生态位放在 README 的 `Extensions`/`扩展` 列表（字母序，形如 `**[name](repo)** — 一句话说明`），不长期占用 README 顶部引言块。
- 顶部引言块与徽章链接失效时先核实再删；用户提供的文案与链接按原文使用，其中缺失的既有链接要补齐。

## 证据入口

- [v1.5.0 PR #918](https://github.com/datajuicer/data-juicer/pull/918)
- [v1.5.2 PR #987](https://github.com/datajuicer/data-juicer/pull/987)
- [v1.5.3 PR #995](https://github.com/datajuicer/data-juicer/pull/995)
- [v1.5.4 PR #1010](https://github.com/datajuicer/data-juicer/pull/1010)
- [v1.5.5 PR #1037](https://github.com/datajuicer/data-juicer/pull/1037)
- [v1.6.0 PR #1068](https://github.com/datajuicer/data-juicer/pull/1068)
- [v1.6.1 PR #1101](https://github.com/datajuicer/data-juicer/pull/1101)
- [v1.6.4 PR #1380](https://github.com/datajuicer/data-juicer/pull/1380)
- [v1.6.4 Release](https://github.com/datajuicer/data-juicer/releases/tag/v1.6.4)
- [发布列表](https://github.com/datajuicer/data-juicer/releases)
- [v1.6.0 Release](https://github.com/datajuicer/data-juicer/releases/tag/v1.6.0)
- [PyPI 元数据](https://pypi.org/pypi/py-data-juicer/json)
- [工作流目录](https://github.com/datajuicer/data-juicer/tree/main/.github/workflows)

PR 描述可能保留“草稿”“回归未完成”等历史措辞。当前合并和测试结论应查结构化状态、实际运行，而非仅看描述。

## Release PR 框架

按实际工作改写，不保留未验证断言：

```text
Release/vX.Y.Z

将版本从 OLD 更新为 NEW，并更新双语发布摘要。
发布范围：上一正式 tag → 候选 SHA
主要变化：用户可见行为及对应 PR。
收尾修复：本 PR 新增修复及原因。
兼容性与安装限制：本次实际存在的项目。

验证：
- 本地：命令、结果、覆盖范围。
- 远端：运行链接、对应 SHA、测试数、跳过和失败。
- 包验证：wheel/sdist、安装路径、版本、CLI、最小 recipe。
- 未完成项：实际阻塞或未验证内容。
```

## Release Notes 框架

采用与当前发布页一致的语言；省略空栏目。条目说明用户效果并关联 PR，不直接堆积提交标题。

```text
Release vX.Y.Z: 两到四个主要亮点

Major Updates
Enhancements
New OPs
Fixed Bugs
Acknowledgements
New Contributors

Full Changelog: https://github.com/datajuicer/data-juicer/compare/vOLD...vNEW
```

如加入 Stats、Code diff，先确定 PR/贡献者去重与比较口径，再计算。单独发布的模型、论文或关联仓库应说明与本包版本的关系。
