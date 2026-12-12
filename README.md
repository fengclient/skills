# Experimental Skills

由 fengclient 维护的实验性 Agent Skills，采用 [Apache-2.0](LICENSE) 开源。每项 Skill 的目录可独立安装，接口与服务可用性仍可能变化。

| Skill | 用途 | 服务费用 | 状态 |
| --- | --- | --- | --- |
| [sku-verifier](sku-verifier/SKILL.md) | 预包装食品与饮料的精确 SKU 和事实核验，返回带来源的报告 | ¥0.99／核验任务 | 实验性，真实付款后的交付与履约回执仍待确认 |

## 安装 SKU Verifier

从 [Releases](https://github.com/fengclient/skills/releases) 下载独立 `sku-verifier-X.Y.Z.zip`，或将 `sku-verifier/` 整个目录复制到 Agent 的技能目录。在 WorkBuddy 中选择「技能 → 添加技能 → 上传技能」。不要只复制 SKILL.md。

需要 Node.js 20.19+。客户端无需 npm install，也不需要商户密钥或 DeepSeek API Key；支付宝官方买家组件按包内说明安装。使用示例：

> 使用 sku-verifier 核验东方树叶茉莉花茶 500ml。

客户端代码免费开源，云端核验按任务收费。Agent 必须先展示 ¥0.99 账单并取得用户确认。同一订单已保存报告可重复领取，不再次执行研究或扣费。付款购买检索与核验过程，不保证找到精确 SKU 或全部字段。付款后遇到异常，应恢复原订单，不新建订单重复付款。

## 仓库结构

各 Skill 直接放在根目录的同名文件夹中，每个文件夹都是独立安装单元。

```text
skills/
├── sku-verifier/
│   ├── SKILL.md
│   ├── VERSION
│   ├── LICENSE
│   ├── scripts/
│   ├── references/
│   └── examples/
├── scripts/                 # 仓库打包工具
├── tests/                   # 客户端与打包测试
├── README.md
└── LICENSE
```

## 开发和发布

```sh
node --test tests/sku-client.test.mjs
python3 -m unittest discover -s tests -p test_sku_release.py
python3 scripts/build-sku-release.py
```

每个 Skill 独立版本管理。SKU 版本见 `sku-verifier/VERSION`，发布标签为 `sku-verifier-vX.Y.Z`。ZIP 根目录包含 SKILL.md、客户端、引用文档、示例和许可证；发布附 SHA-256 摘要。

0.2.1 将客户端迁入此仓库并补充许可证，服务地址及付款协议保持不变。后端和部署配置单独维护，不进入本仓库或安装包。
