---
title: "Skydive: Become Human"
date: 2026-12-15
draft: false
locale: en
original: /posts/skydive-become-human
summary: "I used to wonder what would happen if we gave a voice model like GPT Live a robot’s body. Could we build something that felt like a real person?"
cover:
  image: /posts/skydive-become-human/cover.webp
  alt: "Kara from Detroit: Become Human"
---

I used to wonder what would happen if we gave a voice model like GPT Live a robot’s body. Could we build something that felt like a real person?

Until today, I thought we were years away. GPT Live seemed pretty much limited to voice. Vision-language-action models (VLAs) struggled to generalize. And in both computer use and agentic robotics, the models were nowhere near as quick to react as I’d hoped. They had to stop and think for ages before every single action.

Then Skydive came out, and I changed my mind. Interaction models have a lot more potential than I’d realized.

Maybe interaction models will become the dominant approach in agentic robotics. Looking at how far we’ve come from GPT Live to Skydive, I think we have good reason to imagine building **a “person” who can take in information and respond across every modality.**

## What is Skydive?

From what’s been made public so far, my guess is that Skydive runs on a real-time interaction model. Using Skydive is a bit like being on the phone. Both sides can listen and talk in real time. With most models we use today, it’s more like texting.

{{< skydive-chart name="translation" caption="Figure 1. You’re speaking Chinese with a few English words mixed in. While you’re still saying “latency,” the AI has already translated “model” into 模型." >}}

With a conventional large language model, you take turns. You finish speaking. The model starts thinking, gives you an answer, then waits for you to say something else.

Take [Thinking Machines’ interaction model](https://thinkingmachines.ai/blog/interaction-models/ "Interaction Models: A Scalable Approach to Human-AI Collaboration"), for example. It divides time into 200 ms chunks, alternating between processing input and producing output within each one. So while the model listens to you and watches what’s happening around it, it can decide whether to speak up, react some other way, or stay quiet.

Here’s where it gets really interesting. We can give it a second brain. When a problem calls for more involved reasoning, the interaction model can hand it off to a background model that runs asynchronously (Figure 2). The whole time, the interaction model can keep talking to you.

Think about how we humans “run.” You can walk down the street, work through a really hard math problem in your head, and chat with the person next to you. All at once.

{{< skydive-chart name="background" caption="Figure 2. The background model is still figuring out why your game keeps dropping frames. Meanwhile, the interaction model is already explaining what FPS means." >}}

**Skydive brings this kind of interaction to computer use for the first time.**

In [OpenAI’s tests](https://openai.com/index/meet-skydive/), the task was to spot a change on the screen and click in response. Both systems used the same underlying model. On its default setting, Skydive reacted 17× as fast as the old system. On its fastest setting, that went up to 26×.

I’d always worried about how often a model could take in new information and act on it. At least for computer use, that problem seems pretty much solved.

{{< x-post url="https://x.com/alexmichael/status/2132558961962353040" author="Alex (@alexmichael)" date="2026-12-14" >}}
OpenAI's Skydive vs ChatGPT's old computer use, clicking squares for 60 seconds

Old computer use: 12 clicks, 4.7 second reactions<br>
Skydive Default: 210 clicks, 276 ms<br>
Skydive Fastest: 322 clicks, 178 ms
{{< /x-post >}}

## From Computer Use to Robot Use to Becoming Human

So what if we let the same kind of model control a robot? Swap the view of the screen for a live feed from the robot’s cameras. Replace mouse movements and clicks with movements of the robot’s joints. Now give it a sense of touch.

{{< skydive-chart name="controls" caption="Figure 3. Computer Use vs. Robot Use" >}}

**Inputs**

- Live video
- Live audio
- Real-time tactile feedback

**Outputs**

- Joint movements
- Speech

**Isn’t that a human being?**

We’ve already seen how good real-time voice models like Doubao and GPT Live can be.

They might still have some way to go before they catch up to us. But with this approach, who knows what 2027 or 2028 will bring?

### Could *Detroit: Become Human* come true?

I think we might eventually need a way to collect data across all these modalities at once. (Or maybe the models will generalize well enough to spare us all that trouble.)

Picture someone going about their day wearing glasses, earphones, and a pair of haptic gloves. We record what they see, hear, and feel, along with what they do and say at that very same moment. We even capture when they strike up a conversation, when they choose to stay quiet, when they interrupt someone, and when they change course halfway through an action.

All of that becomes training data.

In the factories that collect training data for embodied AI, people are already doing some of this. I can’t help imagining what happens when that work spills out of the factories and into our everyday lives. Maybe one day everyone you pass on the street will be wearing glasses, earphones, and gloves, recording all the different things we humans do.

Once we’ve collected enough data, we’ll get to meet humanoid robots that feel alive. They’ll talk to us as naturally as we talk to each other. They’ll move like us, too, right down to the little gestures.

{{< figure src="/posts/skydive-become-human/detroit.webp" link="/posts/skydive-become-human/detroit.webp" width="1200" height="647" alt="An android walking down a city street in Detroit: Become Human" caption="Figure 4. An android blends in with the crowd on a city street. From Detroit: Become Human." >}}

The creators of *Detroit: Become Human* set their 2018 game in 2038.

**Maybe they were too conservative.**
