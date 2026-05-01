# AI 第二大腦 — Starter Kit

> 讓 Claude Code 變成你的個人知識管理助手。3 分鐘設定，馬上開始用。

## 這是什麼？

一套預設好的 Claude Code 設定檔（CLAUDE.md + Skills），讓你的 AI 助手能夠：

- `/summarize` — 把 YouTube 影片、文章變成結構化筆記 + 社群短文
- `/daily-log` — 自動記錄每天做了什麼
- `/write` — 用萬能寫作法幫你把想法變成文章

## 3 分鐘安裝

```bash
# 1. Clone 這個 repo
git clone https://github.com/QQJasonChen/ai-second-brain-starter.git

# 2. 進入資料夾
cd ai-second-brain-starter

# 3. 打開 Claude Code
claude

# 4. 開始用！
/summarize https://www.youtube.com/watch?v=xxxxx
/daily-log
/write 幫我寫一篇關於 AI 生產力的文章
```

就這樣。不需要額外安裝任何東西。

## 包含什麼

```
ai-second-brain-starter/
├── CLAUDE.md              ← AI 助手的設定檔（核心）
├── README.md              ← 你正在看的這個
├── .claude/
│   └── commands/
│       ├── summarize.md   ← /summarize 知識降解
│       ├── daily-log.md   ← /daily-log 每日追蹤
│       └── write.md       ← /write 寫作助手
├── output/                ← 知識降解的輸出
└── daily-log/             ← 每日工作日誌
```

## 使用範例

### 知識降解
```
/summarize https://www.youtube.com/watch?v=QoQBzR1NIqI
```
→ 產出 5-8 個重點摘要 + 重點回顧 + 3 則社群短文

### 每日日誌
```
/daily-log
```
→ 引導你記錄今天做了什麼，存成 markdown

### 寫作助手
```
/write 用 AI 提升生產力的 5 個方法
```
→ 用萬能寫作法產出結構化文章 + 金句

## 這是免費版

Starter Kit 包含基礎功能。完整版「AI 第二大腦系統」還有：

| 功能 | Starter（免費） | 完整版 |
|------|:-:|:-:|
| 知識降解 | 3 步驟 | 9 步驟 + 10 個 Agent |
| 每日追蹤 | 本地 markdown | Notion + Heptabase 自動同步 |
| 寫作助手 | 基礎改寫 | 標題+Hook+金句+SEO |
| FOCUS 生產力框架 | ✗ | ✓ |
| Nightshift 夜間任務 | ✗ | ✓ |
| 影片製作 Pipeline | ✗ | ✓ |
| Telegram Bot | ✗ | ✓ |
| 社群短文（10 則） | 3 則 | 8-10 則 |
| Heptabase 整合 | ✗ | ✓ |

👉 **完整版**：https://qqleverage.gumroad.com/
👉 **YouTube 教學**：https://www.youtube.com/@qqlife

## 作者

**QQ Chen｜槓桿生活**
- Notion 官方社群大使
- 用 AI 建立第二大腦的實踐者
- YouTube：[@qqlife](https://www.youtube.com/@qqlife)

---

如果覺得有用，請給這個 repo 一顆 ⭐！
