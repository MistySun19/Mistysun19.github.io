---
title: "Skydive: Become Human"
date: 2026-12-15
draft: false
isCJKLanguage: true
locale: zh-CN
translation: /posts/skydive-become-human-en
summary: "我曾经幻想过一个场景，假设给 GPT Live 这种语音对话模型长上一副机器人的肉身，我们是不是可以创造一个仿真「人」？"
cover:
  image: cover.webp
  relative: true
  alt: "《底特律：成为人类》中的卡拉"
---

我曾经幻想过一个场景，假设给 GPT Live 这种语音对话模型长上一副机器人的肉身，我们是不是可以创造一个仿真「人」？

之前我一直觉得这件事情还很遥远。GPT Live 似乎还仅限于语音、VLA 受限于泛化能力、Computer Use/Agentic Robotics 的反应速度又远远达不到我的预期，每执行一个 action 都需要相当长的思考时间。

今天 Skydive 发布之后，我改变了这个想法。Interaction Model 的潜力远远高于我的预期。

可能 Interaction Model 的范式会成为未来 Agentic Robotics 的主流。从GPT Live，到Skydive，我们其实有理由想象，我们能够造出一个拥有<strong>全模态输入输出能力的「人」。</strong>

## Skydive 是什么？

仅从目前公开的信息推断，我认为 Skydive 背后可能是一种 real-time 的 Interaction Model。一句话来说就是，Skydive 能够进行实时的输入输出，像打电话；而我们平时使用的大模型更多的是轮式输出，像发短信。

{{< skydive-chart name="translation" caption="图 1｜你还在说 latency，AI 已经把前面的 model 译成了「模型」。" >}}

传统大语言模型的交互是 turn-based 的。你说完一句话，模型开始思考，输出回答，接着等待你的下一次输入。

以 [Thinking Machines 的 Interaction Model](https://thinkingmachines.ai/blog/interaction-models/ "Interaction Models: A Scalable Approach to Human-AI Collaboration") 为例，它将时间切分成一个个 200ms 的片段，在每个片段中交替处理输入和输出。这意味着模型可以一边听你说话，一边观察周围发生的事情，同时决定自己是否应该说话、做出反应，或者继续保持沉默。

更有意思的是，我们还可以给它装上外挂大脑。如图 2 所示，当它需要进行复杂推理时，可以把任务交给一个异步运行的 Background Model。在这个过程中，Interaction Model 依然可以持续和你交互。

想象一下人类是怎么“运行”的。你可以一边走路，一边思考一个非常复杂的数学问题，同时和身边的人聊天。这几件事情可以同时发生。

{{< skydive-chart name="background" caption="图 2｜后台还在查游戏为什么掉帧，前台已经在给你解释什么是 FPS 了。" >}}

**而SkyDive 第一次把这种模态带入了Computer Use。**

根据 [OpenAI 的官方测试](https://openai.com/index/meet-skydive/)，使用相同的模型，Skydive 在看到屏幕变化并做出点击反应这一指标上，默认档的响应速度达到了之前的 17 倍，最快档达到了 26 倍。

我之前一直担心的模型交互频率问题，至少在 Computer Use 上，似乎已经基本解决了。

{{< x-post url="https://x.com/alexmichael/status/2132558961962353040" author="Alex (@alexmichael)" date="2026-12-14" >}}
OpenAI's Skydive vs ChatGPT's old computer use, clicking squares for 60 seconds

Old computer use: 12 clicks, 4.7 second reactions<br>
Skydive Default: 210 clicks, 276 ms<br>
Skydive Fastest: 322 clicks, 178 ms
{{< /x-post >}}

## 从Computer Use 到 Robot Use 再到 Becoming Human

那么，如果我们将这种模型的输出模态扩展到 Robot Use，如果我们把 Computer Use 中的屏幕画面换成机器人摄像头的实时画面，把鼠标位置和鼠标动作换成机器人的关节动作，再加入触觉信息，会怎么样？

{{< skydive-chart name="controls" caption="图 3｜Computer Use vs Robot Use" >}}

**输入**

- 实时视频
- 实时音频
- 实时触觉

**输出**

- 关节动作
- 语音

**这不就是 Human 吗？**

我们已经能看到像豆包、GPT Live 这样的 real-time 语音模型有多么优秀。

它们或许现在和人类还有一定的距离，但是在这个范式下，谁都说不好2027、2028会发生什么。

### Detroit: Become Human? / 底特律变人会到来吗？

我觉得也许在未来，大家会开始需要一种全模态的数据采集方式。（又或许，我们依靠泛化，根本不需要这么麻烦）

一个真实的人类戴着眼镜、耳机和触觉手套，去和真实世界打交道。我们记录他看到了什么、听到了什么、感受到了什么，以及在同一时刻，他做出了什么动作、说出了什么话。甚至包括他在什么情况下主动开口，在什么情况下选择沉默，什么时候打断别人，什么时候改变一个正在执行的动作。

这些都会成为模型的训练数据。

目前的具身智能数采工场已经在利用人类采集其中的一部分。我很难不去想象，未来这样的数据采集会发生在工厂之外，发生在我们的日常生活中。也许到那时，我们会看到街上所有人都戴着眼镜、耳机和手套，去采集各式各样的人类信息。

只要等待Data Scaling，我们就可以见到“活生生”的类人机器人，可以非常自然地与人沟通，有着和人类一样的举止和行动。

{{< figure src="detroit.webp" link="detroit.webp" width="1200" height="647" alt="《底特律：成为人类》中仿生机器人走在街上" caption="图 4｜一个高度拟人的机器人自然地行走在人类社会中。画面出自《底特律：成为人类》。" >}}

《底特律：成为人类》（Detroit: Become Human）这款2018年的游戏将游戏设定在了 2038 年。

**或许，他们太保守了。**
