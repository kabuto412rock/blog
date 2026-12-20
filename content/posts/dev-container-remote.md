---
title: "我寫了一個 VS Code Extension，讓 Dev Container 共用 Codex 登入，也能直接用 SSH 連線"
date: 2026-12-20T02:53:54Z
tags: ["codex", "dev container", "vs code", "ssh", "claude code"]
summary: "上次解決了重複登入，換個專案卻還是得改三個檔案。這次我把設定做成 Dev Container Remote，用兩個專案示範怎麼從桌面 App 連進容器。"
draft: false
---

上一篇[在 Dev Container 裡共用 Codex CLI](/posts/container-share-codex/)，我把 Codex 的登入資料放進共用的 Docker volume。這樣一來，重建容器就不用重新登入了。

不過，換到第二個專案呢？

嗯……上次那段 `postCreateCommand` 要貼在哪裡？原本就有指令的話，要怎麼接在一起？還有 `docker-compose.yml` 跟 `Dockerfile` 也要記得改。

不想記住那些設定指令，所以我寫了一個 VS Code 擴充套件  [Dev Container Remote](https://marketplace.visualstudio.com/items?itemName=LazyLearn.devcontainer-remote)。除了把上次手動設定的工作交給它，我還加了一個自己很想要的功能，讓 ChatGPT Desktop 或 Claude Desktop 可以透過 SSH 直接連進正在開發的容器。

## 先拿這個部落格來試試看

假設你跟我一樣，專案資料夾叫做 `blog`，裡面已經有 `devcontainer.json`，平常也能用 VS Code 開啟這個 Dev Container。這次要做到的是，在**本機**打開終端機，輸入這一行就能進到容器裡。

```sh
ssh blog-devcontainer
```

先準備好 Docker Desktop、VS Code 和 Dev Containers 擴充套件。以下用 Windows 或 macOS 搭配 Debian 或 Ubuntu 的開發容器示範。

### 第一步，在本機裝好擴充套件

到 VS Code Marketplace 安裝 [Dev Container Remote（預覽版）](https://marketplace.visualstudio.com/items?itemName=LazyLearn.devcontainer-remote)。

第一次啟動時，擴充套件會詢問要不要設定 SSH 連線。選擇同意後，它會建立一把專用的 SSH 金鑰，並在本機的 `~/.ssh/config` 加上一條符合 `*-devcontainer` 的規則。

這裡有個小細節，我加的是 `*-devcontainer`，所以換到下一個專案時，就不用再幫它寫一組 SSH 設定了。

### 第二步，幫專案加上 Feature

在本機的 VS Code 開啟 `blog` 資料夾，按下 `F1`，搜尋並執行這個指令。

**Dev Container Remote: Add Codex / Claude Code to This Dev Container**

執行完先別急著重建，可以打開 VS Code 的原始檔控制，看看它改了什麼。

- 在 `devcontainer.json` 加入 `codex-remote` Feature，讓容器在建置時安裝需要的工具。
- 如果專案使用 Docker Compose，還會幫你宣告共用登入資料需要的 volumes。

上一篇要自己寫進 Dockerfile 和啟動指令裡的安裝邏輯，現在就交給 Feature 處理。你可以保留專案原本的 `postCreateCommand`，繼續拿它來裝專案的相依套件。

接著執行 **Dev Containers: Rebuild Container**，讓新的設定生效。

### 第三步，從本機連進去

容器跑起來後，在本機另外開一個終端機，執行前面的 `ssh blog-devcontainer`。連進去後，輸入 `codex`，依照畫面提示完成第一次登入。如果你也有用 Claude Code，執行 `claude` 登入自己的帳號即可。

想從桌面 App 連線的話，回到 VS Code，按下 `F1` 執行 **Dev Container Remote: Copy SSH Alias for This Project**，再把複製好的名稱貼到桌面 App 的 SSH 主機欄位。以這個部落格來說，貼上的就是 `blog-devcontainer`。

## 換到第二個專案，才知道省了什麼

假設接下來我要開發一個叫做 `api` 的專案，也已經有自己的 Dev Container。

這次只要在 `api` 專案執行一次 **Add Codex / Claude Code to This Dev Container**，再重建容器。回到本機終端機，換個名字連進去。

```sh
ssh api-devcontainer
```

再執行一次 `codex`。如果兩個容器掛載的是同一份登入 volume，就可以沿用剛剛在 `blog` 登入的帳號了 😁

| 要做的事                   | blog                | api                |
| -------------------------- | ------------------- | ------------------ |
| 安裝擴充套件、設定本機 SSH | 做一次              | 沿用               |
| 加入 Feature、重建容器     | 需要                | 需要               |
| 登入 Codex                 | 第一次登入          | 共用登入狀態       |
| SSH 連線名稱               | `blog-devcontainer` | `api-devcontainer` |

如果你是跟著上一篇做的，這裡要注意一下。舊文的 volume 叫做 `codex-home`，新版預設用的是 `codex-data`。兩個名字指向不同的 volume，所以第一次改用新版時，可能還是要登入一次。建議先用一個新專案試跑，確認能用再整理舊設定。

## 兩個容器都開著，SSH 怎麼知道我要連哪一個？

自己設定 SSH 時，很容易想到把容器裡的 22 port 對應到本機的某個 port。那如果我同時開了兩個專案，是不是還得記得哪一個是 2222、哪一個是 2223？

我想記的只有專案名稱。

所以我讓本機的 SSH 依照連線名稱，透過代理程式找到對應的執行中容器，再用 `docker exec` 把連線轉進去。這樣就不用為了 SSH 把容器的 port 發布到主機上。容器裡的 SSH 服務只接受金鑰登入。

這個做法也有個限制。假如你同時開著 `work/api` 和 `side-project/api`，兩個資料夾都叫 `api`，光靠名字就分不出來了。遇到這種情況，可以照[中文快速上手的常見問題](https://github.com/kabuto412rock/devcontainer-remote-features/blob/main/docs/quick-start.zh-TW.md)幫其中一個專案取個別名。

## 結語

上一篇寫完，我重建容器時終於不用再登入。這次寫完，我開新專案時，終於不用再回來複製上一篇的設定了，哈哈！

如果你也常在幾個 Dev Container 之間切換，可以挑兩個信任、也願意共用同一個帳號的專案試試看。要是你對實作比較有興趣，我把程式碼分成兩個入口，方便大家從自己好奇的地方開始看。

- [VS Code Extension 原始碼](https://github.com/kabuto412rock/devcontainer-remote-features/tree/main/extension)負責本機 SSH 設定、修改專案設定和複製連線名稱。
- [Dev Container Remote Features](https://github.com/kabuto412rock/devcontainer-remote-features)說明容器端怎麼安裝工具、共用登入資料，以及不使用擴充套件時如何手動設定。
