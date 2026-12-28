# 去 AI 味（qu-ai-wei）

Claude 用的 plugin，把 AI 寫的中文文章改得像人寫的，預設用台灣繁體中文。

它先檢查文章邏輯，再改結構、句型和用詞。規則要求不增減原文的數字、立場和把握程度，也不補原文沒有的例子；有疑問的地方會列在文末問你。交稿前還是請你對照原文看一次。它不保證文章能通過 AI 偵測工具。規則目前只用少數文章試過，由 AI 互評，沒有真人盲測，現在這一版定稿後也還沒重測。

## 安裝到 Claude 帳號

網頁版、桌面版和手機的對話都能用，Claude Code 登入同一個帳號也會同步。

1. 打開 [Customize > Plugins](https://claude.ai/customize/plugins)。
2. 選 **Add > Add marketplace**，輸入 `dorisericchatgpt-Gemeni/qu-ai-wei`。
3. 在列出的 plugin 裡找到 **qu-ai-wei**，按 **Add**（有些畫面寫 **Install**）。

要拿到新版，在這個 marketplace 按 **Check for updates**，或打開 **Sync automatically**。

## 只裝在 Claude Code

```
/plugin marketplace add dorisericchatgpt-Gemeni/qu-ai-wei
/plugin install qu-ai-wei@qu-ai-wei
```

## 使用

貼上文章，說「幫我去 AI 味」。只想知道哪裡有問題，就說「只標問題」。也可以輸入 `/qu-ai-wei:rewrite` 直接指定。

完整規則和改寫範例在 [SKILL.md](plugins/qu-ai-wei/skills/rewrite/SKILL.md)。

## 參考過的專案

規則文字是自己寫的，整理時參考了這些專案的想法：

- MIT：[blader/humanizer](https://github.com/blader/humanizer)、[kevintsai1202/Humanizer-zh-TW](https://github.com/kevintsai1202/Humanizer-zh-TW)、[op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)、[acchuang/zh-tw-humanizer](https://github.com/acchuang/zh-tw-humanizer)、[LifelongLazyLearner/qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei)、[tangwenwen-md/chinese-de-ai-writing](https://github.com/tangwenwen-md/chinese-de-ai-writing)、[stephenoffer/human-voice](https://github.com/stephenoffer/human-voice)、[manavmishra/ZeroSlop](https://github.com/manavmishra/ZeroSlop)、[AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer)
- Apache-2.0：[LCY000/zh-tw-writing](https://github.com/LCY000/zh-tw-writing)
- 英文維基百科：[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
