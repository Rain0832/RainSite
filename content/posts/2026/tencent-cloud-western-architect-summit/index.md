---
title: "2026 腾讯云西部架构师峰会"
date: 2026-10-24
tags: ["日常", "成都", "腾讯云", "会议"]
categories: ["life"]
draft: false
---

这次也是之前使用 Tencent Cloud，应该有了客户信息，两周前发了邀请链接，想着大四反正没有什么活动，刚好可以去见见世面，最后果然是开了眼界，收获良多。

本来以为这是走过场的会议（毕竟能让我一个垃圾本科生有资格参加），但是没想到大家各自基本都是各自公司的佼佼者...其中不乏AI/具身智能创业者、OPC创业者、以及一些知名企业的技术负责人/总监等，总的来说大部分受众都是有技术背景的，对我来说实在是太魔幻了，整个会议基本没有尿点，全程可以说干货满满。

## 出发去会场

七点半起床，从郫都出发。

![从郫都出发](/images/2026/10/24/departure.jpg)
老规矩还是有轨转地铁。会场在天府长岛数字文创园，成都南边的一个郊区附近？
出了地铁五号线基本就到了，附近还是比较荒凉，很多工地，也没什么人流。

![天府长岛数字文创园入口](/images/2026/10/24/venue-entrance.jpg)

能够看到广告牌，不过去问了工作人员才知道这其实不是同一个会场：腾讯云西部架构师峰会和 WorkBuddy FDE 精英班是两个不同的活动...

![会场广告牌](/images/2026/10/24/venue-sign.jpg)

两个会场还是有点远，相隔了 500 米，不过也能看到展牌。

![架构师峰会指引展牌](/images/2026/10/24/venue-distance.jpg)

首先是签到，当代年轻人的领鸡蛋……速通做完了几个小任务集章，基本都是关注公众号之类的，这样下午就可以直接来兑奖了。

![签到和集章活动](/images/2026/10/24/check-in.jpg)

其实下地铁就已经迟到了，加上走错会场以及签到集章又多迟到了 20 分钟，没想到即使这样进场还要再停一下听领导致辞。

![开场致辞](/images/2026/10/24/opening-ceremony-1.jpg)

![开场致辞现场](/images/2026/10/24/opening-ceremony-2.jpg)

![会场现场](/images/2026/10/24/opening-ceremony-3.jpg)

这也是我第一次参加工业界的会议。之前也只参加过脑科学的一两场学术会议，感觉都没啥意思；今天这次就明显感觉很吸引我，可以让我放下手机来认真听。

也确实很有收获，PPT 能够看出来是精心准备过的哈哈哈。不过也许和程序员有关系，能真正把故事讲清楚的，或者说把故事讲得引人入胜的，还是少数几位。

![会议现场](/images/2026/10/24/conference-hall.jpg)

## 上午的几个报告

下面挑几个有照片的报告题目，讲讲我的看法。

### 《具身智能的模型趋势》王一舟

具身智能是整个今天会议出现的次数较多的几个词语之一，确实当AI已经能够承担起网络世界的种种方面和各类职责之后，更应该把一些思路转向物理形态上。当基础模型的发展已经超出人类的预期，如何将其深入民众，其实也是一个大课题。
尽管关于机器人的研究历史并不比AI晚，但是一直以来如何完美用AI将其控制起来并不容易。
马斯克最近也提到，尽管春晚舞台/餐厅/流水线上已经出现了一些机器人，但是他们并不是真正的智能...他们只是在执行预先设定好的程序，没有真正的自主意识，不能发明新的场景和新的工具...
借助LLM领域的快速发展，不少研究把LLM+Agent应用在具身智能身上，但是效果仍需要打磨。
![具身智能的模型趋势](/images/2026/10/24/embodied-intelligence.jpg)
总体而言，可预见的未来里，具身智能的研究不会停止，并且极大可能成为继Agent智能之后的下一个风口，更应该期待的是具身领域的ChatGPT时刻到来。
会议也强调了：
- 核心架构：大脑+世界模型，结合对环境的理解与预测，完善渲染器模型（生成像素）和仿真器模型（推演物理）
- 训练范式：高质量的第一人称视角数据，监督学习与强化学习结合（个人理解为普通LLM里面的语料标注/人工评测...），数据决定上限，具身智能并不是缺少算法，而是没有便宜的高质量第一人称数据...导致实际落地的ROI也迟迟没法提升...
- In-Context Learning：在具体的应用场景中进行学习和优化，以适应不同的环境和需求。

### 《超声波，下一代脑机接口的未来》彭雷

彭雷老师的创业经历令人瞠目结舌，也多次获得成功。近几年聚焦在脑机领域（我的本行...），这次也从一个创业者的角度学习了计算机人眼里的脑机市场的发展。

![超声波与脑机接口报告](/images/2026/10/24/brain-computer-interface.jpg)

首先是脑机智能的重要性，大脑作为宇宙中唯一的AGI，能够破解大脑是人类的究极梦想，我一直认为脑科学作为一门研究和理论科学是非常完美的。但是市场和商业化角度来看，受众较小，普及程度较难，目前一些前沿应用也都是一些医疗领域的需要侵入式手术的应用。

所以这次的新一代脑机技术的声学技术迎来发展。（说实话我还是第一次听说...）

![脑机接口报告现场](/images/2026/10/24/brain-computer-interface-2.jpg)

总而言之就是目前不少AI大家包括Sam Altman等人都在关注这个方向。
个人认为未来的脑机接口一定是非常火爆的，哪怕是侵入式，与机器形成共生，可以类比为近视眼镜和近视手术，虽然近视手术是有一些风险，但是能够带来的便利是框架眼镜和隐形眼镜无法比拟的。脑机接口未来也是这样，侵入式AI带来极大便利，同时也有极大风险，

![脑机接口报告资料](/images/2026/10/24/brain-computer-interface-3.jpg)

### 《WorkBuddy 助力企业打造超级组织》胡睿

![WorkBuddy 报告](/images/2026/10/24/workbuddy-organization.jpg)

![WorkBuddy 报告现场](/images/2026/10/24/workbuddy-organization-2.jpg)

![WorkBuddy 报告资料](/images/2026/10/24/workbuddy-organization-3.jpg)

### 《从 AI 采用到 AI 价值实现：什么决定企业 AI 转型的成败？》张宝忠

![企业 AI 转型报告](/images/2026/10/24/ai-transformation.jpg)

### 《构建人机共生的 Agentic Workforce》肖然

![Agentic Workforce 报告](/images/2026/10/24/agentic-workforce.jpg)

![Agentic Workforce 报告现场](/images/2026/10/24/agentic-workforce-2.jpg)

![Agentic Workforce 报告资料](/images/2026/10/24/agentic-workforce-3.jpg)

![Agentic Workforce 报告资料](/images/2026/10/24/agentic-workforce-4.jpg)

![Agentic Workforce 报告资料](/images/2026/10/24/agentic-workforce-5.jpg)

![Agentic Workforce 报告资料](/images/2026/10/24/agentic-workforce-6.jpg)

![Agentic Workforce 报告资料](/images/2026/10/24/agentic-workforce-7.jpg)

![Agentic Workforce 报告资料](/images/2026/10/24/agentic-workforce-8.jpg)

## 中午

Funny fact：在场的都是黑色程序员居多。

![会场里的程序员](/images/2026/10/24/programmers.jpg)

之后是圆桌 panel。

![圆桌 panel](/images/2026/10/24/panel.jpg)

还有午餐。

![午餐](/images/2026/10/24/lunch-1.jpg)

![午餐现场](/images/2026/10/24/lunch-2.jpg)

![午餐](/images/2026/10/24/lunch-3.jpg)

Funny fact：旁边是天美王者的 logo。

![天美王者 logo](/images/2026/10/24/tencent-games-logo.jpg)

![天美王者展位](/images/2026/10/24/tencent-games-logo-2.jpg)

以及阿里云。

![阿里云展位](/images/2026/10/24/aliyun-booth.jpg)

![阿里云展位](/images/2026/10/24/aliyun-booth-2.jpg)

随便找了个地方做笔试：

![做笔试](/images/2026/10/24/exam.jpg)

## 下午的分会场

下午的分会场随便听了下。

![下午分会场](/images/2026/10/24/afternoon-session.jpg)

选了个有意思的听了下，但是感觉技术人还是打不好这种语言类型的。

![编程语言相关分会场](/images/2026/10/24/programming-language-session.jpg)

以及一个 Agent 的讲座。

![Agent 讲座](/images/2026/10/24/agent-session-1.jpg)

![Agent 讲座现场](/images/2026/10/24/agent-session-2.jpg)

![Agent 讲座资料](/images/2026/10/24/agent-session-3.jpg)
