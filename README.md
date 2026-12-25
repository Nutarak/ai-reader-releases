# Krab

**English** · [中文](#中文) · [日本語](#日本語)

A free desktop reader for PDF and e-books with an AI beside the page. Ask about what you are reading; the answer cites the pages it used.

![Krab with a selected passage and the AI panel](images/reading-en.png)

- **Formats:** PDF, EPUB, MOBI, AZW3, FB2, CBZ, TXT, DOCX. PDF and EPUB need nothing else. TXT and DOCX need [calibre](https://calibre-ebook.com) to open; the others use it to read title and cover.
- **AI with your own API key:** Claude, OpenAI, DeepSeek, OpenRouter, or a local Ollama. The service bills you for what you use; Ollama runs on your computer.
- **Reading:** underlines, notes, bookmarks, Markdown export, full-text search across the library, offline dictionary, read-aloud
- **Interface:** English, 中文, Deutsch, 日本語

**Download for Windows 10/11 (64-bit):** [Krab-setup-x64.exe](https://github.com/Nutarak/ai-reader-releases/releases/latest/download/Krab-setup-x64.exe). No admin rights needed; installed copies update themselves. The installer is not code-signed yet, so Windows may warn about an unknown publisher.

**Download for Linux (Ubuntu 22.04+, Debian 12+, x86-64):** [krab_amd64.deb](https://github.com/Nutarak/ai-reader-releases/releases/latest/download/krab_amd64.deb). Install it with `sudo apt install ./krab_amd64.deb`. Install newer versions the same way; the Linux version does not update itself.

**Your data:** books, notes and API keys stay on your computer. When you ask a question, the relevant text or page images go to the AI service you chose.

Found a problem? [Open an issue](https://github.com/Nutarak/ai-reader-releases/issues).

## 中文

免费的桌面阅读器：左边看 PDF 和电子书，右边向 AI 提问，回答会注明依据的页码。

![添加 API 连接](images/api-zh.png)

- **格式**：PDF、EPUB、MOBI、AZW3、FB2、CBZ、TXT、DOCX。PDF 和 EPUB 无需其他软件；TXT、DOCX 需要安装 [calibre](https://calibre-ebook.com) 才能打开，其余格式用它读取书名和封面
- **AI 使用你自己的 API Key**：Claude、OpenAI、DeepSeek、OpenRouter，或本机的 Ollama。费用由服务商按用量收取；Ollama 在你自己的电脑上运行。
- **阅读**：划线、笔记、书签、导出 Markdown、全书库搜索、离线词典、朗读
- **界面**：中文、English、Deutsch、日本語

**下载（Windows 10/11，64 位）**：[Krab-setup-x64.exe](https://github.com/Nutarak/ai-reader-releases/releases/latest/download/Krab-setup-x64.exe)。不需要管理员权限，安装后自动更新。安装包目前没有代码签名，Windows 可能提示发布者未知。

**下载（Linux：Ubuntu 22.04 及以上、Debian 12 及以上，x86-64）**：[krab_amd64.deb](https://github.com/Nutarak/ai-reader-releases/releases/latest/download/krab_amd64.deb)。用 `sudo apt install ./krab_amd64.deb` 安装。Linux 版不会自动更新，升级时重新下载安装即可。

**你的数据**：书籍、笔记和 API Key 保存在你的电脑上。提问时，相关的文字或页面图片会发送给你选择的 AI 服务。

遇到问题请[提交 issue](https://github.com/Nutarak/ai-reader-releases/issues)。

## 日本語

無料のデスクトップリーダーです。左で PDF や電子書籍を読みながら、右で AI に質問できます。回答には根拠のページ番号が付きます。

![文章を選択した画面と AI パネル](images/reading-ja.png)

- **対応形式**：PDF、EPUB、MOBI、AZW3、FB2、CBZ、TXT、DOCX。PDF と EPUB はそのまま使えます。TXT と DOCX を開くには [calibre](https://calibre-ebook.com) が必要で、ほかの形式では書名と表紙の読み取りに使います
- **AI は自分の API キーで利用**：Claude、OpenAI、DeepSeek、OpenRouter、またはローカルの Ollama。料金は使用量に応じて各サービスから請求されます。Ollama は自分のパソコンで動きます。
- **読書機能**：下線、メモ、しおり、Markdown 書き出し、蔵書の全文検索、オフライン辞書、読み上げ
- **表示言語**：日本語、English、中文、Deutsch

**ダウンロード（Windows 10/11、64 ビット）**：[Krab-setup-x64.exe](https://github.com/Nutarak/ai-reader-releases/releases/latest/download/Krab-setup-x64.exe)。管理者権限は不要で、自動更新に対応しています。インストーラーにはまだコード署名がないため、Windows が発行元不明の警告を出すことがあります。

**ダウンロード（Linux：Ubuntu 22.04 以降、Debian 12 以降、x86-64）**：[krab_amd64.deb](https://github.com/Nutarak/ai-reader-releases/releases/latest/download/krab_amd64.deb)。`sudo apt install ./krab_amd64.deb` でインストールします。Linux 版は自動更新されないため、更新時は同じ手順で入れ直してください。

**データの扱い**：本、メモ、API キーは自分のパソコンに保存されます。質問すると、関連する本文やページ画像が、選んだ AI サービスに送信されます。

不具合は [issue](https://github.com/Nutarak/ai-reader-releases/issues) でお知らせください。

---

Krab is made by **I.R.Hájek**. © 2026 I.R.Hájek. The book in the screenshots is *Alice’s Adventures in Wonderland* by Lewis Carroll (public domain).

This repository holds the installers and update files. `poppler-26.09.0.tar.xz` in each release is the source of the Poppler programs included in the installer (GPL; see `poppler\licenses\NOTICE.txt` in the install folder).
