# 說人話｜幫你的 AI 裝一個去 AI 味的校稿員

[ai-toolkit](https://github.com/weifu0716/ai-toolkit) 的延伸工具。先裝好 ai-toolkit 的基地，再裝這個。

要給別人看的文字（貼文、LINE 公告、Email、簡報、文案），說一句「幫這段說人話」，它會：

- 抓出讀起來像 AI 寫的地方：空話套話、「不僅⋯⋯更⋯⋯」這類公式句、每段都要總結一次
- 順手校正中國用語和半形標點
- **先列清單給你勾**，你說要改哪幾條才動筆；價格、日期、人名一個字都不動

校稿工具本身是**雷蒙三十**開源的 [speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw)（MIT 授權）。這個 repo 只做一件事：幫你裝好、接進家規、告訴你論文報告怎麼用才不會被改壞。

## 怎麼裝

用你的 AI（Claude、Codex、AntiGravity、Cursor⋯⋯哪家都可以）打開你的家資料夾（裝 ai-toolkit 時選的那個），把這個網址貼給 AI，說：

> 照這個幫我裝說人話。

## 給 AI：使用者剛把這個網址貼給你

1. 先確認你開著的是使用者的家資料夾：裡面要有家規 `AGENTS.md`（舊版基地是 `CLAUDE.md`＋`AGENTS.md` 兩份，也算）。沒有的話先停，請他把 https://github.com/weifu0716/ai-toolkit 貼給你、先裝基地。
2. 把施工單原文抓下來（不要用會摘要內容的網頁讀取工具；Windows 把 `curl` 換成 `curl.exe`）：

   ```text
   curl -fsSL --create-dirs -o 工具包/延伸/speak-human-tw-setup.md https://raw.githubusercontent.com/weifu0716/speak-human-tw-setup/main/INSTALL.md
   ```

3. 讀 `工具包/延伸/speak-human-tw-setup.md`，照它做。ai-toolkit `START_HERE.md` 的總規則（一次一件事、要跳允許前先講、碰到錢先講清楚、誠實驗收）在這裡一樣適用。

## 授權

這個 repo 的說明文件：MIT。speak-human-tw 本體的授權以[原作者 repo](https://github.com/Raymondhou0917/speak-human-tw) 為準。
