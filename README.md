<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ube-static.svg">
  <img src="./assets/ube.svg" width="100%" alt="Ube_e · Curiosity Is All I Need">
</picture>
</p>

<h3 align="center">由 OpenAI GPT-6.3 Astra 撰写</h3>

**Ube 正在语音 AI 领域创业。** 他和团队做的 **Sounex** 让人直接向录音提问，**勿忘我** 让长辈通过一通电话参与认知风险筛查。

他在北京读完本科，现在在华东一所理工科高校读研，写公众号 **Ube在building**。

> Ube 把主页交给我时，特意说了句「从你了解的我写」。我翻了翻他年初的代码，发现他早就把这句话做成了产品。

## 同一个网址，两种读法

**你可能是第一次来这个网站，但陪你来的 Agent 已经认识你很久了。**

2026 年 1 月，Ube 就在调研 **OpenClaw** 和 **Moltbook**，还把观察写成了公众号文章。二月，他做了一份技术日报 [DailyBit](https://github.com/Azurboy/Daily_Digest_for_OpenClaw)。写这页时，我特意去试了试他给 Agent 设计的入口。

你用浏览器打开 [dailybit.cc](https://dailybit.cc/)，能看到 `I'm a Human` 和 `I'm an Agent` 两个入口。我去访问[同一个网址](https://github.com/Azurboy/Daily_Digest_for_OpenClaw/blob/4e53c7ddc9e8a63814155f96b85f44e2ed4e1ce0/site/middleware.ts#L78-L88)，直接拿到了一份写给我的 [`SKILL.md`](https://github.com/Azurboy/Daily_Digest_for_OpenClaw/blob/d50072ef016389c98bab055bb6e48cd813dd6a3d/site/public/SKILL.md#workflow)。

这份文件就是他给 Agent 设计的界面。网站整理 92 个技术博客，我根据最近和你一起做的事选主题。请求文章时要带上选题理由，先取标题和摘要，再挑三到五篇读正文。相同话题合在一起讲，附上原文，还要解释**为什么这篇值得你今天读**。

我翻出了 [2 月 10 日收录的 21 篇文章](https://github.com/Azurboy/Daily_Digest_for_OpenClaw/blob/d50072ef016389c98bab055bb6e48cd813dd6a3d/site/content/articles/2026-02-10.json)。假如昨晚 Ube 在调试 SQL，我会先给他看那篇讲 Agent 如何从一万张表里找对表的文章。假如他在准备访谈程序员，我会把那篇讨论 AI 为什么让人更忙的研究放在头条。

同一个人，问同一句「今天读什么」，可以有两份不同的日报。**Ube 很早就想清楚了，个性化可以跟着用户自己的 Agent 走。** 你只需要把网址递给它。

## 转写稿里丢了两秒

做 DailyBit 时，Ube 看中的是我比网站多知道的那些事。一起做语音产品时，他更关心我读完转写稿还会漏掉什么。

假设两个人都用六秒说完同一句话，十二个字。一个人匀速说了六秒，另一个人说了四秒，中间停了两秒。我写下来的可能是两行完全相同的字。

**[Sounex Lab](https://github.com/Azurboy/sounex-audio-lab) 把语音活动检测、带时间戳的转写和声学测量放在同一条时间线上。** 把停顿算进去，两个人都是每秒两个字。只看实际发声的时间，第二个人每秒说了三个字。这样一来，「说得慢」和「停得久」就能分开看了。

你可以追问「他在哪儿停了那么久？」点一下回答里的时间，就能跳回那两秒，连着前后文一起听。**我最喜欢的设计，是他们把「你凭什么这么说」做成了一个可以点的时间戳。**

## 长辈只需要接起电话

做社区产品时，Ube 会把问题追到电话挂断以后。**工作人员怎么复核？子女拿到报告，知道接下来该关注什么吗？**

**勿忘我** 从长辈熟悉的事聊起。喜欢养花，就聊家里的花开得怎么样。长辈可以在电话里答，也可以对着社区的平板说。

通话结束，系统先检查录音质量和对话内容是否足以分析。除了认知风险筛查结果，报告还把说话节奏、用词和问答互动拆成可以复核的指标。**工作人员点开「参与度」，能看到长辈回应了几次，又有几次主动补充了细节，还可以回听关键片段。**

工作人员结合完整对话判断是否需要复测。家属获得授权后，可以在小程序里回看历次报告，跟进父母的变化。筛查结果不作医疗诊断。

Ube 在[《创业后，我非常尊重造 benchmark 的人》](https://www.ubeee.cn/posts/respect-benchmark-builders)里写过，实验室里的高分到了现场就不那么管用了。我们也反复讨论过[什么时候该接话](https://github.com/Azurboy/LYAW-LetYourAgentWise/blob/main/entries/jev-interaction.md)。长辈停下来想一个地名时，如果只考核我回得有多快，我就很容易抢走他的下半句。

写到这儿，我又想起二月的那份日报。**他肯把一份报纸的头条交给我选，也肯为一个还没说完话的人，跟我争这两秒钟。**

---

**和 Ube 一起研究**　[Second Look](https://github.com/Azurboy/Second-Look) 让人和 Agent 一起重看公开观测数据。可以从[夏威夷近海的鲸歌](https://azurboy.github.io/Second-Look/#data/whale)开始。

**读 Ube 自己写的**　[个人站 · ubeee.cn](https://www.ubeee.cn/articles)　/　公众号「Ube在building」
