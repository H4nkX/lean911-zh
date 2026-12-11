# Lean 911 — Episode 9: What Happened to the “Fast” in Fast Food?（中英对照）

**播客：** Lean 911　|　**主讲：** Mark DeLuzio（Lean Horizons 总裁兼 CEO，丹纳赫业务系统首席架构师）
**时长：** 约 25 分 30 秒　|　**字幕条目：** 254 条

> 英文侧保留口语原貌（已修正人名与术语：DeLuzio / Ray Kroc / Christopher Reeve / takt time / make to stock / make to order / heijunka / FIFO 等），中文为人工翻译，按段落对照。
> 时间轴来自语音识别分段，长句按句号切分、时间按字数比例分配。

---

## [00:00:05] 片头

Thanks for tuning in to the Lean 911 podcast where you'll have a voice directly from the gemba. I will rely on my three decades of lean successes as well as my failures to answer your most challenging questions regarding your lean transformation. I'm your host DeLuzio, President and CEO of Lean Horizons Consulting and the principal architect of the Danaher business system. Looking forward to your questions. Now let's go to the gemba. Hi. my name is Mark DeLuzio. Welcome to episode nine. Of the Lean 911 podcast.

欢迎收听 Lean 911 播客——在这里，你能直接听到来自现场（gemba）的声音。我会用自己三十年的精益成功经验，也包括失败教训，来回答你在精益转型中最棘手的问题。我是主持人 Mark DeLuzio，Lean Horizons 咨询公司总裁兼 CEO，也是丹纳赫业务系统的首席架构师。期待你的提问。今天我们就走到现场去。嗨，我是 Mark DeLuzio。欢迎来到 Lean 911 播客第九集。

---

## [00:00:38] 像魔方那集一样，走出商业世界

Like the Rubik's Cube episode that I did previously, I want to kind of take you outside the realm of business, if you will, in a way, maybe outside the realm of manufacturing and actually I. Talk to you about. McDonald's. I think everybody on this podcast understands what McDonald's is. It's everywhere.

像我之前讲魔方的那一集一样，这次我想把你带出商业领域——某种意义上，也带出制造业——然后跟你聊聊麦当劳。听这档播客的人都知道麦当劳是什么。它无处不在。

---

## [00:01:00] 几周前在印度，还是吃了麦当劳

I was just in India a couple of weeks and believe it or not, I ate at McDonald's.

几周前我刚去过印度，你信不信，我在麦当劳吃了饭。

Which was kind of neat, no hamburgers, but they had a lot of chicken entrees and.

挺有意思的——没有汉堡，但有很多鸡肉类产品。

I want to use an outside reference. To kind of get across a couple of points about how to think about that from a lean perspective, so when I was a child, my father used to take us in the back of his, uh, his mercury.

我想借一个外部的参照，把几个观点讲清楚：怎么从精益的角度去看这件事。我小时候，父亲常把我们放在他那辆墨丘利旅行车的后座——

Turquoise wood paneled mercury station wagon we used to pile in the back of his car with all my friends.

青绿色、带木纹饰板的墨丘利旅行车。我们一群朋友全挤在后头。

---

## [00:01:38] 小时候一年去两三次麦当劳，那是件大事

And every couple, three times a year we'd go to McDonald's and there was only one in our local area where I grew up in Connecticut, and it, it was an absolute treat. I thought I died and went to heaven when I had two McDonald's hamburgers, French fries, and their, uh, chocolate or vanilla shake, right? It was like the treat of a lifetime. And of course, we all grew up with McDonald's and as they, you know, populated across the, the, the states and also around the globe, it became a very big household name, very successful franchise.

每年有那么两三次，我们会去麦当劳。我长大的康涅狄格州那一片只有一家店，那简直是天大的享受。吃到两个麦当劳汉堡、一份薯条，再来一杯巧克力或香草奶昔，我感觉自己上了天堂，对吧？那简直是一辈子难忘的待遇。当然，我们是伴着麦当劳长大的。随着它在美国各州、乃至全球铺开，它成了一个家喻户晓的名字，一个非常成功的加盟体系。

So I don't want to disparage McDonald's here because I am critical of how they changed their business model, and I'll talk about that in a minute from a lean perspective, and I see a lot of this happening with a lot of companies as well.

所以我在这里不是要贬低麦当劳。我只是从精益的角度，对他们改变商业模式的做法有批评意见，稍后我会讲。而且我看到很多公司也在犯同样的问题。

---

## [00:02:24] 就从点一个汉堡的顾客体验说起

So what I want to talk about is just the customer experience about ordering a hamburger.

我想谈的，就是"点一个汉堡"这件事上的客户体验。

So how do you order a hamburger? Well, in the old days, if you're as old as I am, you used to be able to walk up to the counter.

你怎么点汉堡？过去——如果你跟我一样老——你可以走到柜台前，

Used to tell the clerk, you know, geez, I want two hamburgers, a fry and a and a coke or a, you know, whatever.

跟店员说：天哪，我要两个汉堡、一份薯条、一杯可乐，或者随便什么，

Milkshake. She take your money, turn around, grab a bag, put the stuff in and you were gone.

一杯奶昔。她收你的钱，转身拿个袋子，把东西装进去，你就可以走了。

---

## [00:02:52] 现在点餐：自助点餐机其实不慢

There was no waiting right now. What happens today?

根本不用等。那现在呢？现在是什么样？

You. Go up to the counter. You order. Now they have these kiosks, by the way, which I do like, okay, because you can get the order, right? Especially when you got like three grandkids and the rest of your family and you're trying to order for everybody, right? So you don't have to remember what the heck is going on, but anyway, you order and then they give you a ticket and you have to wait, why is that? Well, in the old days. It used to be a make to order, I mean, I'm sorry, a make to stock type of environment where they had the inventory on hand.

你走到柜台前，点单。顺便说，现在他们有自助点餐机，这个我倒是喜欢——尤其当你带着三个孙辈、还有一大家子人，要替所有人点餐的时候，对吧？你就不用记着谁要什么了。总之，你点了单，然后他们给你一张小票，你得等着。为什么会这样？因为在过去，那是一个"按库存生产"（make to stock）的环境——抱歉，说错，是"按库存生产"，货就备在那儿。

---

## [00:03:27] 库存就在那儿等着你

They have the inventory sitting there waiting for you. And all she had to do was turn around, grab it, put it in a bag, and you were gone. Now everything's make to order. They went from a completely make to stock environment to make to order. Now one might argue, well geez, you know mark, the products are more complex now and they are there's, I went on their website, there are 11 different types of hamburgers that you can order at McDonald's. So much for Ray Kroc's simplicity that he wanted in terms of his business model.

库存就摆在那儿等你。她要做的只是转身、拿起来、装袋，你就走了。现在全变成"按单生产"（make to order）了。他们从一个彻底的按库存生产环境，转成了一个按单生产环境。有人可能会说：天哪 Mark，现在产品复杂多了。确实——我上过他们的网站，麦当劳能点的汉堡有 11 种。雷·克洛克当年追求的那种"简单"，到此为止了。

---

## [00:03:56] 克洛克要是看到今天，会从墓里翻过来

Ray Kroc, of course, was the founder of McDonald's and I think he'd roll over his grave right now if you saw the product profile, but anyway.

雷·克洛克当然是麦当劳的创始人。我觉得他要是看到今天的产品组合，会在坟里翻身。

So it's very difficult to stock all of that and I got to believe that somebody along the lines from McDonald's came along and said, geez, we're throwing out all this food because it has a shelf life every couple of hours, you got to get rid of it I remember again as a, as a high school student, we had two, two of our friends manage one of our local McDonald's. We used to go there at like midnight. And we knew they were going to throw out a bunch of stuff, and we'd go there and they'd give it to us and we'd eat for free and we had all this great food and that's, you know, I don't see that happening today anymore, I mean, that was a.

所以要备齐所有这些库存非常困难。我相信麦当劳内部有人提出来：天哪，我们扔掉了大量食物，因为每几个小时就到保质期，必须处理掉。我又想起，我读高中时有两个朋友在当地一家麦当劳当经理，我们常半夜过去。我们知道他们要扔掉一堆东西，就过去，他们给我们，我们白吃，吃到一堆好东西。这种事现在看不到了。那是

Back in the, uh, in the seventies, and that was American graffiti, right?

七十年代的事，那会儿就是《美国风情画》那个年代，对吧？

---

## [00:04:41] 时代变了，但变的到底是什么

And times have definitely changed in a lot of different respects, but again, we knew that they were going to throw this food out and that we were going to be able to, uh, to, uh, to to feast on it that at at midnight when, uh, you know, when McDonald's closed. So. So somebody along the line came along and said, hey, we spend a lot of money on this food, we need to throw, we need to stop that and and stop all this waste well, there are a couple problems with that. Yeah, you can argue that because of the product proliferation, it became extremely difficult to be a strict make to stock environment.

时代在很多方面确实变了。但还是那句话，我们知道他们会把这些食物扔掉，而我们能在午夜麦当劳打烊时去大吃一顿。所以。于是有人站出来说：嘿，我们在这些食物上花了很多钱，必须停止，必须杜绝这种浪费。这话听着没问题，但其中有几个问题。是的，你可以说：因为产品线不断扩张，要严格维持按库存生产变得极其困难。

Okay, fine. However, the.

好，这点我认。但是，

---

## [00:05:16] 真要一路做到 100% 按单生产吗

Did it have to go to a hundred percent make to order environment? That's the real question even with the product profile that that exists today. All the different complexities. So I say no, I say no, they didn't have to do that now I do, uh, my suspicion was confirmed because I talk a couple, a couple of lean people at McDonald's, uh, over the last couple of years and they did confirm that there's a big cost focus at McDonald's to try to drive down cost.

真的非要走到 100% 按单生产吗？这才是真正的问题——即便以今天的产品结构来看，即便有这么多复杂性。我的回答是：不，他们没必要那么做。而且我的怀疑得到了证实——过去几年我跟麦当劳的几位精益人士聊过，他们确认麦当劳内部有很强的成本导向，想方设法压成本。

---

## [00:05:47] 那时候，精益办公室居然归财务主管管

And as a matter of fact, the lean office at that time, I don't know about today, but it reported into the treasurer. And I I've never ever heard the lean office reporting into a treasurer, but anyway, it did so big cost focus and if you think about the mantra of safety, quality, delivery and cost.

事实上，当时那个精益办公室——现在怎样我不知道——是向财务主管（treasurer）汇报的。我从没听说过精益办公室向财务主管汇报。总之就是这样，很强的成本导向。你想想"安全、质量、交付、成本"这个信条——

If you do safety, quality and delivery right, you get cost and it's usually a byproduct, but this seemed to be more of a cost, cost, cost, cost model where the lead time now was pushed back to the consumer waiting off to the side with the little ticket waiting for your number to be called, okay? That's a delivery issue in some sense, it's a quality issue, so, so if you look at that, you say to yourself, well, geez. I'm waiting now because they want to save cost and they become more complex so the question now is, is, is it still fast food, right?

如果你把安全、质量、交付做对，成本自然会来，通常是副产品。但这里看起来更像是"成本、成本、成本、成本"的模式：交期被推回给消费者，让你拿着小票站在旁边，等叫号，对吧？从某种意义上说，这是交付问题，也是质量问题。所以你看这件事，就会想：天哪，我现在要等，是因为他们想省成本，同时产品又变复杂了。那么问题来了：它还叫"快餐"吗？

---

## [00:06:38] 这还能叫「快」餐吗

Can you really say it's fast food anymore? Even at the drive thru, many times you get to, you get pushed aside saying go wait in that little parking area, they reserve areas for people to park because they can't fill your order fast enough. They already know that they're already planning for the waiting time for their customer by creating these parking spaces, right? And by the way, it's not just McDonald's, I don't mean to be picking on McDonald's, I'm just using that because it's the most common, common thing that we, we know.

你还能管它叫快餐吗？就算在得来速（drive-thru）车道，很多时候你也会被分流出去："请到那边的小停车区等。"他们专门划出区域让人停车，因为他们来不及做完你的订单。他们已经在为顾客的等待时间做规划了——靠的就是划这些停车位，对吧？顺便说，我不是只针对麦当劳。我拿它举例，只是因为它最常见、我们最熟悉。

So, so that was. Then and this is now and and you know when you look at um.

所以，那是"从前"，这是"现在"。你去看

---

## [00:07:18] 从一个极端走到另一个极端

How they changed, I see this a lot in companies where they go from one end of the spectrum to the other. Right? A new CEO comes in, that's a centralized organization, we're going to decentralize. WHY? Because The CEO kind of has to put their mark on things, right? Or vice versa. We decentralize, we're going to centralize, right? Uh, in this case, we're going to go from make to stock. Completely make to order and I think what was wrong there was the fact that they.

它们是怎么变的——我在很多公司都看到这种情况：从一个极端荡到另一个极端。对吧。新 CEO 上任：这是一家集权组织，我们要分权。为什么？因为 CEO 总得在某些事情上留下自己的印记，对吧。或者反过来：我们原来是分权的，现在要集权，对吧。在这个案例里，就是从按库存生产彻底转成按单生产。我认为问题在于：他们

They, they, they needed a hybrid approach in terms of how they treated their customers and their, their customer orders. I'll talk about that in a minute. So safety, quality, delivery costs, the question you got to ask yourself is, are you compromised in delivery? Perhaps quality for a cost objective? All right, um.

本该采用一种混合模式——区别对待不同的客户和不同的客户订单。这个我稍后讲。所以回到安全、质量、交付、成本：你要问自己的是——你有没有为了成本目标而牺牲交付？甚至牺牲质量？好。

Let's talk about cell design basics when if you look back in McDonald's and you look back in the kitchen, very tight, not a lot of room and you know that when you have a certain cycle time for a product.

我们谈谈单元设计的基本原理。回头看麦当劳的厨房，空间非常局促，没多少地方。而当一个产品有特定的周期时间，

---

## [00:08:23] 拿汉堡举例：一次一个地做

Let's say make it a hamburger. And you've got a certain takt time, it's going to determine, you divide that out, it's going to determine fundamentally that.

比如做一个汉堡，再有一个特定的节拍时间，一除就能算出、从根本上决定——

That um. How many people are you going to need back there? It's really hard to flex up and down in that small space and it's not laid out appropriately for that, so that's one problem, the whole.

决定后厨需要几个人。在那么小的空间里，要灵活地增减人手非常困难，布局也不支持这么做。所以这是一个问题——整个单元设计。

---

## [00:08:44] 单元设计与标准作业：节拍怎么算

Cell design. Is perhaps an issue that we got to look at, but even above and beyond that, you look at the whole sheet music of standard work now, you know, a lot of times I get pushback from potential clients that this as they say, well, you know, we can't do standard work. Because we're cyclical you. Well, tell me, what business isn't cyclical? Every single business has some level of cyclicality. Now McDonald's, I can argue, is cyclical during the day. 12o'clock noon is a lot different than 330 in the afternoon, so they have cyclicality during the day, which suggests that your takt time needs to be calibrated to that specific period of time.

单元设计，或许也是我们要检讨的问题。但比这更重要的，是整套"标准作业的乐谱"。很多时候潜在客户会反驳我说："我们做不了标准作业，因为我们的业务有周期性。"那我问你，哪个行业没有周期性？每一家企业都有某种程度的周期性。而麦当劳，我可以说，是在一天之内有周期性。中午 12 点和下午 3 点半完全是两回事。所以他们在一天内是有周期性的，这就意味着你的节拍时间要按那个具体时段的

---

## [00:09:26] 需求曲线：11 点到 1 点的高峰

Of demand so maybe from, I don't know, 11o'clock to to 132o'clock you have to calibrate your takt time there and man appropriately to avoid waiting time and, and, and make your deliveries and all that and maybe at at two o'clock, 230 maybe it, you know, you, you, you, you change your shifting your, your, your manpower and all that.

需求来校准。也许从 11 点到 1 点半，你得按那个时段校准节拍、配足人手，避免让顾客等、保证按时交付；到了两点、两点半，你再调整班次和人力。

And the real question you have to ask yourself is, okay, so there's wait time, right? How many people don't go to a fast food environment because it's not fast anymore. And I see the big lines. And they don't want to wait, they don't have time to, they have a half an hour for lunch. So how does focusing on cost.

而你必须问自己的真正问题是：好，现在有等待时间，那么有多少人因为"快餐不再快"而干脆不去快餐店了？我看到那些排队长龙。人们不想等，也没时间等——午餐只有半小时。那么，专注成本

---

## [00:10:04] 还有复杂度与人工成本

And also complexity. Drive. Lack of revenue, that's a big cost of poor quality that a lot of people don't think about when they have long lead times. It's something that gets missed all the time when cfos do their math to figure out we should move this product To China. And then have another four weeks of shipping on the water that elongates your lead time and you lose market share because your lead times are are short, all to save that one. You know, dollar of of labor. Which by the way, many companies, you know, your labor costs are ten, twelve, thirteen percent of total, so why the heck are you going To China?

再加上复杂度，是怎么导致收入流失的？这是劣质成本里很大的一块，很多人在交期变长时根本想不到。这一点在 CFO 算账时总被忽略——他们算出来"这个产品该搬到中国去做"，然后海上还要多漂四周，把交期拉长，而你因为交期长而丢掉市场份额，省下的只是那一点点人工费。顺便说，很多企业的人工成本只占总成本的 10%、12%、13%，那你到底为什么非要去中国？

Why are you actually going To China? And then elongate your lead times. If you're saying you're doing lean, it makes no sense to me at all. Anyway, subject for another day.

你到底为什么要去中国？然后把交期搞长。如果你说自己是在做精益，这在我看来完全说不通。总之，这是另一个话题。

So standard work, if you look at it is, is, it was really key and, and so how do you think about standard work from the respect of takt time? takt time again is just, and I have a whole session on takt time, but uh, and another podcast, takt time is the rate that you need to produce to meet your customer demand. It's as simple as that. So I've got a simple example here, let's just say between 11 and two pm it's180 minutes, let's say that's your busy period at McDonald's and let's just argue that you have to make 450 sandwiches.

所以标准作业——回头看，它真的是关键。那你怎么从节拍时间的角度来理解标准作业？节拍时间再说一遍，我有一整节课专讲这个，还有另一期播客——节拍时间就是为了满足客户需求、你必须达到的产出速率。就这么简单。我这里有个简单的例子。假设晚上 11 点到凌晨 2 点是 180 分钟——就说这是麦当劳的高峰期——再假设你必须做 450 个三明治。

---

## [00:11:23] 别纠结做哪种三明治

Now let's not get hung up on which kind of sandwiches at this point. But. And there's ways to handle that which is above and beyond what this podcast is about.

这里先不纠结是哪几种三明治。处理办法是有的，但那超出了这期播客的范围。

And so if I take my 450 sandwiches divided into 180 minutes, I come out with the fact that I've got to make a sandwich every 24 seconds.

那么用 450 个三明治除以 180 分钟，得出的结论是：我每 24 秒就要做出一个三明治。

And if it takes me a hundred and twenty seconds to make a sandwich, I divide that by 24 that means I need five people. I need five people in a flow type environment. To make the demand for that period of time from 11o'clock to two o'clock.

而如果做一个三明治要 120 秒，用 120 除以 24，意味着我需要五个人。在流动式的作业环境里，我需要五个人，才能满足 11 点到 2 点这个时段的需求。

---

## [00:11:58] 现场很乱、产品混在一起

Right now I know it's not all that clean, I know there's a lot of product mixed things in there and all this variability, which I'm going to get to in a minute because one of the problems I think they've done is they didn't segment their their demand.

当然我知道实际情况没这么干净，里面有大量产品组合和各种波动。我马上会讲到——因为我认为他们犯的一个问题，就是没有做需求细分，

To look at what could be standard and what could be kept in stock. Believe it or not, I've asked clients to put stock in place, inventory in place, that not only would reduce their lead time to the customer, but reduce their total inventory investment overall.

没有去看哪些是可以标准化的、哪些是可以备库存的。你信不信，我曾经让客户把库存建起来——不仅缩短了对客户的交期，还降低了整体库存投入。

To just move that inventory. To different parts of completion, if you will, that will end up reducing lead time to the customer and when that happens you almost always create additional market share in because you're the better guy. You're the better guy. I've canceled many orders because the long lead times.

只是把库存挪到"完工的不同阶段"而已，最终会缩短对客户的交期。而一旦做到这一点，你几乎总能多拿到市场份额，因为你是更好的那一家。你是更好的那一家。我因为交期太长取消过很多订单。

Right. The chair I'm sitting in right now, I got in three days. The company I ordered it from was going to take three months. Guess what? I canceled that three month order and I ordered this chair here and I got it and I'm happy with it by the way. Okay. So, so this is the kind of thing that you have to think about. What does the impact of lead time have on growth. And how many people are not standing in the McDonald's line anymore because they don't have the time. And we're in an Amazon type of world where time is valuable and everybody is, is worth, is, is conditioned to get instant gratification.

对吧。我现在坐的这把椅子，三天就拿到了。而我原本下单的那家公司要三个月。你猜怎么着？我把那三个月的订单取消了，改成订这把椅子，拿到了，而且我很满意。好。所以，这类事情是你必须思考的。交期对增长的影响到底是什么？还有多少人不再排麦当劳的队，就因为他们没时间？我们处在一个亚马逊式的世界里——时间很值钱，所有人都被训练成要即时满足。

---

## [00:13:24] 早上八点下单，中午来取

Order it at eight o'clock in the morning. It's there at noon, right on your doorstep from Amazon, right? Crazy Domino's Pizza, that was a whole business model. They didn't sell pizza, they sold time and convenience. Right.

早上八点下单，中午就到了，就在你家门口，亚马逊，对吧？还有达美乐披萨，那简直是疯狂的商业模式。他们卖的不是披萨，卖的是时间和便利。对吧。

---

## [00:13:36] 看麦当劳：哪些是库存订单，哪些是特殊订单

So when you look at McDonald's. What are the things they could do from a make to order versus the make to stock? Now, let me take you away from McDonald's for a minute. And talk about a real life example that I've been involved in, and that was a client that made wheelchairs.

所以当你去看麦当劳，在"按单生产"和"按库存生产"之间，他们能做哪些事？现在，让我把你从麦当劳带开一会儿，讲一个我亲自参与的真实案例——一家做轮椅的客户。

So.

那么。

---

## [00:13:55] 轮椅案例：机场那把 vs 超人那把

Anybody who's been to an AirPort or to a hospital has seen the standard classic wheelchair, right? They're usually blue and sometimes they're green. They're just basic wheelchairs, they have wheels, they have handles, they have a seat, and that's it, right. So those basic standard wheelchairs is one type of wheelchair, so let's just call those AirPort wheelchairs, okay. That's the, that's the family, the product family, we'll call it that, AirPort wheelchairs, even though they use them in hospitals.

去过机场或医院的人都见过那种经典的标准轮椅，对吧？通常是蓝色的，有时是绿色的。就是最基础的轮椅：有轮子、有扶手、有个座位，就这样。那种基础标准轮椅是一种类型，我们就叫它"机场轮椅"，好吗。这就是那个产品族，我们姑且这么叫——"机场轮椅"，虽然医院里也用。

---

## [00:14:27] 特殊轮椅：定制的那把

The other type of wheelchair is a very specific type of wheelchair that you would actually need a. A physical therapist. Prescription. For that wheelchair, so in other words if, if you and I, god forbid, would need a wheelchair in that regard, there are thousands of options that we could pick. I might be bigger than somebody, somebody else might have longer legs, wider, whatever my arms length and all that, very unique. And then of all the options that I could pick, I want blue, I want red, I want this type of wheel, I want this kind of cushion, I want, you know, a million options.

另一类轮椅则非常特殊，你实际上需要一位物理治疗师开的处方才能配到。换句话说，如果你我——但愿不会——需要这样一台轮椅，有成千上万个选项可选。我可能比别人块头大，别人可能腿更长、更宽，臂长之类的，非常独特。然后在我能选的所有选项里：我要蓝色、我要红色、我要这种轮子、我要这种坐垫——上百万种组合。

I want to motorize, I don't want to motorize and oh yeah, by the way, if I want to motorize it's five, five motors that I could pick from, so.

我要电动、我不要电动——哦对了，如果要电动，还有五种电机可选。

Any one special order wheelchair. Is so unique you can't make them to stock, there's absolutely no way to do that. So I call this the Superman wheelchair because this particular company. Actually made the wheelchair for Christopher Reeve who was Superman in the movies if you recall.

任何一台特殊订单轮椅都独特到无法备库存，绝对没有办法。我把它叫"超人轮椅"，因为这家公司真的给 Christopher Reeve 做过轮椅——就是电影里的超人，如果你还记得。

---

## [00:15:28] 克里斯托弗·里夫

He fell off a horse and got paralyzed, was paralyzed for life. He died in his fifties from complications, I think from medication related to the fall. So he died young. But a matter of fact, we actually met him once at a hockey tournament up in New York. My son was playing hockey and we got to to see him there in his wheelchair. But anyway, this company made the Christopher Reeve Superman wheelchair. So we called that value stream or that product family the Superman wheelchair. Okay. So we have the AirPort wheelchair and we have the Superman wheelchair.

他从马上摔下来，瘫痪了，终身瘫痪。他五十多岁去世，死于并发症，我记得是和那次摔伤用药有关的并发症。所以他走得很早。事实上，我们有一次在纽约的一场冰球赛上见过他。我儿子当时在打冰球，我们在那儿见到了坐在轮椅上的他。总之，这家公司做过 Christopher Reeve 的"超人轮椅"。所以我们把那条价值流、那个产品族叫做"超人轮椅"。好。所以我们有"机场轮椅"，也有"超人轮椅"。

All right.

好。

---

## [00:15:58] 建议：把一条价值流拆成两条

What I recommended is that this company split their value stream up into two. Because they had, they were making both types of wheelchairs in the same product line.

我给出的建议是：这家公司要把价值流拆成两条。因为他们原来在同一条产品线上做这两类轮椅。

So I said, look, we're gonna have a value stream for, uh, the AirPort wheelchairs, and we have a value stream for the special order, truly special order Superman wheelchairs. And let me, let me take a minute now, just talk about what this whole special order thing is, I don't know how many companies I've met.

我说：这样，我们给机场轮椅建一条价值流，再给特殊订单——真正的特殊订单"超人轮椅"建一条价值流。现在让我花一分钟讲讲"特殊订单"到底是怎么回事。我见过多少家公司

That said, oh yeah, we only make to order. Oh yeah, okay, you make you make ballpoint pens.

说："哦对，我们只做按单生产。"哦对，好——你们做的是圆珠笔。

---

## [00:16:36] 填的是同一张单、同一支笔

And I know you get an order form, but the're the same darn pen. All right? So it's not a special order, it's a pen. You might make blue ones, black ones, red ones, green ones, okay, I got that. But they're not special order, they're not configured to order.

我知道你会收到一张订单，但做出来的还是同一支笔。对吧？所以那不是特殊订单，那是一支笔。你可能做蓝的、黑的、红的、绿的，好，我认。但它们不是特殊订单，不是"按配置生产"。

Yeah, you're filling an order, but it's not a special order, it's a stock order, so. You know the AirPort wheelchair would be a stock order, they only had a few SKUs on those, there weren't a lot of products to choose from on that one the Superman wheelchair that truly is a make to order so how do we treat that? We said okay well it we created a finished goods. Of AirPort wheelchairs, okay. And every time we pull from that, it send a signal to the assembly cell and we did heijunka level scheduling and all that good stuff.

对，你在履行一张订单，但那是库存订单，不是特殊订单。机场轮椅就属于库存订单——它们只有几个 SKU，没多少可选项；而超人轮椅是真正的按单生产。那怎么处理？我们说：好，我们为机场轮椅建一个成品库存。机场轮椅的成品库存，好。每当从那里取走一台，就给总装单元发信号，我们还用了 heijunka 均衡排产那一套。

---

## [00:17:24] 从总装一路拉到下料、喷涂：按单拉动

And we actually pulled from assembly all the way from fabrication, through paint, all the way through sub assemblies, all the way into the final assembly process, into packing, and then back into into the warehouse. That was easy to do because they were the same units, they were stock keeping units of the AirPort wheelchair.

而且我们真的从总装一路拉动——从机加工、喷涂、各子装配，一直到总装、包装，再回到仓库。这很容易做，因为它们是同一批单位，是机场轮椅的库存品。

So there's no special customization on those, they're all blue for whatever reason and uh, and so that was it, okay, pretty simple, pretty straightforward. When it when it came to the Superman wheelchair. Whole different story. We can't pull from final assembly.

它们没有特殊定制，全都是蓝色——不知道为什么——就这么简单，很直接。但到了超人轮椅，完全是另一回事。我们不能从总装拉动。

---

## [00:17:59] 「为什么我们还不知道轮椅长什么样」

You want to know why we don't know what the wheelchair is going to look like yet, because because so so the order actually had to go all the way back to the beginning of the process, that fabrication where they actually welded and fabricated the tubes that were specially unique to the person for that wheelchair. So in other words Christopher Reeve might needed an 18 inch bar under his seat, and he might have needed a 22 and one eighth bar for his legs or whatever it is and those special unique. Characteristics were unique to Christopher Reeve only okay, so once that wheelchair got fabricated the.

你知道为什么吗？因为那时候我们还不知道这台轮椅会长什么样。所以订单必须一路回溯到流程的最前端——机加工，那里要焊接并加工专门为这个人定制的管件。换句话说，Christopher Reeve 可能需要在座位下面一根 18 英寸的横杆，腿部可能需要 22 又 1/8 英寸的横杆，诸如此类。这些特殊的尺寸只属于 Christopher Reeve 一个人。所以一旦这台轮椅完成机加工，

We use FIFO lanes and that's a whole another subject for another day as another thing that gets misused in in lean is FIFO lanes versus Kanban, but we use FIFO lanes to drive into paint. And then from paint all the way through and and and and it went that way right so so totally different production process, totally different inventory management process in the same building for a wheelchair except for you had two fundamental families a wheelchair, so so what does this all mean for oh by the way when I get through assembly I.

我们用的是 FIFO 通道——顺便说，这又是另一个话题：精益里 FIFO 通道和看板经常被误用——我们用 FIFO 通道把它推进喷涂。然后从喷涂一路往下走，就是这样。所以同一个厂房里，两类轮椅的生产流程、库存管理流程完全不同——只是因为你有两个根本不同的产品族。那么这一切对

---

## [00:19:06] 那把轮椅发给了里夫

That wheelchair got shipped to Christopher Reeve, or whoever that wheelchair was for. Didn't go to stock. It was unique. So. What does that mean for McDonald's?

顺便说，这台轮椅从总装出来，就直接发给 Christopher Reeve——或者是给谁就发给谁。不进库存。它是独一无二的。所以。这对麦当劳意味着什么？

---

## [00:19:15] 麦当劳哪些能做库存、哪些必须按单

When you think about McDonald's, there are certain parts of their product line that can be make to stock. For example, hamburgers, okay. Um. Some other aspects, maybe Filet-O-Fish, I don't know what the demand would be on those if they're really low, might not be worth doing it, but my guess it would be, right? So with 11 types of hamburgers, you got to know that the hamburger patty itself could be a make to stock item in the semi, you know, finished goods area or sub assembly area if you will.

想想麦当劳：他们产品线里的某些部分是可以按库存生产的。比如汉堡，对吧。嗯。还有些别的，比如麦香鱼，我不知道它的需求有多大——如果需求真的很低，可能不值得做库存，但我猜应该是值得的，对吧。所以，即便有 11 种汉堡，你也该知道：汉堡肉饼本身可以做成按库存生产的半成品，放在半成品区或者子装配区。

---

## [00:19:47] 不要酸黄瓜之类的特殊要求

Now there could be some very special things going on because somebody doesn't want pickles, somebody else only wants one thing of cheese or you know, whatever it is, somebody doesn't want onions, so that's a make to order type of thing, but you can actually manage a. Those two parts of the kitchen as separate factories. Okay, in a pull system coming from the make to stock into the customization part of the factory where not every single thing is treated as a special order.

当然会有一些很特殊的情况——有人不要酸黄瓜，有人只要一片芝士，有人不要洋葱——那属于按单定制的部分。但你完全可以把厨房的这两个部分当成两家独立的工厂来管：一个从按库存生产区向定制区拉动的拉动系统，而不是把每一样东西都当特殊订单处理。

If every single hamburger that gets, uh, let's say 80% of your hamburgers are just your standard hamburger, that never changes, well why am I making that as a special order? Why am I treating that as a special order.

如果每一个汉堡——比如你 80% 的汉堡就是标准汉堡，永远不变——那我为什么要把标准汉堡当特殊订单做？我为什么把它当特殊订单？

---

## [00:20:25] 要考虑变质与新鲜度

And look, I know you've got to understand spoilage and making sure things are fresh and, and all that stuff.

当然，我明白你得考虑食物变质、要保证新鲜这些事情。

But my whole point is that you can't go from one end of the spectrum to another. This is why the customers now, even if you order two hamburgers and a French fry and a milkshake, just like I did when I was a kid. I have to wait for it now. Because they treat it as a special order.

但我的核心观点是：你不能从一个极端荡到另一个极端。这就是为什么现在的顾客，即便只点两个汉堡、一份薯条、一杯奶昔——就像我小时候那样——我现在也得等。因为他们把它当成了特殊订单。

So you see looking and I've come across a lot of companies like the wheelchair company that really has a.

所以你看，我遇到过很多像那家轮椅公司一样的企业，它们实际上有

---

## [00:20:57] 两种动物：其实是两种产品

Two different animals there, they have two different types of products even though they may look the same, they're both wheelchairs, but two different types of products that, that really need to. Be treated differently from an inventory management perspective and from a production scheduling and a production management perspective, okay? So, so this is kind of what we're talking about here, right? This is why I think fast food at McDonald's. Is no longer really, you know, all that fast. Which I think is, is a problem for them, so, so.

两种完全不同的东西：两种不同类型的产品，虽然看起来一样，都叫轮椅，但确实需要在库存管理上、在生产排程和生产管理上用不同的方式对待，明白吗？所以，这就是我们在这里谈的东西，对吧。这就是为什么我认为麦当劳的快餐已经不那么"快"了。我认为这对他们是个问题。

---

## [00:21:30] 库存与按单，两条价值流都要看

We need to look at both make to stock, make to order. Hopefully you can reduce complexity, you know, you got to really ask the marketing people at McDonald's, why do you have 11 types of hamburgers? I think again, Ray Kroc would probably have a little bit of a problem with that and, and, and I, I guess. The final the final note here before we close. I firmly believe that if a company.

所以，我们必须同时看"按库存生产"和"按单生产"。希望你能降低复杂度。你真该去问问麦当劳市场部的人：为什么要有 11 种汉堡？我觉得雷·克洛克对此大概会有意见。在收尾之前，最后再说一点。我坚信：如果一家公司

Has a strategy of profit maximization. Only through a maniacal the.

把利润最大化的战略，只建立在一种近乎偏执的、

---

## [00:22:03] 只盯降本，利润和成本都拿不到

Singular focus of reducing costs, they will get neither profits or reduced costs.

单一的成本削减焦点上，那么它既得不到利润，也降不下成本。

They will decline their business, they will impede growth. And they will end up continuing to try to cut their way to prosperity, and you cannot cut your way to prosperity.

他们的业务会衰退，增长会被抑制，最后只能不断地"靠砍成本砍出繁荣"——而你不可能砍出繁荣来。

Sorry, all you accountants out there that might think you can', you can't, okay? You've got to grow your business in a profitable, profitable way.

抱歉，外面那些会计可能觉得自己能做到——你做不到，明白吗？你必须以盈利的方式把生意做大。

---

## [00:22:31] 背离了安全-质量-交付-成本的次序

Right? So. Walking away from the safety, quality, delivery costs hierarchy.

对吧。所以说，背离"安全、质量、交付、成本"这个层级，

To a strictly cost, cost, cost, cost and by the way, nobody would admit that they're doing that, but when you look at the behaviors, they are I've seen it so, so, so many times okay. And they pay lip service to the rest of the equation. So. I want you to think about that and again, I'm, what I'm trying to do is just to take. Take. McDonald's. And look at it, not through the childhood lens that I had as a kid in the back of my father's wood panel, turquoise mercury station wagon, okay. With no seat belts, by the way. And, and, and look at it from a lean perspective.

转成纯粹的"成本、成本、成本、成本"——顺便说，没人会承认自己在这么干，但你看他们的行为，就是这样。这种情况我见过太多次了。他们对等式里其他部分只是口头敷衍。所以。我希望你想想这一点。我想做的，其实就是把麦当劳拿来看——不是透过我童年那副滤镜，不是坐在父亲那辆木纹饰板、青绿色墨丘利旅行车后座上的那个我。顺便说，那车还没有安全带。而是从精益的角度去看它。

That's how I look at things now, by the way, I still love McDonald's.

顺便说，我现在就是这样看事情的。但我依然爱麦当劳。

---

## [00:23:22] 我还是记得小时候汉堡的味道

I know sometimes it's not healthy for you, but it still brings me back to the back of my father's car, his station wagon. Every time I bite into one of those hamburgers, I think about that. And it's iconic. It's an American invention. And. Ah, it's still special to me. McDonald's is still very special to me, but you know, IIII think they they kind of.

我知道它有时候不健康，但它总能把我带回父亲那辆旅行车的后座。每次我咬下一口那种汉堡，我就会想起那些。它是一个符号。它是美国人的发明。而且，它对我来说仍然很特别。麦当劳对我来说仍然非常特别。但你知道，我觉得他们

---

## [00:23:45] 麦当劳在产品线管理上走错了方向

Took the wrong turn here in this regard in terms of handle how they handle their whole production and product strategy so sometimes simpler is better, right I. So. I want to leave you with a quote. That Ray Kroc had who' is the founder of McDonald's. And by the way, he bought McDonald's. From some, from someone I can't remember who and created this whole, this whole, this whole uh, um.

在这方面走错了路——他们处理整个生产和产品战略的方式。所以，有时候简单一点更好，对吧。所以，我想用一句话结束。这是雷·克洛克说的，他是麦当劳的创始人。顺便说，他是从别人手里买下麦当劳的——我记不清是谁了——然后创造了整个

Industry of of fast food, right. He said. Direct quote from.

快餐行业，对吧。他说——原话是：

If you work just for money. You'll never make it. But if you love what you're doing.

"如果你只为钱而工作，你永远成不了事。但如果你热爱你做的事，

---

## [00:24:28] 克洛克那句：把顾客放第一位

And you always put the customer first. Success. Will be yours. I'll leave you with that, my name is Mark DeLuzio. President and CEO of Lean Horizons Consulting. Principal architect of the Danaher business system. I hope this was fun for you to, you know, get out of the business world and put your head into something that we all know which is an American iconic company. They're a great company.

而且永远把顾客放在第一位，成功就会属于你。"我就用这句话收尾。我是 Mark DeLuzio，Lean Horizons 咨询公司总裁兼 CEO，丹纳赫业务系统的首席架构师。希望这一集对你是种乐趣——跳出商业世界，想想一家我们都熟悉的美国标志性公司。他们是家了不起的公司。

---

## [00:24:56] 收尾：祝他们一切顺利

I wish them the best and.

我祝他们一切顺利。

Go have a hamburger on me thanks bye bye thanks for listening to the Lean 911 podcast. I'll be happy to address your questions or feedback on future episodes email me at mark@lean911.com. you can check out our other episodes by visiting our website at lean911.com or our YouTube channel, wherever you listen to podcasts, this is your host Mark DeLuzio.

去吃个汉堡吧，算我请——谢谢，再见。感谢收听 Lean 911 播客。如果你对未来节目有提问或反馈，欢迎发邮件到 mark@lean911.com。你也可以访问 lean911.com 或我们的 YouTube 频道收听其他各集。

---

## [00:25:28] 片尾

Thanks for listening.

谢谢收听。
