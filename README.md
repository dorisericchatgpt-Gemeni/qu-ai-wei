# 去 AI 味（qu-ai-wei）

Claude 用的 plugin，把 AI 寫的中文或英文文章改得像人寫的。中文預設用台灣繁體中文，英文稿改完還是英文。論文、摘要、審查意見回覆和研究計畫等學術文章另有補充規則。

這個專案和同名的 [LifelongLazyLearner/qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) 無關。

它先檢查文章邏輯，再改結構、句型和用詞。規則要求不增減原文的數字、立場和把握程度，也不補原文沒有的例子；有疑問的地方會列在文末問你。交稿前還是請你對照原文看一次。它不保證文章能通過 AI 偵測工具。

## 安裝到 Claude 帳號

網頁版、桌面版和手機的對話都能用，Claude Code 登入同一個帳號也會同步。

1. 打開 [Customize > Plugins](https://claude.ai/customize/plugins)。
2. 選 **Add > Add marketplace > Add from a repository**，輸入 `dorisericchatgpt-Gemeni/qu-ai-wei`。
3. 在列出的 plugin 裡找到 **qu-ai-wei**，按 **Add**（有些畫面寫 **Install**）。

要拿到新版，在這個 marketplace 按 **Check for updates**，或打開 **Sync automatically**。

## 只裝在 Claude Code

```
/plugin marketplace add dorisericchatgpt-Gemeni/qu-ai-wei
/plugin install qu-ai-wei@qu-ai-wei
```

## 使用

貼上文章，說「幫我去 AI 味」，英文稿也可以說「humanize this」。只想知道哪裡有問題，就說「只標問題」。也可以輸入 `/qu-ai-wei:rewrite` 直接指定。

完整規則和改寫範例：[中文](plugins/qu-ai-wei/skills/rewrite/references/zh.md)、[英文](plugins/qu-ai-wei/skills/rewrite/references/en.md)、[學術文章補充](plugins/qu-ai-wei/skills/rewrite/references/academic.md)。

改學術文章時，它不會代替你揭露 AI 的使用，請自行確認期刊或學校的規定。

## 測試狀況

- 中文規則用少數 AI 文章試改過，由 AI 互評，再依評語修改。目前的 v3.2 沒有再測。
- 英文規則的草稿用兩篇 AI 文章試改，GPT-6.3 Astra 和 Gemini 4 Neon 都評「不夠」。指出的主要問題已修進 v1，修完沒有再測。
- 學術規則的草稿用一篇英文、一篇中文的緒論加討論試改，GPT-6.3 Astra 和 Gemini 都評「夠日常使用」，但各列了四處必改。必改處已併入，定稿沒有再測。摘要、方法、文獻回顧、審查意見回覆和研究計畫都沒有測過。
- 以上都沒有做過真人盲測。

## 參考過的專案

規則文字是自己寫的，整理時參考了這些專案和資料的想法：

- MIT：[blader/humanizer](https://github.com/blader/humanizer)、[kevintsai1202/Humanizer-zh-TW](https://github.com/kevintsai1202/Humanizer-zh-TW)、[op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)、[acchuang/zh-tw-humanizer](https://github.com/acchuang/zh-tw-humanizer)、[LifelongLazyLearner/qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei)、[tangwenwen-md/chinese-de-ai-writing](https://github.com/tangwenwen-md/chinese-de-ai-writing)、[stephenoffer/human-voice](https://github.com/stephenoffer/human-voice)、[manavmishra/ZeroSlop](https://github.com/manavmishra/ZeroSlop)、[AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer)、[phuryn/work-humanizer](https://github.com/phuryn/work-humanizer)、[etodanik/deslop](https://github.com/etodanik/deslop)、[MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua)、[adewale/anti-slop-writing](https://github.com/adewale/anti-slop-writing)、[adenaufal/anti-slop-writing](https://github.com/adenaufal/anti-slop-writing)、[kenhuiskh/gongnidi](https://github.com/kenhuiskh/gongnidi)、[junbolian/Academic-Humanizer](https://github.com/junbolian/Academic-Humanizer)、[devswha/patina](https://github.com/devswha/patina)
- Apache-2.0：[LCY000/zh-tw-writing](https://github.com/LCY000/zh-tw-writing)
- CC BY-SA 4.0（只參考想法，沒有使用它的文字）：[allenloves/de-ai-tone](https://github.com/allenloves/de-ai-tone)
- 英文維基百科：[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- 研究：[Do LLMs write like humans?](https://arxiv.org/abs/2410.16107)、[Delving into LLM-assisted writing in biomedical publications through excess vocabulary](https://arxiv.org/abs/2406.07016)、[Generalization Bias in Large Language Model Summarization of Scientific Research](https://arxiv.org/abs/2504.00025)
