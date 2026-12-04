# 哥廷根讲师团 · Göttingen Lecturer

一款以 1854 年哥廷根为背景的免费 AI 数学桌宠与网页 Agent。黎曼、高斯、狄利克雷、戴德金、韦伯五位讲师提供数学讲授、题目解答、教材阅读、桌宠陪伴和 SMTDL·GH 证明审校。

当前版本：**v9.0-free-r1**（2026-12-05）。

## v9.0-free 的核心变化

- **证明审校**：SMTDL 五维（S 语义 / M 数学 / T 可译性 / D 依存 / L 逻辑）+ GH 六步协议。
- **六步链**：S 接收 → T4 命题抽取 → T1 三栏词典 → T2 量词对齐 → D 依存分析 → L5 蕴含与判档。
- **42+1 操作标注**：以桌面中文工作稿为准，覆盖 S1–S7 / M1–M12 / T1–T7 / D1–D10 / L1–L7；每个证明审校篇章标注操作码、作用对象、前态→后态、证据与边界。
- **判支与复核**：`T-FAITHFUL / T-GAP-FOUND / BLOCKED`，配套四缺口、三检查列与三合一回读。
- **输出边界兜底**：`validateProofAuditOutput` 检查真伪终审、额外判支、T4 冒用与六组操作字段；首次不合规自动修订一次，仍不合规则拒绝作为合格审校交付。
- **载体中性**：Lean 不再是默认目标、必要条件或通过凭证。编译通过不等于命题层保真，也不等于数学正确。
- **完全免费**：无激活码、无首启激活窗、无周期联网复核；激活服务已退役。
- **凭据边界**：AI 功能仍使用用户自己的模型 API Key。软件激活限制与模型服务凭据是两条独立链路。

## 目录

| 路径 | 内容 |
|---|---|
| `riemann-lecturer/` | 网页主工程与 EdgeOne 部署源 |
| `gottingenlecturer/desktop/` | Electron 桌面权威源：托盘、独立桌宠、全局划词、每日任务等 |
| `electron-dist/build_pack.py` | Windows 桌面白名单打包脚本；排除激活文件、API 凭据与日志 |
| `tests/v9_regression.cjs` | SMTDL/GH、无门禁、三端同步与版本回归测试 |

## 本地运行与测试

网页主工程为静态站点，可用任意本地 HTTP 服务打开：

```bash
python -m http.server 8765 --directory riemann-lecturer
```

访问 `http://127.0.0.1:8765/index.html`。AI 功能需要在页面中配置 OpenAI 兼容的 BaseURL、模型和 API Key。

运行回归测试：

```bash
node tests/v9_regression.cjs
node --check riemann-lecturer/vendor/app.js
node --check gottingenlecturer/desktop/main.js
python -m py_compile electron-dist/build_pack.py
```

桌面包通过本地 Electron 运行时和 `electron-dist/build_pack.py` 生成；Release 提供打包后的 Windows 分发件，源码仓库不跟踪 Electron 二进制和用户运行状态。

## 线上版本

- 宣传域：https://gottingen-lecturer.com
- 应用域：https://riemann-lecturer-04390.app.workbuddy.host/

网页与桌面共享线上 Agent；桌面本地部分负责托盘、独立桌宠、全局划词和本地状态。

## 审计边界

SMTDL·GH 是结构主义/语言学审校，不作数学真伪证书。`T-FAITHFUL` 只表示明示边界内的命题层对齐；`T-GAP-FOUND` 表示发现具体翻译或蕴含缺口，不表示原命题为假；`BLOCKED` 表示证据不足。审校不编译、不做公理审计，也不逐行验证证明内部。

`openai/math` 是 GH 线语料与 Comparator 来源，不是 SMTDL 的官方制定者。历史 GH 归档、旧 SMPDL 附录和 H1–H43 案例保持冻结，不因现行口径升级而回写。

## 许可

原创代码、文字与原创素材按 `LICENSE.md` 所述的 CC BY-NC-SA 4.0 使用；第三方依赖保留各自许可。免费发布不等于放弃署名或许可边界。
