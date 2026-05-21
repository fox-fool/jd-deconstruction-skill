# JD Deconstruction Skill

> 把招聘 JD 从 HR 语言翻译成业务现场语言，输出真实岗位画像、简历优化建议和面试表达。

**版本**: v1.0  
**验证案例**: 3 个（泡泡玛特销售 MT / 好丽友储备营业所长 / 千问 AI 眼镜天猫运营）

---

## 快速开始

### 方式一：复制 System Prompt 给 AI Agent 使用

1. 打开 `prompt/system-prompt.md`
2. 全选复制
3. 粘贴到你的 AI 工具（ChatGPT GPTs / Claude Project / Coze / Dify / DeepSeek 等）的 System Prompt 或 Instructions 栏
4. 按 `templates/input-template.md` 的格式输入 JD 和经历
5. 获取结构化拆解结果

### 方式二：按模板自己拆解

1. 打开 `templates/input-template.md`，填入你的 JD 和经历
2. 对照 `guides/how-to-use.md` 的 8 步流程手动拆解
3. 参考 `examples/` 下的 3 个真实案例理解拆解深度

---

## 项目结构

```
jd-deconstruction-skill/
├── README.md                    # 本文件
├── prompt/
│   └── system-prompt.md         # 核心 System Prompt（给 AI Agent 使用）
├── templates/
│   └── input-template.md        # 用户输入模板
├── guides/
│   └── how-to-use.md            # 完整使用指南（8 步详解）
├── examples/
│   ├── bubble-mart-sales-mt.md      # 案例 1：泡泡玛特销售 MT
│   ├── orion-reserve-manager.md     # 案例 2：好丽友储备营业所长
│   └── qw-ai-glasses-operator.md    # 案例 3：千问 AI 眼镜天猫运营
└── CHANGELOG.md                 # 版本记录
```

---

## Skill 核心公式

```
公司/品类背景
→ 业务阶段
→ 岗位存在的原因
→ JD 关键词
→ 真实业务问题（业务矛盾）
→ 岗位核心考点
→ 简历/面试表达
```

**反常识原则**：
- 不要只解释 JD 字面意思
- 不要平均拆每一句
- 不要泛泛说"沟通能力强、学习能力强、抗压能力强"
- 必须把 HR 语言翻译成业务现场语言
- 必须判断岗位背后的业务矛盾
- 必须说明这个岗位真正想要什么人
- 必须把分析结果转化为简历和面试可用表达

---

## 适用岗位类型

目前已验证可拆解的岗位类型：

- [x] 销售 / 渠道 / 经销商管理
- [x] 电商运营 / 新品类运营
- [x] 管培生 / 储备管理岗
- [ ] 市场营销（待补充案例）
- [ ] 产品经理（待补充案例）
- [ ] 用户/社群运营（待补充案例）
- [ ] 供应链/采购（待补充案例）
- [ ] 技术/研发（待补充案例）

欢迎提交 PR 补充新案例。

---

## 贡献指南

如果你想扩展这个 Skill，可以：

1. **补充新案例**：在 `examples/` 下新增一个 `.md` 文件，按现有案例格式填写
2. **扩展岗位类型**：在 README 的适用岗位类型中勾选并添加说明
3. **优化 Prompt**：在 `prompt/system-prompt.md` 中调整推理逻辑
4. **翻译版本**：提供英文或其他语言版本

---

## 许可证

MIT
