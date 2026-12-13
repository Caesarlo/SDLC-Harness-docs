# SDLC Harness 文档

这是 [SDLC Harness](https://github.com/Caesarlo/sdlc-harness) 的双语用户文档仓库，面向使用该工具的开发者和编码 Agent 用户。站点使用 Mintlify 和 MDX，默认语言为英文，简体中文页面位于 `/zh/` 路径下。

[完整架构与流程图](zh/concepts/architecture.mdx) · [Architecture and workflow](concepts/architecture.mdx)

[多仓协作](zh/guides/multi-repository.mdx) · [Multi-repository collaboration](guides/multi-repository.mdx)

## 分级验证试点

[简体中文指南](zh/guides/progressive-verification.mdx) · [English guide](guides/progressive-verification.mdx)

试点页使用 0.4.0，提供迁移预览、定向测试、里程碑验收以及 Token 和耗时的对照口径。已发布版本的命令以对应版本的帮助信息为准。

## 匿名性能测试

同一份代码、相同的依赖、关闭证据复用。每组运行三次，定向验证的等待时间中位数减少了 **58.9 秒**。

| 测量项 | 原流程 | 新流程 | 降幅 |
| --- | ---: | ---: | ---: |
| 功能验证耗时中位数 | 70.95 秒 | 12.03 秒 | **83.0%** |
| 状态查询（`status` → `context`） | 17,208 Tokens | 478 Tokens | **97.2%** |
| 会话启动材料样本 | 205,870 Tokens | 5,597 Tokens | **97.3%** |

### 测试耗时明细

| 组内次序 | 原命令组合 | 定向验证 |
| --- | ---: | ---: |
| 第一次 | 94.38 秒 | 11.28 秒 |
| 第二次 | 70.95 秒 | 12.03 秒 |
| 第三次 | 32.84 秒 | 12.66 秒 |

每次定向验证覆盖 **6 个测试文件，50 项通过、1 项跳过**。计时从 CLI 启动到退出，不含依赖安装和手工验收。两列按各组的运行次序展示，未做配对实验。

**如何解读结果**

原流程在定向测试后继续执行项目级检查，三次均在全量测试开始前失败。83.0% 衡量的是本次获得局部反馈的等待时间降幅。完整验收仍需通过项目级检查，本次没有测得其成功耗时。

输入量用 `o200k_base` 统计。启动样本对比了完整读取历史和索引的旧流程与按需读取摘要和功能详情的新流程。单独查询 `context` 和 `feature show --with-refs` 合计 1,274 Tokens。实际费用还取决于读取范围、缓存和模型输出。

## 内容范围

- 快速接入、生成文件和 Agent onboarding。
- 功能生命周期、验证、证据、评审和完成门禁。
- Solo/Team 协作、claim、租约和 Git worktree。
- 需求追溯、环境检查、会话收尾、CI/GitHub 和反馈闭环。
- 全量命令、配置、`feature_list.json`、审核结论和故障排查参考。

页面导航配置在 `docs.json`。英文页面位于仓库根目录，对应的简体中文页面位于 `zh/`。命令、路径、JSON 字段和字面状态值保持原始技术形式。

## 本地预览

安装 Mintlify CLI 后在本目录运行：

```bash
mint dev
```

或使用 npx：

```bash
npx mint dev
```

## 编写规范

- 遵循根目录 `AGENTS.md` 的术语和内容边界。
- 每个 `.mdx` 页面包含 YAML frontmatter。
- 英文页面作为默认版本放在根目录，简体中文译文放在 `zh/` 的对应路径。
- 新增或修改页面时，保持英文和简体中文内容及导航结构同步。
- 示例优先使用可直接执行的 `npx @caesarlo/sdlc-harness@latest ...`。
- 明确区分 `verify`、`validate`、`feature complete` 和 `provider github check`。
- 只记录当前 CLI 和仓库模板已经支持的用户行为。
- 新增、重命名或移动页面时同步更新 `docs.json`。

## 发布

合并到文档仓库的发布分支后，由现有 Mintlify 站点配置构建和发布。根路径发布默认英文站点，`/zh/` 发布简体中文站点；发布前应确认两种语言的页面清单一致且链接有效。
