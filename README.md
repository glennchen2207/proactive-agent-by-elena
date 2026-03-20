# Proactive Agent (Modified by Elena)

這是從 [halthelobster/proactive-agent](https://clawhub.ai/skills/proactive-agent) 修改而來的版本，專為 OpenClaw 設計。

## 修改內容

### 安全修訂
- **外部操作需核准**：明確規定所有外部操作（發送郵件、發布內容、刪除檔案、執行命令）都必須獲得用戶明確核准
- **Quick Start 保護**：複製任何檔案前需先確認用戶意願

### 主要變更

1. **Core Philosophy** — 加入「外部操作需核准」的明確說明
2. **Quick Start** — 加入複製檔案前需先獲得確認的警告
3. **Proactive Surprise** — 強調「永遠不要」未經授權執行外部操作
4. **Best Practices** — 加入「外部操作 = 永遠先問」的備註

## 原始作者

Proactive Agent 由 [Hal 9001 (@halthelobster)](https://x.com/halthelobster) 創作，是 Hal Stack 的一部分。

原始版本：[https://clawhub.ai/skills/proactive-agent](https://clawhub.ai/skills/proactive-agent)

## 安裝方式

```bash
npx clawhub@latest install proactive-agent
```

然後手動套用本修改，或參考本修改內容自行調整。

## License

MIT-0
