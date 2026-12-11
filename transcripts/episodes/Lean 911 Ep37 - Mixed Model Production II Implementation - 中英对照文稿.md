# Lean 911 — Episode 37: Mixed Model Production II · Implementation — 混流生产（下）：实施（中英对照）

**播客：** Lean 911　|　**主讲：** Mark DeLuzio　|　**嘉宾：** Kevin Mathis（Lean Horizons Consulting 董事总经理）
**时长：** 约 45 分 39 秒　|　**段落条目：** 385 条　|　**说明：** 对照文稿，未生成 SRT 字幕

> 英文侧保留口语原貌（已修正人名与术语：Kevin Mathis / Koenigsaecker / Chihiro Nakao / takt time / heijunka / UAW 等）。
> 时间轴来自语音识别分段，长句按句号切分、时间按字数比例分配。

---

## [00:00:05] 片头

Thanks for tuning in to the Lean 911 podcast where you'll have a voice directly from the gemba. I will rely on my three decades of lean successes as well as my failures to answer your most challenging questions regarding your lean transformation. I'm your host Mark DeLuzio President and CEO of Lean Horizons Consulting and the principal architect of the Danaher business system. Looking forward to your questions now let's go to the gemba.

感谢收听精益911播客，在这里你能直接听到来自现场（gemba）的声音。我会凭借三十年在精益上的成功经验，也包括失败教训，来回答你在精益转型中最棘手的问题。我是主持人马克·德卢西奥，精益地平线咨询的总裁兼CEO，也是丹纳赫业务系统的主要设计者。期待你的提问，现在让我们走进现场。

---

## [00:00:29] 第 37 集：混流生产（下）——怎么落地

Welcome to episode 37 of the Lean 911 podcast. I'm Mark DeLuzio. President and CEO of Lean Horizons Consulting and once again I have Kevin Mathis managing director for lean horizons. Uh, Kevin, you talked about mixed model production part one in the last episode, episode 36 and an episode 37 this is part two and we said we wanted to talk about mixed model, uh, production in terms of how to go about. About implementing mixed model and all the things that we need to do. Now just a little summary here, and I'm going to ask Kevin maybe summarize briefly what we talked about in episode 36 but we are going to talk more specifically about implementation.

欢迎收听精益911播客第37集，我是马克·德卢西奥。精益地平线咨询的总裁兼CEO。这次我又请来了凯文·马西斯，精益地平线的董事总经理。凯文，上一集第36集你讲了混流生产（上），这一集第37集是下篇。我们说好要谈混流生产到底该怎么做。谈谈怎么实施混流，以及我们需要做的所有事情。先简单回顾一下。我想请凯文简要总结一下第36集讲的内容，不过这一集我们会更具体地讲实施。

Kevin and I go way back till to the early nineties, late eighties, early nineties and that's1990 by the way, not 1890, yeah and we we worked together at danaher and Kevin was the guy who figured out how to do the first lean, first mixed model production line at one of our divisions called Hennessy that made wheel balancers and, and tire changers and all kinds of cool stuff that had to be, you know, machined and, and assembled and all that good stuff, so, so. Kevin. Why don't you, uh, go back and just a brief. Overview of what we talked about, what is a mixed model, what do we do it and all that, and then we can get more specifically run into the fundamentals of how do you go about doing this.

凯文和我的交情要追溯到八十年代末、九十年代初了——顺便说一句，是1990年，不是1890年。我们当年一起在丹纳赫共事，凯文就是那个琢磨出第一条精益、第一条混流生产线的人，那条线在我们旗下叫亨尼西的事业部，做车轮平衡机、扒胎机，还有各种挺酷的东西，都得经过机加工、装配这一整套流程。凯文。你先带我们回去，简单讲一下。回顾一下我们谈了什么、什么是混流、为什么要做混流，然后我们再具体进入实施的基本原理。

---

## [00:02:10] 上集回顾：什么是混流

Sure, sure, the, the mix model I'm going to talk about today is, is around tire changers, right? So the big, big machine that has an arm, it comes down and breaks the bead on your tire and, and it takes the tire off the rim without damaging your rim and then does the same thing in reverse and put it back on. With which there is several different models. When we think about mixed model, what we're thinking about there is making say three of model a, four model B2 of model c5 of model d, you know, in conjunction with our customer demand.

好的好的。我今天要讲的混流，是围绕扒胎机来讲的。就是那种带一条大臂的大机器，机械臂压下来把轮胎胎唇压开，然后在不损伤轮辋的情况下把轮胎从轮辋上卸下来，再反向操作把它装回去。这种机器有好几个不同型号。说到混流，我们想的是配合客户需求来排，比如做3台A型、4台B型、2台C型、5台D型。

So we're taking the customer demand breaking that down into to daily buckets and mixing that, that rate down the line and a repeatable mix that more closely matches the customer demand. The the opposite of the way, a more traditional way of thinking would be well I'm going to run model a for two or three days and I'm going to run model b for a day, then model c for half a day, then model d for a week, or you know, people would do those in much bigger batches. And the advantage, the advantage of the mixed model was, was really driving around.

也就是把客户需求拆解到每一天，再按这个节奏在线上反复地混着做，形成一个更贴近客户需求的可重复配比。传统思路正好相反：A型我连做两三天，B型做一天，C型做半天，D型做一周，反正就是一大批一大批地做。混流的好处，其实主要围绕几点。

Reducing inventory, being more flexible to meet customer demand. We improve, you know, efficiency in the operation by reduce improving the throughput of process time through the organization. Um, and then you know the responsiveness to the customer is a big deal right there that if if order shifted or there was a mix shift or another issue, we could make it instantly. So it was a, it was a good, good view for how to take care of customers better, how to take care of our people better and then how to take care of you know, the capital better by flowing inventory faster.

降低库存，更灵活地满足客户需求。我们还提升了运营效率，缩短了整个组织的流程时间、提高了产出。再有就是对客户的响应速度，这一点很关键。订单一变、配比一变，或者出了别的问题，我们马上就能调整。所以这是一套很好的思路：更好地服务客户，更好地照顾员工，也让资金周转更快，把资本用得更有效率。

So, so Kevin, you know. I think the notion here is we want to mirror.

凯文，我觉得这里的核心想法是，我们要让自己的生产计划去镜像。

The demand pattern of our customers as closely as possible to our production schedule. Correct, correct, and here we actually, we actually took our, and I think that when we get to implementation and customer demands a bit a big thing to think about how we thought about that, right? But.

尽可能贴近客户的需求模式。没错没错。其实我们当时是把自己的……我觉得讲到实施，客户需求是个很需要琢磨的点，我们当时就是这么考虑它的。不过。

---

## [00:04:33] 先排装车，再排产线

we were able to look at customer demand, build shipping loads so that we could optimize freight and delivery to the customer, and then use that to help us sequence the production line, so that we could could limit the amount of warehouse space and time we had to have in a warehouse. To to cube out trucks and do those things, so we could really transition to a build to order model and sequence it to the real customer demand the delivery step. So. when you when you say real customer demand I did an episode on this earlier about on time delivery Kevin and you know I talked about um.

我们能够看着客户需求去组发货批次，把运费和对客户的交付都优化好，再用这个来给生产线排序，这样就能减少需要的仓库面积和在仓库里待的时间。把卡车装满之类的，这样我们才真正转向按订单生产，再按真实的客户需求和交付节奏来排序。所以。你刚才说真实客户需求，凯文，我之前专门做过一期讲准时交付，我提到过……

So many companies today measure themselves to customer promise date.

现在很多公司衡量自己的标准是给客户的承诺日期。

---

## [00:05:19] 按客户要求日期，不按承诺日期

But at danaher we put an edict in that we had to measure the customer request date. so. even though you're trying to optimize your, your shipping schedules and your freight and all that good stuff, you're still focused on the.

但在丹纳赫，我们下过一道死命令：必须按客户要求日期来衡量。所以。即便你在优化发货计划、运费这些，你关注的仍然是。

The customer requirement in terms of their requested delivery date, is that correct? Correct, correct. That's a driving, that's a driving force under we should probably do another podcast about, you know, sales and operating process, you know, and how you think about your production schedule and the heijunka process and how you, how you plan your load and coordinate with customer demand production. Um. But here we were the, the real foundation was what did the customer want and when? And that helped us push back then to when did we have to ship it to meet that date, which pushed back to when did we need to make it to to make that date, so we're able to synchronize that flow to the date that the customer asks for the product.

客户提出的交付要求日期，对吧？对，没错。这是个很关键的驱动力。这一点我们恐怕得另做一期节目，专门讲销售与运营流程，讲怎么考虑生产计划、均衡化（heijunka）流程，怎么规划产能负荷，以及怎么把客户需求和生产协同起来。但在这里，真正的根基是：客户想要什么、什么时候要？这个答案帮我们倒推出：要赶上那个日期，我们得什么时候发货；再往回倒推，我们得什么时候做出来。这样我们就能让整个流与客户要求的日期同步。

And, and we did make that, we had made that switch. Already to to you know the edict of knowing when your customer really wants it and getting it to them then versus when you promise, and we were transitioning from a a stock using stock to do that, and piles of inventory of finished goods to building to that demand pay that delivery on a sequential basis.

而且我们确实完成了这个切换。已经转到"搞清楚客户真正什么时候要，就那时候交，而不是承诺日期"这条路上来了。我们当时正从靠库存交货——成堆的成品库存——转向按那个需求生产，再按顺序交付。

---

## [00:06:51] 前置期越短，越不依赖成品库存

So the shorter you can make your lead time. Including things like quick changeovers and what have you.

所以，你能把前置期压得越短——包括快速换型这些手段。

The less reliance you'll need on a finished goods store to ship that demand. correct? Correct. You know. when I look at when I look at the one of the episodes I did earlier was just talked about the Toyota production system.

你对成品库存的依赖就越小。对吧？对。你知道。我之前有一期节目专门讲丰田生产系统。

---

## [00:07:15] TPS 屋的三根地基：标准作业、均衡化、改善

And if you look at the Toyota production system, there's really five things on that. On that TPS house that they, you know, created, you know, one of the pillars is called just in time.

你看丰田生产系统，那座TPS屋里其实就五个要素。在他们搭的那座TPS屋里，一根柱子叫准时化（JIT）。

Ah, the other pillar is called jidoka, which is, you know, the, the process of the machine detects a defect and doesn't continue to promulgate, you know, quality defects. But on the bottom of the house. We have three things standard work. A jungle level scheduling. And kaizen. now. Notice he didn't put there smed. Ah, 5S, TPM. Those are the only three things he put there, and we actually did an episode with Jaime Oba to talk about the basics and what the importance of standard work, so.

另一根柱子叫自働化（jidoka），就是设备能自己发现缺陷，不会让质量缺陷继续往下传。而屋子底下有三样东西：标准作业。均衡化排产，还有改善。注意，他没把快速换型（SMED）放在那儿。也没放5S和TPM。他只放了这三样。我们其实和……做过一期节目，专门讲这些基础，讲标准作业为什么重要。

---

## [00:08:09] 借口一：我们的循环时间都不一样

You mentioned high junk, ah, earlier, ah, heijunka level scheduling which is, is key to this and of course I think, I think you're going to talk about standard work and also kaizen, which you talked about engagement of employees and all that, but one of the things I get all the time, and I'm sure you do too, is people come back to me and say, well, first of all, we can't do a mixed model, we can't do standard work because our cycle times are all different, you know, we have so much variety, uh.

你刚才提到均衡化，均衡化排产是这里的关键。当然我觉得你还会讲标准作业，还有改善——你讲过让员工参与这些。但我经常碰到、你肯定也一样，就是有人跑来跟我说：首先，我们做不了混流，也做不了标准作业，因为我们的节拍都不一样，我们品种太多了。

---

## [00:08:37] 借口二：客户半夜下单

Another excuse I get is you know, customers call us at the last minute at 12o'clock at night and they want to eight in the morning and they try to display that, that is always the norm. okay. which it's not, you know that but if it is that fundamentally means their p SOP process is broken. the sales. production inventory, you know operations planning process is broken which you're right that's a a subject for another day.

还有一个借口是：客户半夜12点才打电话来，早上8点就要货。他们还把这种情况说成是常态。好吧，其实并不是。但如果真是这样，那本质上说明他们的S&OP流程坏了。销售、生产、库存、运营计划这一套流程坏了。你说得对，这得另开一期讲。

Okay and people like to, you know, project that they live in a world of mystery, in a world of uncertainty and that their job is so tough and you don't get it and you don't understand, but when you look at your different models that you had. I'm sure the operator cycle times are all. They all varied to some degree. How did you guys handle that? Yeah.

人们喜欢把自己说成生活在一个充满神秘和不确定的世界里，说自己的工作多难多难，说你不懂、你理解不了。但看看你们当时的那些不同型号。我敢说操作员的循环时间都不一样，多少都有些差异。你们当时怎么处理的？

---

## [00:09:27] 节拍时间怎么定

so so I think the first thing was you know as we thought about that was well what's the takt time? What's the rate with which we need to to have the line run? What's the beat? How many, how often does one need to come off a finished good need to come off the line? So we start with takt time right and then you think about well now what's the standard of work for each. Step of that process and what if you know takt time and you know the sum of all the cycle times, you can figure out how many people you need and then you can balance that.

我觉得第一件事是，我们先想：节拍时间是多少？这条线需要以什么速度运行？节拍是多久？隔多久要有一台成品下线？所以从节拍时间开始，然后再想每一步的作业标准是什么。工艺的每一步。如果知道节拍时间，也知道所有循环时间的总和，你就能算出需要多少人，然后做线平衡。

And that's a, that's probably a topic for another day too.

这个大概也得另开一期讲。

---

## [00:10:03] 差异推到线外，主线永远 30 秒

Um, but what we were able to do was to pull the variation off so, so, so say say the takt time was 30 seconds, I'm just making something up. We can't load any single workstation more than 30 seconds, right? And everything needs to be at 30 seconds or less. So we start looking at that work and saying well what causes variation within the models, right? So some models have two controllers, some have one controller, maybe some have three buttons, and some only have one button. What are the issues that cause a variation and then work through how do we.

但我们能做到的是把差异剥离出去。假设节拍时间是30秒，我随便举个例子。任何一个工位都不能装载超过30秒的作业量，对吧？所有工位都必须在30秒以内。于是我们开始审视这些作业，看不同型号之间的差异是怎么来的。有的型号有两个控制器，有的只有一个；有的有三个按钮，有的只有一个按钮。找出造成差异的原因，再研究我们该怎么。

Deal with that and many of those things, we were able to take take and move them to some sub assembly processes on the outside of the line where the water spider or, or a person floating across those stations could take care of um in some cases we're able to move and rebalance and work a little bit, but it was mostly just working through how to keep it at 30 seconds, and then pulling the variation back out of that line and dealing with that through a sub distembin process. Or maybe the water spider will put two screws in and then put the part up or do something like that so that we're.

处理。很多这类活儿我们都能挪到线外的子装配工序上去，由水蜘蛛或者在各工位间流动的人来消化。有些情况我们也能挪一挪、重新平衡一下。但主要还是琢磨怎么把主线控制在30秒，把差异从线里抽出来，放到子装配环节去解决。或者让水蜘蛛先打两颗螺丝，再把零件送上去，类似这样。

We're confident that the main pace of the line could always run at t time. So, so you try to remove all that variation to uh, outside feeder lines and then so that would mean then that the, the operators themselves on the main assembly line would fundamentally have the same work content no matter what the model is, right? You know. I'm sure there wasn't always 100% clean but but in general you try to get that to be as close as possible so, and again this is just a little bit of, you know, basic standard work one on one, but in Kevin's example, if the cycle of the attakt time was 30 seconds, which basically means the demand divided into the available time means that you have to get a part off that line every 30 seconds.

这样我们就有把握主线始终能按节拍时间运行。所以你想办法把差异都转移到线外的供料线上，这就意味着主装配线上的操作员，不管做哪个型号，作业内容基本都一样，对吧？你知道。我敢说不可能每次都做到100%干净，但总体上你要尽量接近。再说一遍，这只是标准作业最基础的一点。按凯文的例子，如果节拍时间是30秒，意思就是用可用时间除以需求，你必须每30秒下线一件。

No one operator could have more than 30 seconds worth of manual work. Um. so. Let's just say that the total manual time.

任何一个操作员的手工作业都不能超过30秒。所以。假设装配一台整机的总手工时间是。

---

## [00:12:20] 300 秒 ÷ 30 秒 = 10 个人

It took to assemble one complete unit was 300 seconds making the math easy. Ah and we divide that by takt time of 30 seconds. That means we need 10 people in that line and each person working in a one piece flow environment can't have more than 30 seconds work worth of work content. Otherwise if any one of those people let's say had 35 seconds the drop off rate on that line would be 35 seconds and you wouldn't make meet your demand. So. that's just basic, you know, standard work one on one, very basic thinking here, but but wanted to get people familiar with that in case you weren't familiar with basics of standard work.

300秒，为了好算。用300除以30秒的节拍时间。就意味着这条线需要10个人，而且在单件流环境里，每个人的作业内容都不能超过30秒。否则，只要其中一个人是35秒，整条线的下线节拍就变成35秒，你就满足不了需求。所以。这就是标准作业最基础的东西，非常基础的思路。我只是想让大家熟悉一下，以防你对标准作业的基本概念还不熟。

I mean it's a lot more detail than that, but uh, you got to take account the equipment and stuff like that, but that's a subject for another day. So. I like that idea that you actually took, uh, took the product in and removed as best you could. The variation from the line so now I. Whatever came down that line, is that how you would do it? For example, you would say, uh, my demand schedule says I need, you know, three a's, two b's, and one c and then coming down that line again.

当然实际细节比这多得多，还得考虑设备等等，但那也是另一期的话题了。我很喜欢这个思路：把产品拿进来，尽可能地把。差异从线里去掉，那么现在。不管什么产品从线上下来，你们就是这么做的吗？比如，按需求计划我需要3台A、2台B、1台C，然后线上再来一遍。

---

## [00:13:32] 主线按 3A/2B/1C 循环，不是成批做

Three a's, two b's, one c, you wouldn't make all your a's first and then your b's and then your c's, is that correct? That's correct, right, yeah, so we build the, build it in that sequence and then on the offline, you know, variation that we pushed out. In some cases there might be some standard work in process of one or two parts, there sure. that sure that. that the water spider might have assembled to put there in some cases there there wouldn't have to be, it just depended on the sequence and you know, as volumes shifted in the right balance of standard of work for that person.

3台A、2台B、1台C，而不是先把A全做完、再做B、再做C，是这样吧？对，就是这样。我们按那个顺序排产，然后在线外处理我们推出去的差异。有些情况下线外会有一两件的标准在制品，那是肯定的。确实是这样。有些活儿是水蜘蛛先装好再送上去的，有些则不需要，这取决于排产顺序，也取决于产量变化时那个人的作业如何平衡到合适的程度。

Um, but, but pulling that, pulling that off allowed us to build that standard rate to takt time in a very repeatable, repeatable way.

但把这些剥离出去之后，我们就能以非常稳定、可重复的方式按节拍时间生产。

You know, I've seen, I've also seen, uh, situations where once you understand your, your production schedule of, you know, three a's, two b's, and one c so many times during the shift that the sub components for that next day's production was done in some sense of a Kanban, so that it was just a pull and all the operators did during the day. Was replenished at Kanban, you know, the outside operators. Now what does that mean? Well, you got an hour a day's worth of inventory that you could potentially have some quality problems.

我也见过这种情况：一旦你搞清楚生产计划——一个班次里要做多少轮3台A、2台B、1台C——第二天生产用的子件就按看板的方式做出来，纯粹是拉动，操作员一天到晚做的。就是按看板补料，是线外的操作员在做。那这意味着什么？意味着你手上压着一小时甚至一天的库存，这里面就可能藏着质量问题。

so. that's ideally you'd like to sync it as close as you can to feed with minimal amount of work and process inventory from those assembly, those offshoots, assembly cells, subassembly cells to the main line. So it's interesting, so. So.

所以。理想情况下，你希望把子装配和主线咬合得越紧越好，让那些分支装配单元、子装配单元到主线之间的在制品越少越好。挺有意思。所以。

---

## [00:15:11] 周一做完全部 A，周三的订单就迟到

Again, you know, Kevin, you and I've seen companies where they would say no, look, on Monday and Tuesday we're going to make all a's a. Then on Wednesday and half of Thursday we're going to make b's and then the rest of the week we're going to make c's. well. if you got a production order that's due on Thursday, the. And the or, let's say on Wednesday and the, and the customer ordered AB and c.

凯文，你我都见过这样的公司：他们说，不行，你看，周一和周二我们全做A。周三和周四上午做B，剩下的时间做C。可是，如果你有个订单周四到期。或者说周三到期，而客户订了A、B、C三种。

You're gonna to be late. right? Exactly. simple as that, right? I mean, you know, that's the whole idea of matching the production schedule as closely to the, uh, the demand requirements is, is something I think that sometimes gets missed because we're looking at trying to optimize changeovers or I should say minimize changeovers. right? So. let's try to batch all our product. Families, if you will, part numbers so that we don't have to do changeovers, right?

你肯定要迟到。对吧？一点没错。就这么简单，对吧？让生产计划尽可能贴近需求的这个理念，我觉得有时候恰恰被忽略了，因为我们总盯着优化换型——更准确说是最小化换型。对吧？于是我们想把所有产品族、所有料号都凑成一大批，这样就不用换型了。

---

## [00:16:04] 混流要一路推到上游

Well that doesn't make a lot of sense because this particular product, well I had a fabrication area where you know, we had to um, do some forming and some welding and you know, grinding and all the things you do to put together and we were, we took that mixed model concept back as far as we could until we got to the blank, right because you know, in our view was. You know, flow to attakt time is what we wanted to get to and we wanted to minimize the places where we couldn't flow, right? So we just kept working our way back and you know, maybe we had a pull situation for a while till we could figure it out, but we kept working our situation back to we could reduce the changeover or or build the standard work or improve the processes enough.

但这并不太合理。就拿这个产品来说，我那边有个下料加工区，要做成型、焊接、打磨这一整套，我们在那儿也把混流的概念往前推，一直推到落料件那一步为止，因为我们的看法是。我们要做到的是按节拍时间流动，并且尽量减少那些没法流动的地方。所以我们就一路往前推。可能有一段时间只能用拉动的方式，直到我们想出办法；但我们一直在往前攻，直到能把换型时间降下来，或者把标准作业建立起来，或者把工艺改善到足够好。

That we could then flow to takt time. You know. I've seen that a lot, Kevin too, where you try to do a mixed model on the main assembly line, but the feeding operations like fabrication, press breaks, stuff like that are not working in that fashion, they're working in a batch fashion, so you end up shorting out the line of critical parts, right? Yeah. so. the message here I think is what you're saying is you have to kind of drive that mixed model mentality all the way through. Upstream and downstream, right? Correct.

好让我们能按节拍时间流动。你知道。凯文，这种情况我也见过很多：主装配线上想做混流，但供料工序——下料、折弯机这些——还是按批量方式在干，结果主线老是缺关键件，对吧？是啊。所以我想这里的要点是，你说的就是必须把混流的思路一路贯到底。上下游，对吧？对。

Yep, yeah, you have to understand it from, you know, we were more or less started at the customer, kept working our way back until we could, you know, get as much as possible to flow to takt time. And a one piece full may model and just you know kept working our way back. So at first there was a press that we got to figure out how to change over.

对，对，你得这么理解：我们差不多是从客户这头开始，一路往回推，能推多远就推多远，尽量让更多的东西按节拍时间流动起来。用单件流、混流的方式，然后就这样一路往回推。一开始是一台冲床，我们得想办法解决它的换型。

---

## [00:17:53] 换型从 20 分钟到 10 分钟到 5 分钟

Well pretty soon you get to where it's not 20 minutes anymore, it's10 minutes and it's not 10 minutes it's five and using the kaizen tools we're able to to keep reducing that time so we can keep it flowing.

结果没多久，就不是 20 分钟了，变成 10 分钟；再后来不是 10 分钟，而是 5 分钟。用改善的工具，我们能一直把这个时间往下压，这样就能让它持续流动。

You know, it's interesting because if you go back to Jaime Oba's ah episode that we talked about with basics. His view is that standard work and keeping operators working to standard work.

你知道，这挺有意思的，因为如果你回头看哈伊梅聊基础的那一集——他的观点是，标准作业，以及让操作员按标准作业来干活，

Everything should support that notion.

所有东西都应该支撑这个理念。

---

## [00:18:23] 别把 SMED、5S、TPM 单独拿出来做

So you don't do smed without thinking about how's this going to keep the line running with standard work. Well, you don't do five s, you don't do TPM, any of that stuff on a priority basis is all about keeping the operator successful. On standard work, and it's not the operator, it's a process really. I mean, you know, we have to have processes that, that perform to standard work, so everything that we do should be in context of that standard work, right? And, and a lot of people look at all of these things as just separate entities.

所以你做 SMED 的时候，不能不想着怎么让这条线在标准作业下继续跑起来。同样，你做 5S、做 TPM，这些都不能当成单独的项目来抓，核心都是让操作员能成功。按标准作业来做，而且这其实不是操作员的问题，本质上是流程。我的意思是，我们得有能按标准作业运行的流程，所以我们做的一切都应该放在标准作业的语境里，对吧？而很多人把这些东西都看成是彼此独立的。

you know. and they're not, I mean they're all connected, you know, now speaking of being connected.

其实不是，它们全是连在一起的。说到连在一起，

---

## [00:19:02] 供应商端：预测加拉动

How do you guys think about your your supply base? Because I see so many companies that don't get to a heijunka level schedule but put kanbans into their supply base. order. in batch. okay? And that they actually create capacity problems at the supplier. Because they had them make all a's when they should have made a's and b's, right? So. that was, that was one of our learnings really early on. Is that um.

那你们是怎么看你们的供应基础的？因为我看到太多公司，自己的排产水平根本没到均衡化，却给供应商那边上看得板。下单还是成批下，明白吗？结果反而在供应商那儿造出了产能问题。因为他们让人家把 A 全做完，而本来应该 A 和 B 一起做，对吧。所以——这确实是我们很早就学到的教训之一。就是，

Our as we thought about that process and we had a, we had a real reason to to make this happen and that we need to take care of our customers better. We're we're growing, we're running out of space. We had to make things flow faster so there's a real business I. Business need but as we started implementing one of the firstr things we did was run out of parts right, because we didn't have the process linked to our customers or suppliers excuse me to to make them arrive on time right. So we we started working our way back and then oh well here's a problem, so then how do we solve the problem right and we you know, implemented uh you know, one a better forecasting model with our supplier so they could see what's coming and we found out we weren't talking to them very well and secondly, we implemented a pull system so that they could see that we when we.

当我们琢磨这个过程的时候，我们有一个实实在在的理由要把它做成，就是要更好地服务客户。我们在增长，场地快不够用了，必须让东西流得更快，所以有真实的业务……业务上的需要。但等我们开始实施的时候，最早碰到的事情之一就是缺件，对吧，因为我们没有把流程跟客户、跟供应商（抱歉）连起来，让零件按时到。所以我们就一路往回查，哦，这儿有个问题，那怎么解决？然后我们跟供应商一起做了一个更好的预测模型，让他们能看见后面要来什么——我们发现之前跟他们沟通得很差；第二，我们上了拉动系统，让他们能看到我们……

Use three of something in a day, they got a signal that said we use three, deliver three more and we, we, you know, set those up and, and in ways that we could get those parts, um, closer to the sequence that we needed. And therefore, you know, flow the product to that, that new mix, right? Um, but it was certainly a.

一天用掉三个，他们就收到信号说用了三个，再送三个。我们把这些都建起来了，而且用各种办法把那些零件送到更贴近我们需要的顺序。从而让产品能按新的配比流动起来，对吧。但这确实是——

It's certainly a thing you have to think about is, is that as you're, as you're implementing all the different parts that you talk to, you don't really know all those till you get going, right? And you're monitoring your production and you're looking for, you know, why are you not able to achieve your attakt time and then you're problem solving those on a priority basis. And, you know, running out of parts from some suppliers was one of the first things we, we ran into and we, we quickly found out that we were able to work through the five y process is what we use very simple and go through.

这确实是必须考虑的一件事：你在推进各个环节的时候，其实一开始并不知道所有这些问题，得干起来才知道，对吧？你要盯着生产，去找为什么达不到节拍时间，然后按优先级一个个解决问题。结果某些供应商缺件，就是我们最早撞上的问题之一。我们很快发现，可以用五问法，很简单，一路追下去。

So why do we run out of parts and why didn't they show up and why didn't they know we needed them? And you start working through that process and mapping it out and you can, you can start to, to solve those problems. Um, but we would have we were we're also sending a.

为什么会缺件？为什么没送到？为什么他们不知道我们需要？你就这样一路走这个流程、把它画出来，然后就能开始解决这些问题。但我们当时也是在发——

---

## [00:21:57] 批量生产，是在给供应商发垃圾信息

By not communicating with our customers, with our suppliers previous to that, we were sending them really bad information and untime information and forcing them to carry extra inventory and respond to us and paying extra freight costs because we had, we, we're masking the problem with batch processing and as we took that batch processing down to the mixed model production, then we could start to see those problems which allowed us to fix them, which means it much more responsive.

在那之前不跟客户、不跟供应商沟通，我们其实是在给他们发很糟糕的、不及时的信息，逼着他们多备库存、随时响应我们，还多付运费，因为我们用批量生产把问题盖住了。等我们把批量降下来、转成混流生产，问题才开始露出来，我们才能修好它，效率也就高多了。

---

## [00:22:33] 批量掩盖问题

It's funny how the whole notion of. The reason people default to batch is to become more efficient, which is so, uh.

有意思的是，整个"批量"这个观念的出发点，是人们为了更高效才默认去批量，这可真是……

It's an oxymoron, isn't it? I mean, it. it is, it is, you know, what we do is we, we know from experience that that's not true. Um. but you also have to have a problem solving mindset to know that as you uncover those problems and you lower the inventory and you uncover those problems.

这不是自相矛盾吗？我是说，确实，确实。我们的经验恰恰证明那不是真的。但你还得有解决问题的思维：当你在降低库存的过程中把那些问题翻出来，

Then those are opportunities for you to go make your operation better and you can improve safety, quality, delivery and costs by attacking those, those, you know, problems and opportunities that you find by lowering the inventory and flowing things through faster.

那些就是你让运营变更好的机会。你可以通过攻这些问题和机会——降低库存、加快流动之后发现的那些——来改善安全、质量、交付和成本。

---

## [00:23:25] 吸收成本法与 OEE 的反向激励

You know, it's funny because, uh, this stuff doesn't work when you have absorption accounting. and. and or oee measures where where there's less incentive to the change over, less incentive to do even preventive maintenance and it's just like we're to keep the operations running, so just make a bunch of stuff, right? And it doesn't matter what we make because the accountants will be happy because their absorption variances will be favorable. meanwhile. we're losing business, right? Exactly. And tell me about this Kevin so we, you know, we talked about the bottom of the house of what we talked about just in time.

你知道，有意思的是，这套东西在吸收成本法下是行不通的。还有——还有 OEE 这类指标，它们让换型的动力更小，连做预防性维护的动力都更小，好像就是"让设备一直转着"，那就多做一些东西吧，对吧？做什么都无所谓，因为会计会高兴，因为他们的吸收差异会很好看。与此同时，我们在丢生意，对吧？一点没错。凯文，跟我讲讲这个。我们聊到了丰田生产系统屋的底部，聊到了准时化。

Okay. We talked about the fact that try to meet the customer demand when they want it, in the quantity they want it, at the time that they want it. You talked about standardized work, standard work. You also talked about heijunka level scheduling and the other thing that's on the bottom of that house is kaizen.

好。我们说过，要在客户想要的时候、按他们要的数量、在他们要的时间满足需求。你讲了标准化作业，标准作业。你还讲了均衡化排产，那个屋子底部还有一样东西就是改善。

---

## [00:24:21] 员工怎么看：从不安全感到飞轮

Tell me about the people, did it benefit the people? How do they take to it? Uh, what were the benefits or the or, or, or the cons, right? Uh, to this, how did it affect your workforce and all that? Give me your thoughts on that. Yeah. I think that's a, it was an interesting transition. Right, because we're coming from.

跟我讲讲人，这对人有好处吗？他们是怎么接受的？有哪些好处，或者，或者说，有哪些弊端，对吧？对这个，它怎么影响你们的员工，等等等等。说说你的想法。好。我觉得这是个挺有意思的转变。对吧，因为我们是从——

Not really. Knowing about how this is going to work to you know, to changing the way we think about the line, thinking about production, thinking about the flow, thinking about what the standard work might be, you know, and people are you know, far as kind of taken aback and not really sure what what's what what's going to happen. What we chose to do was. Do use the kaizen process and, and work through this process and involve the, the team on the kaizen teams, right? So, so we would have kaizen's every week going on and people, you know, rotating through working on the teams and helping us figure it out, right?

其实并不——并不清楚这玩意儿要怎么运作，到改变我们对产线的想法、对生产的想法、对流动的想法、对标准作业可能是什么样的想法。而且大家，你知道，多少有点被打了个措手不及，不太确定会发生什么。我们选择的做法是，用改善的流程，走这个过程，把团队拉进改善小组里，对吧？所以我们每周都有改善活动在进行，大家轮流参与小组，帮我们一起把它想明白。

And soon they began to see the benefits of this and see how they could implement things that they knew and improve their production process. But they haven't been able to implement yet and, and that is, you know, like a flywheel, right? It gets going and goes faster and faster and faster and the, the engagement, the, the satisfaction with getting worked on, the can do attitude, the, what I would say, extra effort of being willing to put in that little bit of extra or come in 15 minutes early to work on your fixture to make it a little better, that kind of thing really accelerates.

很快他们就开始看到好处，看到自己能把懂的东西落进去、把生产流程改好。但以前他们一直没法实施，而这就像个飞轮，对吧？它一转起来就越来越快，参与度、干活的满足感、那种"能干"的劲头，还有我说的那种愿意多使一点劲、提前 15 分钟到岗去改改自己的工装让它好用一点——这种事真的会加速。

And, and that's a fascinating thing to, to, to watch, and that we were a part of is, and it's really the first time I've really gotten to see that all the way through, but, um.

这看着特别有意思，我们也是其中一部分，这也是我第一次真正从头看到尾。不过，

It's a, it's a huge benefit, morale goes up, engagement goes up, they're, they're, they're enjoy people's enjoyment and work and working together and the ability to think about problems and think about how can I fix this, not what, not waiting for someone else to fix it for them and really makes a big adjustment and, and that's one of the, the huge benefits that we see in the kaizen process everywhere is that engagement with having employees and team members all involved. Does and does drive engagement, it does drive morale, it does drive teamwork, it drives a complete change in the way you think about business.

这是巨大的好处：士气上来了，参与度上来了，他们享受工作、享受一起干活，也有能力去想问题、想"我怎么把它修好"，而不是等着别人来替他们修。这带来了很大的改变，这也是我们在各地改善过程中看到的巨大好处之一——让员工和团队成员都参与进来。它确实带来参与度，确实提振士气，确实促进团队合作，也确实彻底改变你看生意的方式。

It's, it's more fun, right? They get to solve their own problems, they get to, to work on stuff, um. And they're engaged, they get to use their minds and not just their, their bodies and, you know, doing the labor or, or whatever, it's a, it's a big thing.

而且更有趣，对吧？他们可以解决自己的问题，可以动手搞点东西，他们被调动起来了，用的是脑子而不只是身体，不只是出力气干活什么的，这是件大事。

---

## [00:27:22] 工会与岗位分类

Let me ask this question, um, were you, I can't remember, were you guys union. We were. Okay, how' do you get around that with job classifications and all that because you may be saying okay takt time today' is 30 seconds so you know MR operator, MRS operator you're going to have to do a job, you know, um, a step number 17 through 27 and once your attakt time changes you have to reassign the work and I'm sure you did job rotation as well. So how do we get around that with the contract and with the job classifications.

我问个问题，我记不清了，你们当时是工会企业吗？是。好，那岗位分类这些你们怎么处理？因为你可能会说，今天节拍时间是 30 秒，那这位操作员、那位操作员，你得干第 17 到第 27 步；一旦节拍时间变了，你就得重新分配工作。我估计你们也做了轮岗。那合同和岗位分类这一块，你们怎么绕过去的？

So we had a, um, one, we're UAW, you know, we had a, a team that, that worked really well with us and under and was engaged in what we were doing and, and the first thing we did was uh, um.

是这样，我们是……你知道，我们有一个跟我们配合得非常好的团队，也参与到我们做的事情里。我们做的第一件事是，

Brought in the union leadership and said this is what we're going to try to do and this is why we got them engaged in helping with the process, right. And so, you know, and the way our classifications were, assembler was' an assembler, so we could move that work around a little bit. Oh. I see. Okay, good. That wasn't the issue. Now to go to a a machinist or a fabrication job or something like that, we had to either. Um. You know, put, put someone in that classification there or if we move someone there, they, they obviously got the, whatever, the higher pay rate or whatever the right pay rate was, um.

把工会领导请进来，告诉他们我们要试着做什么、为什么这么做，让他们参与进来帮忙推进这个流程。然后，我们的分类方式是，装配工就是装配工，所以那部分工作我们可以在内部挪动一点。哦。明白了，好。那不是问题。但要调去机加工或者下料/加工的岗位之类的，我们就得要么——要么把某个已经在这个分类里的人放上去，要么如果把人调过去，他们显然会拿到相应更高的工资等级，或者该拿的那个工资等级。

But for the most part, by engaging them in the process. And helping them understand the benefits of that, um, and letting them participate and we, we really had a not really any issues with, you know, with a lot of arguments or, or troubles getting workers to go to, to where I need him to go. Did you have a, uh, did you offer a no layoff policy because of lean improvements. Um, yeah, we had that was from day one, right? So, um, and that was one of Danaher things, but, um, it's, it's a critical element of lean and a lean transit trans transformation, um, you know, and, and the employees weren't going to help us if we're going to lay them off because they improve productivity, right?

但大部分情况下，靠把他们拉进这个过程、帮他们理解其中的好处、让他们参与，我们真的没遇到什么大问题——没有太多争吵，也没什么麻烦去让工人去我需要他们去的岗位。你们有没有……因为精益改善，你们给过不裁员承诺吗？有，我们从第一天就有，对吧？所以，那也是丹纳赫的东西之一。但它确实是精益和精益转型里的关键要素。你知道，如果员工提高生产率就要被裁掉，他们是不会帮你的，对吧？

Um, WHY, why would they, right? They, they want to protect. Each other and they all want, they're all friends, they want to work, um, but you know, we were, we were growing and so that wasn't ever an issue to overcome, but you know what, it can't be successful if you don't have that policy and to be honest, if you're going to, if you're going to do that, then save your time and just do something different because it's not gonna. not gonna work. See, I know the answer to that question, but I just wanted to be a, you know, a straight man here, but you, you know, um.

他们为什么要帮，对吧？他们要保护——彼此，他们都是朋友，他们想有活干。但你知道，我们当时在增长，所以这从来不是需要克服的问题。但说实话，如果没有这个承诺，这事就不可能成；如果你打算那么干，那就省省时间，去做点别的吧，因为它不会——不会成的。你看，这个问题的答案我其实知道，我只是想在这儿当个捧哏。不过你，你知道，

Yeah and so many people have not done that Kevin, they have not guaranteed that. So I just had the conversation earlier with a client who has this issue and told them that you know, you know operators will actually find creative ways to secure their employment. and you'll never know. you'll never know what they're do. for sure. That machine starts sounding a little bit funny. I'm not going to mention it to anybody, right? You know when you're driving your car and your car starts sounding funny, you drive it every day.

是啊，凯文，太多人没这么做，他们没给出这个保证。我早些时候刚跟一个有这个问题的客户聊过，我跟他们说，你知道，操作员真的会想出很有创意的办法来保住自己的饭碗，而你永远不会知道。你永远不会知道他们在干什么，肯定的。那台机器开始听着有点不对劲了，我才不跟任何人提呢，对吧？就像你开车，车开始发出怪声——你每天都开，

You know. something's wrong with it when you hear something different right? You take it into the shop right? Well I'm not gonna to say I'm not my machine starts uh acting up and it starts making funny noises I'm just gonna say anything it's going to break down. You're going to miss your shipments and no by the way, I got my overtime right now. maybe off. right and I've seen that happen time and time again you know one of the things that we did at Jake Brake, so we had a situation maybe a little bit different because we had machining assembly, we had testing we had all these things that we put together in a one piece flow cell so.

你知道，一听到不一样的声音就知道有问题了，对吧？你把它开去修理厂，对吧？那好，我的机器开始不对劲、开始出怪声，我才不说呢，就让它坏，你就会误了发货。顺便说一句，我现在正好有加班，说不定还能歇着。对吧。这种事我见过一次又一次。我们在杰克布雷克做的一件事是——我们的情况可能有点不一样，因为我们有机加工、装配、测试，这些东西都被我们放进一个单件流的单元里，所以——

---

## [00:31:15] 七个技能块与多能工

We went to multi skill blocks and then we went to seven skill blocks. One being machining, one being assembly, one being testing and all that. So when operators learn those skill blocks they got a kicker in their base pay. When you got all seven you were known as a multi skilled operator and you got the top a right? So. people were clamoring to learn all these different jobs, okay. um. So now it doesn't matter, and we got rid of like 70 job classifications and 70 of them, okay and went down to seven skill blocks.

我们先是搞多技能块，后来又做到七个技能块。一个是机加工，一个是装配，一个是测试，等等。操作员学会这些技能块，底薪就能加一块。七个全拿到，你就是多能工，拿最高档，对吧？所以大家都抢着学这些不同的活儿，明白吧。那这样一来就无所谓了——我们把大概 70 个岗位分类砍掉，70 个，明白吗，降到七个技能块。

---

## [00:31:47] 复证没做好，是我们的失误

The mistake we made was we didn't do a good job recertifying people because if you, let's say you got certified in machining but you didn't do machining for six months, okay. yeah, well. guess what you didn't get, you lost your skills by not doing it, right. right, so. we didn't do a good job. But the key to that one is just to rotate people quite a bit so that they get, they get those, those skills are staying fresh, you know. so. uh, but other than that though, uh, that's, that's the thought process and of course we did have that no layoff policy, right, so that was key.

我们犯的错是，重新认证这块没做好。因为假设你拿到了机加工的认证，但六个月没干机加工，对吧，那结果就是，你没干，技能就丢了，对吧。对，所以——这块我们没做好。但关键就是让人多轮岗，这样那些技能才能保持新鲜，你知道。所以——除此之外，思路就是这样。当然我们确实有不裁员政策，对吧，这是关键。

but in this case that we're talking about, what we ended up doing was rotate because.

但在我们说的这个案例里，我们最后做的其实就是轮岗，因为——

---

## [00:32:25] 每天轮岗带来的柔性与新鲜感

There's, there's a lot of variations in the stations and with the mix would change from, you know, essentially we set the mix every week but um, we rotated the assemblers through all those workstations so every day they were in a different station, so they just kept rotating, and so one that gave us a lot of flexibility if someone was gone or the mix shifted and two is they enjoyed it more. You know, the work wasn't was monotonous, they got to change what they did. It's variety. yeah. trying to try different things and they would have different ideas on how to improve those workstations and they work with their teammates to, to to continually improve those stations so that the rotation and cross training is a big deal.

工位之间差异很大，而且配比会变——基本上我们每周定一次配比——但我们让装配工轮遍所有工位，每天待在不同的工位，就这么一直轮。这样一来，一是如果有人缺勤或者配比变了，我们灵活性很大；二是他们更喜欢这样。你知道，工作不再单调，他们能换着干，有变化。对。试着换不同的做法，他们会对怎么改善这些工位有不同的想法，还会跟队友一起持续改进这些工位。所以轮岗和交叉培训是件大事。

Um, that certainly it sort of helps drive, you know, safety, quality, delivery and costs. It drives all those things. And and helps contribute positively to the way the organization works.

它确实有助于推动安全、质量、交付和成本，它把这些都带起来了，也对组织的运作方式有正面贡献。

---

## [00:33:26] 交叉培训带来跨工位的改善

What about, what about the idea that operator number two now has done operation number eight, uh, and like I know what that operation needs and then makes improvements there that says I think when it gets up this part gets to operation eight I. If I do this differently, it's going to be a benefit to that operation. Yeah. And without having that cross fertilization, you're never going to get that right. Exactly, exactly. You know. and I've seen that happen.

那"2 号操作员现在干过 8 号工序"这个想法呢——就是说，我知道那道工序需要什么，然后在那儿做改进，说"我觉得这零件到 8 号工序的时候，我要是这么改一下，对那道工序会有好处"。对。没有这种交叉授粉，你永远得不到这个，对吧。一点没错，一点没错。你知道。这种情况我见过。

---

## [00:33:51] 钎焊工位没人愿干

You know, one of the things I've seen though that backfired on us in one of our companies, we had a brazing operation in the cell and it was hot and it was ugly and nobody wanted to do it. So we were rotating on a daily basis. Okay. So on Monday you would do. The first set of operations and then you move to two and then you move to three, well, when you move to brazing, it seems like every time somebody was assigned brazing, that was the highest absenteeism. Yeah. So. what we did was we rotated during the day. yeah.

不过，我在我们其中一家公司亲眼见过一件适得其反的事：生产单元里有个钎焊工位，又热又脏，没人愿意干。于是我们就按天轮岗。好。所以周一你做……第一组工序，然后转到第二组，再转到第三组；可一到钎焊，好像每次有人被派去干钎焊，那个工位的缺勤率就是最高的。对。所以……我们的做法是改成在一天之内轮换。对。

Two hours here, two hours there. So everybody got it every day so that people wouldn't be calling out when they were assigned to that particular operation. Yeah. that actually backfired on us. But so we fixed that by just doing daily during the day rotation type things. So yeah. I guess the question would be is how would you make that job so that people want to do it? Well.

这儿两小时，那儿两小时。这样每个人每天都会轮一遍，就不会有人在被派到那个工位时请病假了。对。那件事其实反而害了我们。后来我们就是靠一天之内轮换这种办法把它解决的。所以是的。我想问的是，你会怎么改造那个岗位，让人愿意去干？

---

## [00:34:42] 难干的活是流程问题，不是人的问题

it's a real good question because it's a reflection of a bad process. It really is. And that's the key that a lot of people understand. You know, when you don't make your productivity numbers, it's not because you've. Got lousy operators or maybe they're not trained and that's your fault, but but it's also a reflection of geez, the process doesn't work. I just had this conversation the other day with somebody who called in on the line Lean 911 podcast. We called in, they emailed me and they said, hey, we got wide variations of operators doing the same job and we want to bring HR in and talk to the people and they'll, they're focused on the people.

这个问题问得好，因为它反映的是流程不好。确实是这样。而这一点，正是很多人没弄明白的关键。你知道，当你达不到生产率指标的时候，并不是因为你……手下的操作工太差，或者他们没受过培训——那确实是你的责任——但它同时也在告诉你：天啊，这个流程根本行不通。前几天我刚跟一位打进 Lean 911 播客热线的听众聊过这个。他给我发了邮件，说：嘿，同样一个活儿，不同操作工做出来差异特别大，我们想把人力资源部拉进来跟这些人谈谈——他们的关注点全在人身上。

My answer to them was, it's not a people issue. right? I look. if they're not trained, that's one. Okay, but if they are trained, they. It's a focus on the process of you can't repeat the process and I repeated the notion that said that Toyota, you know, we learned from Toyota that they get brilliant results with ordinary people running brilliant processes.

我回答他：这不是人的问题。对吧？我的看法是，如果他们没受过培训，那是一条；但要是他们受过培训……那就得看流程了——你没法把这个流程重复出来。我又重提了那个观点：我们从丰田学到的是，普通人跑卓越的流程，就能得到卓越的结果。

So when you can't make it, and if you're looking at your people first, you got to look at the process first, look at yourself first. Because you as leaders are responsible for assuring good repeatable processes that are not task tasking like that brazing operation, right? Uh.

所以当你做不到的时候，如果你第一个想到的是人，那你应该先看流程，先看你自己。因为作为领导者，你的职责是确保流程良好、可重复，而不是像那个钎焊工位那样折腾人，对吧？呃。

---

## [00:35:56] 标准作业不允许把疲劳设计进去

if somebody just doesn't want to do the work and it's tiring, and this is why we don't allow fatigue in standard work. We want to see the fatigue. WHY? Because, um. We got to create processes that don't fatigue our people and that's a whole different approach. I go crazy when I hear people say, oh, standard work is just like industrial engineering studies no it's not, no, it's not at all, you know, but uh, Kevin, this is great.

如果有人就是不想干这个活，因为它太累人——这就是为什么我们不允许把疲劳设计进标准作业里。我们要能看出哪里让人疲劳。为什么？因为……我们得设计出不会让人疲劳的流程，这完全是另一种思路。一听到有人说"标准作业不就是工业工程的时间研究嘛"，我就受不了——不，根本不是，完全不是。不过，凯文，这段讲得太好了。

---

## [00:36:23] 实施要点小结

Um, any other thoughts.

还有什么要补充的吗？

No, I think that, you know, as you, as you think about the process of building the customer demand, building standardized processes around that, engaging the, the workforce. To help you implement and get engaged in kaizen and then trying to flow to takt time everywhere you can um, and keep working that process you'll you'll get there right? Um.

没有了。我觉得，当你在考虑怎么把握客户需求、围绕需求建立标准化流程、让员工参与进来……让他们帮你落地、参与改善，然后尽可能在所有地方流向节拍时间，并且持续打磨这个过程，你就能做到，对吧？

But you know, though, that would be the, the real keys to kind of think through of if I'm going to implement mixed model, how would I go about that? Um, those are, those are the things I would think about. You know, I, I like to use the example, I might use it last time, but put things in very layman type.

不过你知道，这些才是真正要想清楚的关键：如果我要实施混流生产，我该从哪儿下手？这些就是我会去考虑的事情。你知道，我喜欢举一个例子——上次可能也举过——把事情说得特别通俗。

Everyday terms, you know I've asked people, they say well WHY, why should we do mixed bottle?

用日常的话讲。我问过一些人，他们说：为什么要搞混流？

---

## [00:37:18] 后院烧烤，再说一遍

Why should we do more changeovers right and I just said well did you ever have a barbecue in your backyard right? And let's say you're making hamburgers and hot dogs for 20 people, do you only make all the hamburgers first.

为什么要增加换型次数？我就说：你在自家后院搞过烧烤吗？假设你要给 20 个人做汉堡和热狗，你会先把所有汉堡全做完吗？

Well. no oh, that means you must make all the hot dogs first. No, we don't do that either. Well, why not? You make them both? You make hamburgers and hot dogs. WHY? Because some of your guests want hamburgers, some want hot dogs, and someone want both like me and uh, and that you want them to eat together. Well, when you look at a production order and you got those five or six or eight different brake models that you talked about. okay. Or tire changes, I think. right? Okay, well, if the customer' is ordering all of those and they all want them on one delivery date, how could you make all part a on Monday and Tuesday, right?

不会。哦，那你的意思是一定要先把所有热狗做完？不是，我们也不那么干。那为什么不呢？你两样一起做？你汉堡和热狗一起做。为什么？因为有的客人要汉堡，有的要热狗，还有人像我一样两样都要——而且你希望他们能同时吃上。那你看一张生产订单，上面有你说的那五六个、甚至八个不同的制动器型号。好。或者轮胎换型，我记得是这样。对吧？好，如果客户把这些全订了，而且都要求同一个交货日期，你怎么可能周一周二只做 A 件？

When. on Wednesday you got to ship all five, you know? So. so. that's the whole concept to marry that production plan as close as possible to your, uh, to your demand schedule, right? Yeah, so. and it changes, right? I mean, that's more of a S&OP process where over the course of time, how often did you change the, the mix of that production schedule?

周三你就得把五种全发出去，对吧？所以，所以……整个理念就是把生产计划尽可能贴近你的需求计划，对吧？对，所以。而且需求是会变的，对吧？我是说，这更像是 S&OP 的流程——在一段时间里，你们多久改一次生产排程的品种配比？

---

## [00:38:27] 配比每周改，节拍每月调

We changed the mix weekly. okay? And we, we changed like the overall takt time.

我们每周改一次配比。而整体的节拍时间……

Monthly ish, so, um, sometimes a little more, sometimes less, depending on what was happening with volume. We, we had part of the things that we had to build was a, a very robust sales and operations planning process so we could see what that demand was going to be.

大概按月调，有时候多一点，有时候少一点，看当时的产量情况。我们必须建起来的东西之一，就是一套非常扎实的销售与运营计划流程，这样我们才能看清需求会是什么样。

Because you kind', of, you can look backwards a little bit, but you need to be in tune with your customer and understand what your customer needs and when they need it. So you can, so you can staff and build your standard work and notify suppliers and all those things you have to do.

因为你可以稍微往后看一点，但你得跟客户保持同步，搞清楚客户要什么、什么时候要。这样你才能配人、建立标准作业、通知供应商，把该做的事都做了。

---

## [00:39:12] S&OP 是地基

So, um, you know, we had to build that foundational process, but weekly we changed the, the mix. Um, unless something, you know, really, really significant happened, but we have built enough flexibility that if we need to, to, to shift we could.

所以，那套基础流程我们必须建起来，但配比是每周改的。除非出了什么非常非常大的事；不过我们留足了柔性，真需要调整的时候能调得动。

---

## [00:39:31] 标准作业是动词，不是名词

Yeah, and you know, that's another good point by the way, maybe beyond the scope of what we're talking about here, but first, first couple points that come to mind is standard work is a verb, it's not a noun, it's not something you did, it's something you do to run the business and to make improvements, right? So. your standard work had to change, well, first of all, if you change tax time, your tax standard work definitely changes, right? Okay. And then of course the sequence might change that standard work too, okay.

对，顺便说一句，这也是很好的一点——可能超出了我们今天讨论的范围，但我马上想到的头一两点是：标准作业是个动词，不是名词；它不是"你做过的一件事"，而是你为了运营业务、为了做改善一直在做的事，对吧？所以你的标准作业必须变。首先，如果你改了节拍时间，那你的标准作业肯定要跟着变，对吧？好。当然，工序顺序变了，标准作业也可能要变，好。

the other thing is. Getting the commercial team in, in, in concert with what you're doing so that when they take an order for 50,000 a's.

另一点是，要让商务团队跟你在做的事配合起来，这样当他们接到一张 5 万个 A 件的订单时……

You ask the customer well. Do you really need 50,000 by June fist or do you need 10,000 a month for the next five months? Right. That doesn't happen a lot because a lot of times our compensation programs or sales comp programs are based on our orders, not on our ship, on our shipments, not on our orders. so. So you end up at Mira and mi, you know, unevenness, unreasonableness. um. With, with, uh, with, with just that policy alone? Yeah, and how does that, you know, and that affects your mixed model, uh, uh, operations, right?

你会问客户：您真的需要 6 月 1 日前拿到 5 万个，还是接下来五个月每月 1 万个？这种情况不常发生，因为很多时候我们的薪酬方案、销售提成方案是按订单来的——是按出货，不是按订单。所以你最后就制造出了不均（mura）和超负荷（muri），就是那种时紧时松、不讲道理的状态。单靠这一项政策就会这样？对，那这会怎样——这会影响到你的混流生产运营，对吧？

I mean, when you got the sales department just creating, actually incentivizing their customers.

我是说，销售部门不但是在制造这种波动，实际上还在激励他们的客户……

To violate just in time thinking. right, right. I mean. that's what that is, right? Exactly, exactly. That's why everybody has to be on the same page. exactly, exactly. And yeah, I think talking about sales operations planning, inventory planning, it's probably another topic for another day, but it was, it was a foundational element and you talked about a Juno overloading being at the bottom foundation of the house, it was a foundational element to being able to do this right because, um. We had to go get the whole organization to what's the real customer demand?

去违背准时化的思路。对，对。就是这么回事，对吧？完全正确，完全正确。这就是为什么所有人都得站在同一条线上。完全正确，完全正确。对，我觉得销售与运营计划、库存计划这些，大概是改天再聊的话题；但它确实是个基础要素。你讲过超负荷在丰田生产系统屋的最底层地基里，这确实是能做成这件事的基础，因为……我们得让整个组织都对准一个问题：真正的客户需求是什么？

That's what not what does' a sales guy say? And that's a very important factor to think about as you're, as you're planning what that production level is going to be.

而不是销售员怎么说。在规划生产水平的时候，这一点非常值得考虑。

---

## [00:41:41] 销售提成把客户激励成大批量下单

You know, it's funny. When the. When the salespeople say, well you know you're asking us to predict the future. right? But then they have these kind of behaviors. yeah. the future is pretty easy to predict if they're doing that right? I mean. yes, yeah. But. uh, well this is great okay so uh, to sum this UPI mean it mixed model is not easy to do and you need to get the basics down first. But and you know you almost have to have the ability to do standard work, for example as a muscle memory type of thing, where it's not always a big hurdle for you to get that done and incorporate playbooks and all that for these different type of configurations for your standard work, right.

你知道，挺有意思的。销售员会说：你这是在让我们预测未来啊。对吧？可他们又是那样一种行为方式。是啊，如果他们这么干，未来其实很好预测，对吧？对，是啊。但是。这很好。好，总结一下：混流生产不容易做，你得先把基本功打扎实。而且你得几乎把标准作业变成一种肌肉记忆式的能力，做起来不会每次都像翻一座大山，还能针对不同配置把作业指导书那套东西都并进你的标准作业里，对吧。

um. but I think I think if you kind of look at the Toyota production system house, you kind of check most of the boxes there. you know and. uh and I think that's that's benefit and you know and. Again it was great because it was early in our maturation on the danaher business system which you were part of contributing towards putting that together and you were the. First mixed model line in, uh, in danaher I'll bet you there's all kinds of people listening to this are going say no we were first, no we were first no you weren't.

但我觉得，如果你对照丰田生产系统屋来看，大部分格子你都能打上勾。你知道，而且……我觉得那是有好处的，你知道，而且……再说一次，那次真的很好，因为那是在丹纳赫业务系统成熟过程的早期——你当时也参与其中，帮着把那套体系搭起来，而你是……丹纳赫第一条混流生产线。我敢打赌，听这期节目的人里肯定有一堆要说"不，我们才是第一家""不，我们才是""得了吧，你们不是"。

I was the guy that went around every company. We weren't even doing it at Jake Brake uh. so. uh, where it all started okay, uh, so. So, uh, yeah, that was a real benefit and you guys did a nice job there in terms of how you all, you know, uh. Handle all the whole kaizen infrastructure and the framework of that, so. but. all right. Kevin. this is great, thank you, so we got a lot of other things to talk about, but uh. yeah, we uh. let's leave this one yeah, let's leave this one where it is, okay? And. if there's any questions on mixed model, please send them in.

我就是那个挨家挨户跑遍每个公司的人。我们在杰克制动器都还没开始做呢——所以，一切是从那儿开始的，好吧。所以，对，那确实是一大优势，你们在那方面做得很漂亮，就是说你们怎么，你知道……把整套改善的基础设施和框架都搭起来，所以。不过，好。凯文，太好了，谢谢你。我们还有很多别的话题要聊，不过……对，我们……这一集就先到这儿吧，对，就先停在这儿，好吗？另外，关于混流生产有什么问题，欢迎发给我们。

---

## [00:43:29] 结语：多看共同点，少盯差异

You know and uh I would just probably leave everybody with this last thought to say please focus on the commonality commonalities more so than you do your differences, because you'll talk yourself out of it. yeah. and you'll convince yourself how tough your job is yeah and all that. I remember George Koenigsaecker telling a a company vice President.

你知道，我想留给大家最后一个想法：多去看共同点，别老盯着你们的差异，因为盯着差异你就会把自己说服到不干了。对，你会把自己说服成"我这活儿多难啊"，诸如此类。我记得乔治·舍曼跟一家公司的副总裁说过……

Geez, John, you're doing a great job convincing yourself how tough your job is. Maybe, maybe you can find somebody who, who doesn't think it's that tough, you know? So. I think you just have to flip the, the question around to say how am I going to do it and, and just start solving one problem at a time.

天啊，约翰，你可真擅长说服自己你的工作有多难。也许，也许你能找到个不觉得这有多难的人，你知道吧？所以。我觉得你就得把问题反过来问：我要怎么做到？然后一次解决一个问题。

Hey look, if you're going to be successful. and grow the business and satisfy your customers, it's not, it's a non option, right? Yeah. exactly. Now. the question is how? Exactly. exactly, exactly. Kevin thanks this was episode 37 I'm sorry one more thing no. that's it no go okay. well this is mixed model production part two okay, we did the introduction in episode 36 this is episode 37 with Kevin Mathis, managing director lean horizons, former danaher, former HNI and HON and. George Koenigsaecker stole you from us after but and I don't blame him anyway.

嘿，如果你想把事情做成、把业务做大、让客户满意，那就不是选项的问题了，对吧？对。完全正确。现在，问题是怎么做。完全正确，完全正确。凯文，谢谢，这就是第 37 集——抱歉，还有一件事，不。就这些，不，去吧，好。这是《混流生产》第二部分，序篇在第 36 集，这一集是第 37 集，嘉宾是凯文·马西斯，精益地平线咨询的董事总经理，曾经的丹纳赫人，也曾在 H&I……后来乔治·凯尼格塞克把你从我们这儿挖走了，不过我不怪他。

George a good man yeah. George is a great man, yeah we would got to try to get him on the podcast so. but. uh okay Kevin thanks that was helpful. I hope everybody can learn from this and uh it's not easy yeah you will struggle but it's the benefits are more than worth it so uh.

乔治是个好人，对。乔治是个了不起的人，我们得想办法把他请到播客上来。不过。好，凯文，谢谢，很有帮助。希望大家都能从中学到东西。这不容易，对，你会遇到挣扎，但回报远远值得。

---

## [00:45:08] 片尾

We'll see you guys all next time. Yep, thank you. Okay. take care. Thanks for listening to the Lean 911 podcast. I'll be happy to address your questions or feedback on future episodes. Email me at mark@lean911.com.You can check out our other episodes by visiting our website at lean911.com, our YouTube channel. Wherever you listen to podcasts, this is your host, Mark DeLuzio. Thanks for listening.

我们下次见。好，谢谢。好，保重。感谢收听 Lean 911 播客。我很乐意在后续节目里回应你的问题或反馈。邮箱是 mark@lean911.com。你也可以访问我们的网站 lean911.com 或我们的 YouTube 频道，收听其他节目。无论你在哪儿听播客，我是主持人马克·德卢西奥。谢谢收听。
