# Lean 911 — Episode 81: Your Machines Are Lying to You, and So Are Your Equipment Vendors（中英对照）

**播客：** Lean 911　|　**主讲：** Mark DeLuzio（Lean Horizons Consulting 总裁兼 CEO，丹纳赫业务系统首席架构师）
**时长：** 约 47 分 45 秒　|　**段落条目：** 405 条　|　**说明：** 对照文稿，未生成 SRT 字幕

> 副标题：The Hidden Waste Most Manufacturing Engineers Ignore（大多数制造工程师视而不见的隐性浪费）。
> 英文侧保留口语原貌（已修正人名与术语：Mark DeLuzio / Nakao / Shingijutsu / HANADASHI / chaku-chaku / takt time / OEE 等）。
> 时间轴来自语音识别分段，长句按句号切分、时间按字数比例分配。

---

## [00:00:05] 片头

Thanks for tuning in to the Lean 911 podcast where you'll have a voice directly from the gemba. I will rely on my three decades of lean successes as well as my failures to answer your most challenging questions regarding your lean transformation. I'm your host, Mark DeLuzio, President and CEO of Lean Horizons Consulting and the principal architect of the Danaher business system. Looking forward to your questions. Now let's go to the gemba.

感谢收听 Lean 911 播客，在这里你能直接听到来自现场（gemba）的声音。我会依靠自己三十年在精益上的成功，也包括失败，来回答你关于精益转型最难的那些问题。我是你的主持人 Mark DeLuzio，Lean Horizons 咨询公司的总裁兼首席执行官，也是丹纳赫业务系统（Danaher Business System）的主要设计者。期待你的提问。现在我们到现场去。

---

## [00:00:30] 开场：第 81 集，临近第 100 集

Hello everybody episode 81 uh, well we're approaching that 100th episode mark pretty soon uh, seems like yesterday that we just started this podcast uh called Lean 911, um again for you guys out there in foreign lands 911 is the United States uh emergency number when you have an emergency a fire, a medical situation whatever so I know it might be different in your country but anyway, that's what we decided to call this uh this episode, you know this has been something I've been seeing for a long time and amongst the different 80 or so episodes I've mentioned this here and there, but I want to focus specifically on it this episode is called.

大家好，第 81 集。嗯，我们很快就到第 100 集的节点了，感觉这个叫 Lean 911 的播客才刚开始，像昨天的事。再说明一下，给海外听的朋友：911 是美国的紧急电话号码，遇到紧急情况——火灾、医疗状况或者别的什么——就打这个号。我知道你们国家可能不一样，但总之我们决定就给这档节目起这个名字。这个现象我看了很久，在前面大约 80 集里我也零零散散提到过，但这一集我想专门聚焦它，这集的题目叫：

---

## [00:01:17] 你的机器在骗你，设备商也是

Your machines are lying to you. And so are your equipment vendors.

「你的机器在骗你，你的设备供应商也在骗你。」

The hidden waste most manufacturing engineers ignore. Now. I know what you're going to say, I know especially the engineers might get a little defensive, but. But, uh, and okay, rightfully so, maybe you're not that guy or gal that ignores these kind of things I'm going to talk about, but from my experience, most have so.

「大多数制造工程师视而不见的隐性浪费。」那么。我知道你要说什么，我知道尤其是工程师可能会有点防备，但是……但是，嗯，好吧，你有理由防备，也许你不是那种会无视我接下来要讲的这些东西的人，但以我的经验，大多数人是。

Yeah, your machines are running, that's great.

是啊，你的机器在转，那很好。

---

## [00:01:58] 你盯着 OEE，但它服务的是内部指标

Sure, you're focused on some kind of OEE metric, which, you know, I am, uh, vehemently opposed to for a lot of different reasons. Matter of fact, episode 61 talks about OEE in absorption accounting.

当然，你盯着某种 OEE 指标，你知道，我是极力反对这个的，理由有很多。事实上，第 61 集讲的就是 OEE 和吸收成本法。

They have the same effects on your behaviors. And go back and listen to that one because I am adamantly against the OEE calculation. So many people argue with me about that, but hey, that's just the way it is. I have not seen it help anybody service their customer. Okay, it's serviced their internal metrics but not their customer.

它们对你行为的影响是一样的。回去听那一集，因为我坚决反对 OEE 这个算法。很多人为这个跟我争论，但嘿，事实就是这样。我没见过它帮任何人服务好自己的客户。好吧，它服务的是他们的内部指标，不是客户。

---

## [00:02:38] 设备里的浪费：进给转速与悄悄爬升的循环时间

But there's a lot of waste in equipment, right. A feeds are too slow speeds. Uh, never challenged. So many times were cutting parts too slowly for whatever reason, cycle times that have quietly crept up over the years. And nobody asks WHY nobody even seems to notice that that's a problem, okay.

但设备里存在大量浪费，对吧。进给太慢，转速也是。从来没被质疑过。太多时候我们切零件切得太慢，不管什么原因；循环时间这些年悄悄地往上涨。而没人问「为什么」，甚至好像没人注意到这是个问题，好吧。

Most manufacturing engineers don't see this, they don't look for it.

大多数制造工程师看不到这一点，他们也不去找。

---

## [00:03:09] 我们优化价值流图，却从不打开机器门问「为什么」

You know, we spent hours and hours optimizing value stream maps and doing all the things that we think we're doing with lean and focusing on this never ending quest for productivity. Which I have an episode on that too, if I could find it, I should have wrote all these down, but uh uh, you know, I basically have an episode that says stop measuring productivity that's episode 69. Go listen to that one and find out why I think you should stop measuring productivity because that's a lagging indicator and there's all kinds of things that, that productivity number, uh, uh, will tell you that it's, it's, it's too late if you're at that point, it's too late, okay?

嗯，你知道，我们花无数个小时去优化价值流图，做所有我们以为在做精益的事，专注于对生产率永无止境的追求。这个我也有一集讲过，如果我能找到的话，我本来该把这些都记下来的，不过，嗯，我基本上有一集就是讲「别再测生产率了」，那是第 69 集。去听那一集，看看我为什么认为你该停止测生产率，因为那是个滞后指标，而且生产率这个数字会告诉你各种事情，等你到那个点上，已经太晚了，太晚了，懂吗？

Um.

嗯。

We debate layouts. Look at all these different improvements, um.

我们争论布局，看所有这些不同的改善，嗯。

But we very rarely open up the machine door and say, WHY? Why is it running this way? Is this really a lean concept in terms of how we program this thing? Okay.

可我们极少打开机器的门问一句：为什么？为什么要这样运行？从我们给这东西编程的方式看，这真的是精益的概念吗？好吧。

---

## [00:04:18] 资本设备把这些浪费锁死

And then capital equipment locks those wastes into place, you end up buying bigger machines instead of smaller equipment. And I'll talk more about that later, um. Basically, the waste gets engineered into our process.

然后资本设备把这些浪费锁死在原地，结果你买的是更大的机器，而不是更小的设备。这个我后面会多讲，嗯。基本上，浪费被设计进了我们的流程。

And we don't really look at this, okay, so we're going to talk about the waste equipment has why do engineers miss it. In how to start designing and running machines to support lean instead of fighting it.

而我们并没有真正去看这个，好吧。所以我们要谈设备里的浪费、工程师为什么会漏掉它。以及怎么开始把机器设计、运行得去支持精益，而不是跟精益对着干。

---

## [00:04:52] 机器不改善，就只是在藏浪费

All right. If your machines aren't improving, all they're doing is hiding waste now, you know, I've been hard on engineers.

好。如果你的机器没有在改善，那它们做的只是把浪费藏起来。你知道，我对工程师一直很严厉。

---

## [00:05:03] 工程师太少，技能也对不上

Episode 72I talk about where are the engineers because every time I walk into a factory I ask the question how many engineers do you have. Normally it's a very low number and I would probably challenge you to look at the number of accountants you have or people who handle materials. Okay. Are people in the supply chain and ask how many manufacturing engineers does this company have compared to those headcounts. Usually. It's underfunded. And usually. The.

第 72 集我讲的是「工程师都去哪儿了」，因为我每次走进一家工厂都会问：你们有多少工程师？通常这个数字低得可怜。我大概会挑战你去看看你们有多少会计，或者多少管物料的人。好吧，还有供应链上的人，然后问一句：跟这些人数相比，这家公司有多少制造工程师？通常。是投入不足的。而且通常。那些……

---

## [00:05:38] 做冲切车间的厂里没有工装工程师

Engineers do not have the requisite skill sets for the business that they're in I was in a business that had all kinds of cutting dies, and and all kinds of chamering and and turning and I said do you have any tooling engineers here? No I. Who do you have? Well, we got two guys that are kind of industrial engineers, hey look, nothing wrong with industrial engineers, but you need somebody mechanical, you need somebody understands tooling. You need somebody who understands they had brought in new CNC equipment, none of the engineers had CNC experience, so you know, and by the way, that's not just one company I'm talking about, uh, these, this is a repeated pattern that we have not matched our engineering talents with.

工程师并不具备他们所在业务所需要的技能组合。我在一家厂里待过，那里有各种冲切模、各种剪切和车削加工，我问：你们这儿有工装工程师吗？没有。那你们有什么人？嗯，我们有两个算是工业工程师的人。嘿，工业工程师没什么问题，但你需要懂机械的人，需要懂工装的人。你需要一个懂行的人。他们进了新的 CNC 设备，可没有一个工程师有 CNC 经验。所以你知道，顺便说一句，我说的不止一家公司，这是个反复出现的模式：我们没让自己的工程人才跟……

The type of business that we're running, okay, um, so, and we're almost always way under resourced. Almost always okay.

跟我们经营的业务类型匹配起来，好吧。嗯，而且我们几乎总是资源严重不足。几乎总是，好吧。

---

## [00:06:42] 工程师被困在办公室

So I've been hard on engineers because they're stuck in an office, they don't go to the shop floor where the real action is.

我对工程师严厉，是因为他们被困在办公室里，不去车间，而真正的战场在那儿。

---

## [00:06:50] 中尾：让操作员的日子更好过

Remember what I said about Chihiro Nakao, my sensei from Shingijutsu, from Toyota, one of the originals that worked for ono, he said, the main job of a manufacturing engineer. Is to. Make the life and the job of the operator easier. Period.

记得我说过的中尾千寻（Chihiro Nakao）吗？我的老师，来自新技术（Shingijutsu）、来自丰田，是最早在大野耐一手下工作的人之一。他说，制造工程师的首要工作……就是让操作员的生活和工作更好过。就这样，说完了。

What does that mean? That means we're going to be looking at ergonomics. The stress that goes through, the complications that they have to put up with, okay.

这意味着什么？意味着我们要去看人机工程。看他们承受的应力，看他们不得不忍受的那些麻烦，好吧。

---

## [00:07:23] 还在用内六角扳手拧夹具？

Are they still changing out a fixture with a Allen wrench, a manual Allen wrench? Why do we have fasteners to begin with. Are we allowing the operator?

他们还在用内六角扳手、手动内六角扳手换夹具吗？我们一开始为什么要有螺纹紧固件？我们有没有让操作员……

---

## [00:07:34] 操作员整个人探进 CNC 装夹

I just observed this in a recent client of mine, bending way over into a CNC piece of equipment to fixture the part.

我最近在一个客户那儿刚看到这个：人整个弯着探进 CNC 设备里去装夹零件。

Totally. You know those operators are going to have back problems if they don't already. Okay.

完全是。你知道那些操作员早晚会得腰病，如果现在还没有的话。好吧。

---

## [00:07:49] 该用 HANADASHI 把夹具送到面前

What about a nice simple HANADASHI device that presents the fixture to the operator where he just loads it and pushes it in.

那为什么不用一个简单漂亮的 HANADASHI（简易滑道/重力下料装置）？把夹具送到操作员面前，他只要装上、推进去就行。

It's a button and it goes and it loads itself. Okay. Um, so we've got, we've got engineers in the office. That's what episode 72 was about. Where are the engineers? They're behind what my father used to call a boob tube, which is probably what you're watching this on right now, a computer screen. My father called it a boob tube.

按个按钮，它就进去，自己就装好了。好吧。嗯，所以我们的工程师，就待在办公室里。第 72 集讲的就是这个。工程师都去哪儿了？他们躲在我父亲过去叫「boob tube」的东西后面——你现在很可能就是对着它看这期节目的，一块电脑屏幕。我父亲管它叫「boob tube」。

---

## [00:08:16] 工程师被屏幕拴住

When we had our three channels growing up and, uh, And I'd been watching some kind of TV Show and he said, hey, you're watching a boob tube, you're not learning anything by watching this idiotic stuff okay, well, well, engineers are married to their computers, okay?

我们小时候只有三个频道，嗯，我在看某个电视节目，他就说：嘿，你看的是「boob tube」，看这种白痴东西你什么都学不到。好吧，反正工程师跟他们的电脑结婚了，懂吗？

---

## [00:08:32] 「目录工程师」：只会买方案

And many of them, as Nakao would call them, work our catalog engineers that go out and buy solutions instead of using their brain and creating something. That is defendable in the marketplace and gives you a competitive advantage. I'll talk about that in a little bit later in this episode about moonshine, okay? They love to create toys.

他们中很多人——按中尾的叫法——是「目录工程师」，出去买现成的方案，而不是用脑子创造点东西。创造那种在市场上站得住脚、能给你竞争优势的东西。这一点我稍后在本集里讲 moonshine（月光工程）时会谈到，好吧？他们爱造玩具。

---

## [00:08:56] 他们爱造玩具

I was at one company that created this unbelievable contraption that's, that's, I think what I really have to call it, a contraption that was so complicated just to pack a bunch of parts. Okay. And if it ever worked, so many things had to go right for this thing to work, okay? But it was an engineer's dream, you know, they love working on this stuff and that wasn't even where their strategic problems were in that factory. It wasn't in packing I. Was upstream. Okay. So they love to create toys and they love to buy, you know, battleships I've been hard on equipment vendors I.

我在一家公司见过他们造的一个难以置信的怪装置——我觉得只能叫它「怪装置」——就为了包装几个零件，复杂得不得了。好吧。而且就算它真能用，也得有太多环节同时不出错它才能跑起来，懂吗？但那是工程师的梦想，你知道，他们就爱搞这种玩意儿，可那家工厂的战略问题根本不在那儿。问题不在包装。在上游。好吧。所以他们爱造玩具，也爱买——你知道——战列舰。我对设备供应商一直很严厉。

---

## [00:09:35] 设备商不是你的朋友

If you don't realize this now, equipment vendors are not your friend.

如果你现在还没意识到：设备供应商不是你的朋友。

They're not your friend, they lock you out of programs.

他们不是你的朋友。他们把你锁在程序外面。

---

## [00:09:44] 锁程序、保修威胁、连小改动都收费

They threaten you with warranty if you make any changes on your own, they'll charge you for the smallest little change.

你自己动一点，他们就用保修来威胁你；哪怕最小的改动，他们也要收你钱。

Okay. They sell equipment that isn't lean. They want you to have long changeovers, they want you to have tougher times maintaining your equipment, WHY? Because you'll eventually come back to them saying, hey, I need another increment of capital. And guess what. You buy the machine and they make their commission, okay, so.

好吧。他们卖不精益的设备。他们希望你换型时间长，希望你维护设备更费劲。为什么？因为你最终会回去找他们说：嘿，我还需要一笔资本。结果呢？你买了机器，他们拿了佣金，好吧，所以。

I'm going to talk about capital equipment guidelines at the end of this podcast and I did have an episode on that. I'll tell you about that in a bit. Okay, I. So we've got a lot of waste in the equipment that we buy.

这期播客结尾我会讲资本设备的准则，我确实也有一集专门讲过。我待会儿告诉你是哪一集。好吧。所以我们买来的设备里有大量浪费。

---

## [00:10:30] 好公司资本支出应低于营收 2%

You know, as a rule of thumb, I don't always like these rule of thumbs, but as a rule of thumb, a good lean company should be spending less than 2% of revenue on capital, okay? I see 5% even Danaher now, like last time I looked at 5, %，6。%。

你知道，按经验法则——我并不总喜欢经验法则——但按经验法则，一家好的精益公司，资本支出应该低于收入的 2%，懂吗？我看到的是 5%，连丹纳赫现在也是，我上次看是 5%、6%。

I was with the company just recently, 10% of revenues on capital.

我最近去的一家公司，资本支出占收入的 10%。

We actually went into one of our clients and I. Got them to to stop building a new facility.

我们其实进过一家客户，我让他们停掉了新建工厂的计划。

---

## [00:10:59] 停建新厂、取消采购，产能反增 40%

And. Basically eliminated their capital spend of new equipment. That was roughly 20% of their revenues. They were going to spend that much money on capital because I think they needed this capital. But through what I'm going to talk about today, we got out all the waste and increased their capacity by 40. %。

而且基本上把他们买新设备的资本支出全给消掉了。那笔钱大约是他们收入的 20%。他们本来要花那么多钱在资本上，因为他们自以为需要这笔资本。但通过我今天要讲的这些，我们把浪费全挤了出来，把他们的产能提高了 40%。

---

## [00:11:21] 设备不适合人机工程

Same footprint, same machines, okay. Equipment' is not conducive to ergonomics. We make the operators do all kinds of uh, of tricks. If you guys are familiar with cirque de soleil, I don't know why these operators aren't working. They're doing tricks in front of audiences instead of, you know, making parts. We ask our operators to do all kinds of crazy things. Okay. Then we wonder why we have all these safety claims. No HANADASHI, HANADASHI with an automatic unload, right? Simple no chaku-chaku, which is load load load load.

同样的占地面积，同样的机器，好吧。设备并不利于人机工程。我们让操作员做各种……各种花活。如果你们熟悉太阳马戏团（Cirque du Soleil），我都不知道这些操作员怎么没去那儿上班。他们在观众面前表演杂技，而不是——你知道——做零件。我们让操作员做各种疯狂的事。好吧。然后我们还奇怪为什么有那么多安全事故索赔。没有 HANADASHI；用带自动卸料的 HANADASHI，对吧？简单一点，不，是着着（chaku-chaku）——就是装、装、装、装。

So many processes are so easily set up for a chaku-chaku line but we don't do it. Okay.

那么多工序都非常容易布置成着着线（chaku-chaku line），可我们就是不做。好吧。

---

## [00:12:05] 操作员站着看零件加工

The operators stand in front of the equipment and watch the part run with no standard work sequence and no use of one of the three elements of standard work, which is standard work and process. The part allows the operator to continue after he cycles the machine to walk away and unload and load the next part. In a one-piece flow cell. I see this all the time. I was just at a client but the operator stands there and watches the part run. And I ask WHY and I always get this answer, the answer is oh, in case something goes wrong with the equipment.

操作员站在设备前面看着零件加工，没有标准作业顺序，也没用到标准作业三要素之一，也就是标准在制品（standard work in process）。这个零件本来可以让操作员在机器循环完之后走开，去卸料、装上下一个零件。在一个单件流单元里。我总看到这种情况。我刚在一家客户那儿，操作员就站在那儿看着零件加工。我问为什么，得到的永远是同一个回答：哦，万一设备出问题呢。

Look, something's going to go wrong with the tooling or the equipment regardless. Of whether he's standing there, he's not going to prevent it.

你看，不管怎样，工装或设备总会出问题。不管他站不站在那儿，他都阻止不了。

---

## [00:12:49] 就像站在烘干机前看衣服干

It's like you stand in front of your clothes dryer watching the clothes dry. You don't do that, you walk away and you go do something else, right.

这就像你站在烘干机前面看衣服烘干。你不会那么干，你走开，去做别的事，对吧。

---

## [00:13:00] 换刀行程：抬到零件上方三英尺

But this is what we got out there, okay? Incredible travel in tool change. We somehow think that we in a CNC program which is highly repeatable we. Um. Have to bring the dye, I mean the tool. Three feet above the damn part to change it out. WHY?

可现实就是这样，好吧？换刀时的行程长得离谱。我们不知怎么就觉得，在一个高度可重复的 CNC 程序里，我们……嗯，必须把模具——我是说刀具——抬到那该死的零件上方三英尺才能换刀。为什么？

We don't want to crash the machine. Well, technically you could bring it two inches above the die and you're not going to crash the machine. These CNC programs are repeatable to that precision. Otherwise why the hell are you using them to make your putt if they're that inaccurate? Right. I see it all the time. See it all the time. I actually saw 111 operation, not only did they bring the, the tool about two or three, three feet above the part. But they pulled out the fixture and moved it over to the side and I said, well, why did you do that?

因为我们不想撞机。可技术上你完全可以只抬到模具上方两英寸，也不会撞机。这些 CNC 程序的可重复精度就到那个程度。否则，如果它们那么不精确，你到底为什么还用它来做零件？对吧。我总看到。总能看到。我实际看到过一道工序，他们不仅把刀具抬到零件上方大约两三英尺……还把……那个……把夹具整个拉出来，挪到一边。我就问：你们为什么要这么干？

Well, because we want to make sure we have enough clearance. Clearance, first of all, you bring the thing up two feet, three feet. And now you say extra cycle time moving that, that, that platform over, and then it's got to move back again after the tool change. This is ridiculous. Nobody has the notion that we're in a race.

嗯，因为我们要确保有足够的让刀空间。所谓让刀空间，首先，你把刀具抬起来两英尺、三英尺。然后你就换来了额外的循环时间：把那个、那个、那个平台移过去，换完刀之后还得再移回来。这太荒唐了。没人意识到我们是在赛跑。

Just like with Formula One or NASCAR, we are in a race to compete.

就像 F1 或 NASCAR 一样，我们是在赛跑，是在竞争。

And we're talking about bringing our costs down, bringing our capex spending down, this is why this, WHY this stuff gets bloated, okay.

而我们谈的是把成本降下来、把资本支出降下来，这就是为什么这些东西会变得臃肿。

---

## [00:14:38] 刀具在切空气

And by the way, I see it all the time. Dies are cutting air. So now that we got the tool up two or three feet above the part, it's just cutting air, it's coming down and cutting air. Okay. It only adds value when the tool hits the part. Same with stamping machines, we position our dies a good foot above the part. And when you look at it, these stamping machines are BA boom, BA boom, BA boom, and it doesn't look like it's a lot of time, but if you take 90% of that cycle and do the math on the millions of parts that you make a year, you're can to find how critical that really is, okay, so.

顺便说一句，我经常看到这种情况。刀具在空切空气。现在我们把刀具抬到零件上方两三英尺，它就只是在切空气，往下走也还是在切空气。只有刀具碰到零件的那一刻才产生价值。冲压机也一样，我们把模具停在零件上方足足一英尺的位置。你看着这些冲压机，嘭、嘭、嘭地一下下打，好像没花多少时间，但如果你把那个循环的 90% 拿出来，按你一年做的几百万个零件算一算，你就会发现这有多要命。

I mean, I've seen a.

我的意思是，我见过一个……

---

## [00:15:20] 那台只为取件的机器人，占了 40% 占地

I was just In Europe at a company and they actually had a robot. There's another pet peeve of mine on robots, so many misuses of robots. All this robot did was hover over a mold in an ejection molding machine, the mold opened up. Over a meter wide just because the robot would not fit in between the mold and all the robot did was grab the part, bring it out and drop it in a box. Why not a simple HANADASHI that blows off the part from the mold down below? It's free, gravity is free, get rid of the robot, they were proud of their TPM program on the robot.

我刚去欧洲一家公司，他们那里真有一台机器人。机器人还有一个让我特别不爽的地方，机器人被滥用的例子太多了。这台机器人干的事就是悬在注塑机的模具上方，等模具打开。模具开了一米多宽，就因为机器人塞不进模具之间，而机器人干的事不过是抓个零件、拿出来、丢进箱子。哦，对。为什么不用一个简单的 HANADASHI（重力下料滑道），靠重力把零件从模具上吹落到下面？这是免费的，重力是免费的，把机器人去掉。而他们还在为机器人的 TPM 项目感到自豪。

Why the hell you can do a TPM program on a robot when you don't need the damn robot? And the crazy thing is the robot consume 40% of the floor space.

你根本不需要这台破机器人，还搞什么 TPM 项目？更离谱的是，这台机器人占了 40% 的占地面积。

Of the whole molding footprint. It's mind boggling to me. People get enamored with these toys, all you're doing is using this robot to pull a part out of a mold. We can easily set a HANADASHI with a little bit air, air blowing that part out right into the box below, okay? So you know, it's it's it's it's these kind of things that we see here and we don't challenge them. Because we're not trained to look for these things. Okay.

占整个注塑区占地面积的 40%。我实在想不通。人们迷上了这些玩具，而你不过是用这台机器人把零件从模具里拉出来。我们完全可以装一个 HANADASHI，加一点气，把零件直接吹到下面的箱子里，对吧？所以，就是这类事情，我们看在眼里，却不去质疑。因为我们没被训练去看这些东西。好。

---

## [00:16:40] 我们被训练去看黄线、海报、看板

We're trained to look for yellow lines on the floor and you know, posters and gemba boards and focus on the gemba walk, how many gemba walks have you been on where anybody challenged the speeds and feeds of a piece of equipment. I'll bet you you haven't been on those, I bet you nobody has picked that up. And if if they have. God Bless him, okay? But I bet you the number is low, all right.

我们被训练去看地上的黄线，看海报、看现场看板，把注意力放在现场巡视上。你参加过多少次现场巡视，里面有人质疑过某台设备的进给与转速？我敢打赌你没遇到过，我敢打赌没人提过这个。就算有人提过，那也是菩萨保佑。但我敢打赌这个数字很低。

---

## [00:17:09] 70% 的产能机会，却还计划大买设备

Matter of fact, this one company I'm talking about had a 70. %。 Capacity.

事实上，我说的那家公司有 70% 的产能机会。

Opportunity. And they have this big capital spend in the next year that they can buy more molding equipment and robots. And I told the chief operating officer, you don't need to do that. You can get rid of these robots, tighten everything up, free up your floor space, they can build a new building.

70% 的产能机会。可他们下一年还有一大笔资本支出计划，要买更多注塑设备和机器人。我跟他们的首席运营官说，你不需要这么做。你可以把这些机器人去掉，把布局收紧，把占地腾出来，这样你连新厂房都不用建。

WHY you don't need to do this? If you're looking at the things I'm talking about now, you might say, come on, mark. Ten, fifteen, twenty seconds here and there, what's the big deal? Okay, let me do a little math for you.

你为什么不需要这么做？如果你现在看着我说的这些，你可能会说，得了吧，Mark。这儿省十秒、十五秒、二十秒，有什么大不了的？好，我给你算一笔小账。

---

## [00:17:45] 每件省 15 秒，一年就是 312 小时

Okay, let's just say. We were able to take 15 seconds. Out of a piece of equipment per part. Okay, when you look at all the tool changes and speeds and feeds, and by the way, 15 seconds is low. I'm using a very low number, so we take 15 you know, seconds out, let's say you have to make a hundred parts a day and you got three shifts, so that's 300 parts a day when you do this math out.

好，假设我们能从每台设备、每个零件上省下 15 秒。你把所有的换刀、进给与转速都算进去——顺便说，15 秒还是往低里说的。我用的是一个很保守的数字。假设省下 15 秒，再假设你一天要做 100 个零件、开三个班次，算下来就是一天 300 个零件。

That comes out to forty five hundred seconds of cycle time that the machine is waiting. Well it's not cycle time but it's it's wait time, okay? Forty five hundred seconds a day and if you're working on a 250 day calendar it's 1,125,000.

这样算下来就是 4500 秒，也就是设备在等待的时间。严格说这不是循环时间，而是等待时间。一天 4500 秒，按一年 250 个工作日算，就是 112.5 万秒。

I'm sorry, 1,125,000 seconds a year, which is 312 hours.

抱歉，是一年 112.5 万秒，等于 312 小时。

A productive time that you got programmed and locked into your equipment and into your programs, the machine cutting air, okay? What does this mean? It means that it's a tremendous impact on your capital equipment. It's a tremendous impact on your changeover time because by tightening up these, these, uh, the, these wasteful movements. You're giving yourself more time to do more changeovers. And you've heard me say before that, you know. The more changes for you to the better. Okay, the more changeovers the better.

这是你把程序编进去、锁死在设备里、锁死在程序里的生产时间，设备就在那儿切空气。这意味着什么？这意味着对你的资本设备有巨大的影响。对你的换型时间也有巨大影响，因为把那些、那些浪费的动作收紧之后——你就给自己腾出了更多时间去做更多换型。你们听我说过，换型次数越多越好。

---

## [00:19:15] 中尾：还是 1 万小时，但要做十倍换型

To here in Nakao, go back to him, my mentor, he said, how many hours does this plant spend on the changeover? We said 10,000。

回到中尾千寻，我的导师，他问，这个厂一年花多少小时在换型上？我们说 1 万小时。

Now your accountants going to look at that and say, yeah, we got to make that 5000 that's too much one longer batch so you don't have to changeover. Dumb, dumb, dumb, dumb. The cow says, I want you to still use 10,000 hours.

你的会计看到这个会说，对，得把它砍到 5000，1 万太多了，批量做大一点，就不用换那么多次。蠢、蠢、蠢、蠢。中尾说，我要你还是用 1 万小时，

But do 10 times as many changeovers in that timeframe. And what he was telling us was we have to drastically reduce our changeover time, do more changeovers, because we will then better match our production schedule to the way our customers consume and demand our product.

但在同样的时间里做十倍的换型次数。他要告诉我们的是，我们必须大幅缩短换型时间、做更多换型，因为这样才能让生产计划更好地匹配客户消费和需要产品的方式。

---

## [00:19:57] 换型降 50%，看板库存降 50%

Lead times come down, and I've got a mathematical formula I could send you to show you how a 50% reduction in changeover time, is a 50% improvement in your your Kanban inventory for that process and its related lead time. I'll be happy to send that model. Matter fact I did a an episode on that somewhere way back, I can't remember which one it was, but I'll be happy to send you that model.

交期就下来了。我手里有一个数学模型可以发给你，它显示换型时间降低 50%，该工序的看板库存和相关的交期就能改善 50%。我很乐意把那个模型发给你。事实上我很早以前专门做过一期节目讲这个，我记不清是哪一期了，但我很乐意把那个模型发给你。

Okay, assuming you can try to make every part every day and you could see the impact, not only will you see the impact on on changeover time, but if you reduce your cycle times. That also has a impact on the available time it gives you to to do changeover.

好，假设你能做到每天生产每种零件，你就能看到效果。不仅能看到对换型的影响，而且如果你缩短了循环时间，这也会影响你可用于换型的可用时间。

---

## [00:20:40] 第 8 集：资本支出用精益视角看

So. You know this is what we're looking at here, right. So. Back in episode eight, all the way back in episode eight I. And by the way, I'll be happy to send this to you as well. I'll give you my email at the end of this.

所以，这就是我们现在在看的，对吧。回到第 8 集，很早以前那期第 8 集，我……顺便说，这个我也很乐意发给你。节目最后我会留下我的邮箱。

When I was a CFO for George Koenigsaecker and Art Byrne at Danahersts jakebreak, before I got into manufacturing and before that I went to, you know, run the Danaher business system office and, and architect what we now call DBS.

我当初在丹纳赫旗下的 Jake Brake 给 George Koenigsaecker 和 Art Byrne 当 CFO。那是在我进入制造业之前，再往前我去了丹纳赫商业系统办公室，架构了我们现在叫 DBS 的东西。

---

## [00:21:18] 我做 CFO 时把传统财务指标全废了

I got rid of all the traditional financial measures, man, you know, I, I think many of you know I am the quote unquote father of lean accounting, uh, and lean accounting, you know, we again, we didn't sit there and say hey, let's invent lean accounting we just did what we thought was right. A lot of what we did at Danaher was stop doing stuff.

我把所有传统的财务指标都废掉了。我想你们很多人都知道，我算是所谓的「精益会计之父」，但我们当时并没有坐那儿说「嘿，我们来发明精益会计吧」，我们只是做了我们认为对的事。我们在丹纳赫做的很多事情，就是停止做某些事。

Not doing something different, just stop. I guess that is doing something different, but we just stop doing dumb stuff. That, you know, once we understood the principles of, of lean, we just stopped doing the things that were preventing us from getting there. And traditional cost accounting was one of those things. Direct costing and value stream costing was what we did, got rid of these overhead allocations which nobody understood, not even the accountants, OK and so what I'll talk about now part of that be, you know, besides target costing and new product development, value stream costing, I want to talk about how we looked at capital.

不是去做不一样的事，就是停下来。我猜那也算是做不一样的事，但我们只是停止做蠢事。一旦我们理解了精益的原则，我们就只是停止做那些阻碍我们达到目标的事情。传统成本会计就是其中之一。我们做的是直接成本法和价值流成本法，把那些没人看得懂的间接费用分摊全废掉——连会计自己都看不懂。所以我现在要讲的，除了目标成本法、新产品开发、价值流成本法之外，我还想讲讲我们是怎么看资本的。

Okay, because capital. I think I I said on episode what episode was that? Episode 28 um, uh, sorry episode eight all the way back to episode eight I talked about capex, okay.

因为资本这块。我记得我在哪一期说过？第 28 集，呃，抱歉，是第 8 集，很早以前的第 8 集，我讲过资本支出。

And uh.

还有……

---

## [00:22:38] 一年资本申请的年化节省额超过全年销售成本

When I first took over as CFO for, for George Koenigsaecker, I took one year's worth of capital capital appropriation requests and on the request had a a box set annualized savings.

我刚接任 CFO 的时候，把一年的资本拨款申请都拿过来，每份申请上都有一个栏目写着「年化节省」。

I added up all the annualized savings that we're going to get out of this capital spend and. And um. It came out to be greater than our cost of sales for the year.

我把这些资本支出能带来的年化节省全加起来，结果比我们当年的销售成本还高。

So I joked and went back to George Koenigsaecker and say, hey George, we should just stop making jakeb breakaks and just go and buy capital equipment, look at the money we're making on capital equipment, okay?

所以我开玩笑地回去找 George Koenigsaecker，说，嘿 George，我们干脆别做 Jake Brake 了，直接去买设备吧，你看我们买设备赚了多少钱。

---

## [00:23:20] 买的是战列舰，不是鱼雷艇

And you know, we were using inflated overhead rates and all kinds of erroneous assumptions in buying battleships instead of small rowboats or pt boats.

你看，我们用了虚高的间接费用分摊率，还有各种错误的假设，去买战列舰，而不是小划艇或鱼雷艇。

Okay, buying battleships that locked us into long cycle times, that pushed us onto a second shift because we couldn't meet attakt time on one shift, you know, things like that, right? Long changeover times.

买战列舰把我们锁死在长循环时间里，逼得我们开二班，因为一个班次达不到节拍时间，诸如此类，对吧？换型时间还特别长。

Extremely difficult to maintain the whole thing, right? So I changed our capex, uh, guidelines.

整套东西维护起来极其困难，对吧？所以我改了我们的资本支出准则。

---

## [00:23:55] 新准则里没有 ROI、NPV、EVA

And you're going to notice that nothing on here has says return on investment.

你会注意到，上面一条都没提投资回报率。

Net present value um. EVA was really big back then, economic value added all these measures, right. I got rid of him. Yeah, I was, I was a CFO and I got rid of them because they led us to the wrong conclusions, okay? You can't look at any one piece of equipment with a lean mindset and say that piece of equipment alone. Is going to provide value if it's not in concert a with lean principles in the cell that you put it in.

净现值，还有当时很流行的 EVA，经济增加值，所有这些指标。我把它们全废了。没错，我当 CFO，我把它们废了，因为它们把我们引向错误的结论。用精益的思维，你不能孤立地看任何一台设备，说这台设备本身就能创造价值——如果它和你把它放进去的那个流动单元里的精益原则不协同的话。

You've got to look at it as a part of the whole solution. So here are the question is when I was presented with a capital appropriation request, we call them, we call them, uh, capex or CARS capital appropriation requests C a RS.

你必须把它看作整体解决方案的一部分。所以问题是，当我收到一份资本拨款申请时——我们叫它 capex，或者 CAR，资本拨款申请，C-A-R——

---

## [00:24:53] 第一问：你为什么需要一台新机器

My first question is very open I. Why do you need a new machine?

我的第一个问题非常开放：你为什么需要一台新机器？

Okay? And you sit back and listen to the answer. And you get all kinds of things, okay. Well, because, uh, you know, the machine leaks, it's old, it's this, it's that, they give you all kinds of reasons. And by the way, there are some legitimate reasons, right. But let me tell you about old machines.

你往后一靠，听对方回答，你会听到各种各样的理由。因为机器漏油、机器老了、这个那个，他们能给你一堆理由。顺便说，有些理由是站得住脚的。但让我跟你说说「老机器」这件事。

New is not necessarily better. We were at one of our acquisitions in danner and I was with Nakao again. And an engineer came up to him and said, niks son, we need a new machine. And Nakao asked that first question, he said why do you need a machine. The engineer said, well, the machine is really old. How old is the machine?

新的不一定更好。我们在丹纳赫的一家收购企业，我又和中尾千寻在一起。一个工程师走过来跟他说，Nakao 先生，我们需要一台新机器。中尾问了那个第一个问题，他说，你为什么需要一台机器？工程师说，这台机器真的很老了。中尾问，多老？

The engineer said it's15 years old. So Nakao shook his head and he said, okay, well.

工程师说，15 年了。中尾摇了摇头，说，好，

---

## [00:25:54] 机器 15 年，你 32 岁

How old are you? He goes on 32. And Nakao said, looks like we need a new engineer too. Okay, so they couldn't stand. The excuse I need a new machine because it's old matter of fact when I saw the when I was running the operations for for the Asian business, I went to Hino motors part of Toyota and they were one of my clients and I wanted to see a similar machining line, so they showed me a connecting rod line and.

那你多大了？他说 32。中尾说，看来我们也需要换个新工程师了。好，所以这些理由站不住脚。「机器老了所以我需要新机器」这种借口站不住脚。事实上，我负责亚洲业务运营的时候，去过丰田旗下的日野汽车，他们是我一个客户，我想看一条类似的机加工线，他们就带我看了一条连杆线，

---

## [00:26:25] 日野连杆线：我们不造不良

Which was phenomenal, they had jidoka poka-yoke, you could not I asked the engineer, where do you put your defects? He says, DeLuzio we don't make defects in the cell.

那条线非常了不起，有自働化、防错，你根本……我问工程师，你们的缺陷放哪儿？他说，我们在这个单元里不产生缺陷。

And as I got to learn what they did in that cell, I saw that if you wanted to make a defect, you would not be able to. Okay, that's a good challenge for you, by the way, see if you can make your own defect, okay? Ah, if your process still allows you to, then you gotta to say, well, I didn't get it to where I need to be, right? But anyway, in that cell, in that connecting rod cell with my engineer and I, we spent the whole day there.

等我慢慢了解他们在这个单元里怎么做的，我发现，就算你想做出一个缺陷，你也做不到。顺便说，这是个不错的挑战，你试试看能不能自己做出一个缺陷。如果你的工序还能让你做出缺陷，那你就得承认，我还没做到该做到的程度，对吧？总之，在那个单元，那条连杆线，我和我的工程师在那儿待了一整天。

---

## [00:27:03] 那条线最年轻的设备也 10 岁

The youngest piece of equipment was 10 years old. Okay. The youngest piece of equipment was 10 years old.

最年轻的设备也有 10 年了。最年轻的设备都有 10 年了。

---

## [00:27:13] 第二问：有没有替代方案

Right. The next question I ask is there an alternative. Can we do something else?

好。我问的第二个问题是：有没有替代方案？我们能不能换个做法？

You know, I was just with a client and they had a process that turned apart inner diameter and outer diameter. And together, the cycle times of those equipments, those two pieces of equipment was well under TCT time, okay? You know, we had like a 502nd tac time and I think the total combined machine cycle time was 280 seconds, something like that, right.

我刚跟一个客户在一起，他们有一道工序，要车零件的内径和外径。那两台设备的循环时间加起来，远远低于节拍时间。当时节拍时间大概是 500 秒，而两台机床合计的循环时间我记得是 280 秒左右，差不多这样。

So I asked the question, I said why can't we, uh, fixture a part.

所以我问，为什么我们不能用一套工装夹具把零件装夹好，

To do the inner diameter and the outer diameter all in one machine since we're so, you know, under takt time, we had freed up a piece of turning equipment which they were planning on buying another one in the capex budget for next year. Okay. And they gave me all the reasons why, well, you know, the way we fixture it, we can't get into the ID totally because the fixtures in the way, well, is there a way that we can think about, you know, redesigning the fixture? So it's universal. Not only for this size part, for maybe some other parts as well that are similar but different sizes and.

在一台机器上一次把内径和外径都加工完？既然我们离节拍时间还有那么大余量，我们就腾出了一台车床，而他们本来还打算在下一年资本预算里再买一台。好。他们给我列了一堆理由：我们这样装夹，夹具挡着，刀具进不到内孔里面去。那能不能想想重新设计夹具？让它通用，不只适用这个尺寸的零件，也许还能用于其他类似但尺寸不同的零件，

And and be able to fix your one time. One load, one unload. And do both ID and o d and this engineer to his credit, he said, you know, I got about four different ways in my mind that I think we can do that and I'm sure one of them will work.

而且一次就能装夹好。一次装、一次卸。内径和外径一次做完。这位工程师很不错，他说，我脑子里大概有四种做法，我相信总有一个能成。

---

## [00:28:48] 那位说「我有四种办法」的工程师

I love that guy he he his name was Sid and I called him a moonshine Sid. I gave him a nickname because he had that. Alternative attitude. Like let's go back and experiment let's go see what we can do there I like that idea. Let's see what we can do okay, that's the mindset you need this, this kid had some really good uh, talent but he also had the right mindset you can have talent, not the right mindset and you you you're sunk. So anyway, is there an alternative.

我很喜欢这家伙，他叫 Sid，我管他叫「月光 Sid」，我给他起了个外号，因为他有那种另辟蹊径的态度。就是「我们回去试一试，看看能搞出什么来」。我喜欢这个思路。看看我们能做什么。这才是你需要的心态。这小伙子很有才华，但他同时也有正确的心态。你可以有才华，但心态不对，那你就完了。总之，有没有替代方案。

---

## [00:29:18] 第三问：你在旧机器上做过哪些改善

Tell me about the kaizens you did on the old machine. Did you take out speeds and feeds? Did you try to improve changeover or whatever reason you're giving me as to why you think you need a new machine? Okay, will the new equipment meet your takt time.

跟我说说你在那台老机器上做过哪些改善。你有没有去动过进给与转速？还有，针对你给我的那些理由，你有没有试过改善换型？好，新设备能不能满足你的节拍时间？

Okay, now and in the future, I remember setting up a cell with a client, and let's just say the takt time was two minutes and each of the five machines in a one-piece flow environment, uh, met, met, met t time, okay.

现在和将来都要满足。我记得给一个客户建了一个单元，假设节拍时间是两分钟，单件流环境下那五台机器每台都能满足节拍时间。

I don't know, a year later or so I came back and the engineers said, mark, you go see a new piece of equipment that we bought. In that cell that you created last year, you know, first, the first thing in my mind, it's like, oh boy, uh, you know, red flags went off and I'm like, oh boy, okay, let's go see what they got there was this huge battleship of a machine.

大概一年后我回去，工程师们说，Mark，你来看看我们买的一台新设备。就在你去年建的那个单元里。你知道，我脑子里第一个念头就是，坏了，红灯全亮了。好吧，去看看他们搞了什么。结果是一台巨大的战列舰式设备。

And mark the 10.

记住这个 10。

---

## [00:30:15] 五台两分钟，换成一台六分半

The 10 minutes of cycle time. That your cell had when he add up all the cycle times of each of the five pieces of equipment. Let's just argue there were two minutes each for maths sakes, okay, they weren't even, but we can now do that all 10 minutes in six and a half minutes.

那 10 分钟的循环时间。也就是当他把你那个单元里五台设备各自的循环时间全加起来时，你单元的总循环时间。为了好算，我们就假设每台两分钟，好吧，其实并不平均，但我们现在能把原来 10 分钟的量在六分半里做完。

Really? Well, congratulations on one machine, you do it in six and a half minutes instead of five machines that has a drop off rate of takt time, two minutes. So I asked the first question, I said what's your takt time? Did you change.

真的吗？好，恭喜你，用一台机器，你用六分半做完，而不是原来的五台机器——那五台机器的产出节奏是每两分钟一件。所以我问了第一个问题，我说：你们的节拍时间是多少？变了吗？

---

## [00:30:47] 于是被迫开二班三班

still around two minutes. So I looked at them and I said, well, how's your second and third shift doing.

还是两分钟左右。于是我看着他们说：那你们的二班、三班干得怎么样？

How did you know? We had to put a second and third shift on. Because your' freaking takt times two minutes, your cycle time is got to tell me is six and a half minutes, you can't make all your parts on the first shift like we were in the other cell.

你怎么知道？我们不得不开了二班和三班。因为你们的节拍时间就是两分钟，而循环时间你刚告诉我六分半，你不可能像我们另一个单元那样，一个班就把所有零件做完。

You just put yourself onto a second and third shift. Come on guys, you know you probably work weekends because I'm sure this thing doesn't run all the time, I'm sure you got long changeovers and even at six and a half you don't have enough hours in a three shift operation to do it in five days.

你是自己把自己推上了二班和三班。得了吧，你们估计周末还得上班，因为这玩意儿肯定不是一直在跑，换型肯定很长，就算是六分半，三班倒的工时也不够你五天干完。

Let's do the math. Okay, so here's a case where the engineers got really enamored with all the bells and whistles on this big piece of equipment, and some machine vendor came in and sold it to them, never asked what the requirements were, never asked what their takt time was, because he probably didn't understand what takt time is, OK? I'm telling you right now, machine vendors are not your friends and these engineers that want to go out and buy these large pieces of capacity.

算算就知道。好吧，这个例子就是这样：工程师被这台大设备上各种花里胡哨的功能迷住了，某个设备供应商跑来把它卖给了他们，从没问过需求是什么，从没问过节拍时间是多少，因为那家伙大概根本不懂什么叫节拍时间，懂吗？我现在就告诉你们：设备供应商不是你的朋友，而那些想出去买这种大产能设备的工程师——

Are enemies of your company and they need to change, okay? Now I'm going to talk about moonshine concepts in a minute, right? And we relate back to this particular story.

是你们公司的敌人，他们必须改变，好吗？接下来我要讲月光工程的概念，对吧？然后我们再回到这个故事上来。

---

## [00:32:06] 第四问：做过工序产能分析吗

Have you prepared a process capacity analysis for the new equipment? Is it capable okay of meeting your your capacity? It's similar to does' it meet takt time, right. Will the equipment fit into a flow cell or will it cause you to batch parts? Will bring you to a batch operation. What is the changeover time?

你为新设备做过工序产能分析吗？它有能力满足你的产能吗？这跟「它能满足节拍时间吗」是一回事，对吧。这台设备能放进流动单元，还是会逼着你按批量做零件？会不会把你拖回批量作业？换型时间是多少？

---

## [00:32:27] 六分半钟里怎么保证质量

How will you assure quality in this machine now that you're doing everything in six and a half minutes? I no longer have five checks after each process. Okay. Are you checking the process internally?

既然你要在六分半里做完所有工序，你在这台机器上怎么保证质量？后面不再有五道工序各查一遍了，对吧。你在工序内做检测吗？

Okay, there's all kinds of probes that you can use to do that. Now you don't even need to use ACM m. All right. A rent a Sha Pro, you know John Boucher. Who I think is the greatest moonshine guy on the planet next to Nakao. Works for lean horizons. And he put these menne Shaw PE probes in and.

好吧，有各种各样的测头可以做这件事，现在你甚至不需要用三坐标测量机了。对，就是雷尼绍（Renishaw）那种测头。你知道 John Boucher 吧——在我看来，除了中尾，他是这个星球上最厉害的月光工程高手。他在 Lean Horizons 工作。他装了这些雷尼绍测头，然后——

---

## [00:33:04] 在线测头：把质量做进工序

It checks quality along the way, it's built in quality, okay.

它在过程中一路检测质量，这就是把质量做进工序，懂吧。

So what is the changes? How do you can assure quality? What's the Cpk not only of the equipment. Right, but of your whole whole process, right.

所以改动是什么？你怎么保证质量？过程能力指数不光看设备——对，要看整个流程的，对吧。

---

## [00:33:19] 要增加什么技术能力与资源

What are the technical capabilities and resources that we have to add a lot of? Hey, we took this same three operators, okay, great, but we had to add two technicians. At three times the cost, okay. Have to program these robots and these other pieces of crazy equipment that we seem to buy, um.

我们必须额外增加多少技术能力和资源？嘿，我们还是那三个操作员，好，很棒，可我们得再加两个技术员。成本是三倍，对吧。还得给这些机器人、还有我们好像特别爱买的各种奇奇怪怪的设备编程，嗯。

---

## [00:33:42] 能不能不干扰操作员地维护

And can it be maintained without the interference of the operator? I was just with a client not too long ago and their equipment was a separate there they created what they call the cell, but the equipment was separated by about, well, I don't know, four or five feet. Which meant the operator had to walk that distance and multiply by two because they have to walk back.

还有，维护这台机器会不会干扰操作员？不久前我刚去过一个客户那儿，他们管那叫「单元」，可设备是分开摆的，彼此隔了大概——我也说不准——四五英尺。这意味着操作员得走这段距离，还得乘二，因为要再走回来。

And it's all because of maintenance, the door the way the door opened, it opened wide and they needed clearance with the next machine for the maintenance guy to get in I said well can't you reengineer these doors, so if they slide up.

而这全是为了维修——门开的方式，门开得很大，为了维修工能进去，得跟旁边那台机器留出间隙。我说，你们不能把门重新设计一下，改成往上滑吗？

Or put what he needs to do towards the back of the machine and get your coolant in your, in all your, in your, and all your other equipment, ancillary equipment behind the machine so that you reduce an operator walk time. Okay? So these are the kind of questions that we ask. So those, those are the questions we would ask on a capital appropriation request. No ROI, no net present value, none of that crap.

或者把维修要动的东西移到机器后部，把冷却液、还有所有其他辅助设备都放到机器背后，这样就能减少操作员的走动时间。懂吗？这些就是我们问的那类问题。这些就是我们在资本申请上会问的问题。没有投资回报率，没有净现值，那些废话一概没有。

---

## [00:34:44] 我没办法把 ROI 存进银行

I don't know how you take ROI to the bank. I I challenged the CFO a couple months ago, hey, I want to get in your car and I want you to take me to your local bank and I want to see you write a deposit slip for ROI.

我不知道你怎么把投资回报率拿到银行去。几个月前我跟一位 CFO 叫板：嘿，我要上你的车，你带我去你们当地那家银行，我要看你填一张投资回报率的存款单。

I'd love to see that, I'd love to see you do that, okay. Of course you can't, right? So, um.

我真想看看，真想看你填一次，好吧。当然你填不了，对吧。所以，嗯。

That's way back on episode eight the whole uh, issue with with capex appropriation requests matter of fact the uh the episode was called capex through a lean lens okay now and again, I'll be happy to send that to you too of that guideline um.

这要追溯到第 8 集，整个关于资本申请的话题，那集其实就叫《用精益的视角看资本支出》，好吧。回头我也很乐意把那份准则发给你。

---

## [00:35:31] 第 28 集讲过 moonshine

We talked about moonshine on episode 28, a little bit of background on moonshine, uh, uh, Chihiro Nakao, who I've talked to on this podcast and others, uh, of this episode and others, uh, was our sensei and he was different than most of the Shingijutsu consultants, perfect fact, he was different than all of the Shingijutsu consultants.

我们在第 28 集聊过月光工程，讲了些月光的背景。中尾千寻——我在这个播客和其他场合都采访过他——是我们的老师，他跟大多数新技术公司（Shingijutsu）的顾问都不一样，事实上，他跟所有新技术公司的顾问都不一样。

---

## [00:35:51] 为什么叫 moonshine：禁酒令与 NASCAR

He is known as the father of moonshine FOM matter of fact he makes his son call him that and WHY moonshine? Ah, for you people in, in, in outside the United States. Ah, you heard our racing? Uh, that's really big here. It's called NASCAR, okay and.

他被称为月光工程之父，事实上他还让他儿子这么叫他。那为什么叫月光？啊，对美国以外的人说一句。你们听说过我们的赛车吗？那在这儿特别火，叫 NASCAR，好吧，而且——

Back in prohibition when it was illegal to drink alcohol. And own alcohol. All of these moonshine stills popped up in the backwoods of places like right here in North Carolina where I am, okay? Matter of fact, North Carolina is the home of NASCAR, right? And all throughout the south into, you know, Georgia and South Carolina and Florida and all different places and.

那是在禁酒令时期，喝酒是违法的，拥有酒也是违法的。所有那些私酿蒸馏器就在偏远林子里冒出来，比如我现在所在的北卡罗来纳这种地方，懂吧？事实上，北卡罗来纳就是 NASCAR 的故乡，对吧？整个南方都是，一直到佐治亚、南卡罗来纳、佛罗里达这些各个地方，还有——

The moonshine. Distilleries that were created were created with a. Garbage cans and garden hoses and stuff like that, right? Anything you get your hands on.

那些私酿酒坊，是用——垃圾桶、花园水管之类的东西搭出来的，对吧？手边有什么就用什么。

---

## [00:36:55] 中尾的想法：我们得自己造设备

So Nakao had the idea of, hey, we need to create our own equipment. In a similar fashion. Which is where he got the idea of moonshine, and by the way, just a little side note, NASCAR got invented because the people who ran these moonshine, ah, stills had to have automobiles. That were faster than the local police and sheriffs. Okay, so that they had to escape across state lines, and once you're across state lines, the, you know, for example, from North Carolina to South Carolina, if you're being chased by a North Carolina, uh, police, sheriff, state cop, whatever.

所以中尾有个想法：嘿，我们得自己做设备。用类似的方式。「月光」这个名字就是这么来的。顺便说个小插曲：NASCAR 之所以出现，是因为那些经营私酿酒坊的人需要汽车——得比当地警察和治安官的车更快。这样他们才能逃过州界。一旦过了州界——你知道，比如从北卡罗来纳到南卡罗来纳，如果你正被北卡的警察、治安官、州警之类的追——

Once you cross the South Carolina line, he can't touch you. Okay? So they had to come up with these cars that were faster so that they could escape the police. That's where NASCAR got born, believe it or not, right out of the whole moonshine thing. But Nakao really glamored onto the whole moonshine. There's a lot more to it to matter. Fact we did an episode on moonshine with John Boucher way back in episode 28 And I'd encourage you to go look at that. But here's the idea. Moonshine in, in, in the moonshine room.

一旦你跨过南卡的州界，他就动不了你了。懂吧？所以他们得造出更快的车，好甩掉警察。NASCAR 就是这么诞生的，信不信由你，直接从私酿这摊事里出来的。但中尾是真的被整套月光工程迷住了。这里面还有很多门道。实际上我们早在第 28 集就跟 John Boucher 做过一期关于月光工程的节目，我建议你去看看。但思路是这样的。月光，在那个月光室里。

---

## [00:38:04] 月光室：管理者不许进，没有排程

The engineers go in the. Management's not allowed, no schedules, they go in and they contemplate how to build your own equipment that meets all the criteria I talked about with, uh, with the capex spend, right.

工程师走进去——管理层不许进，没有进度表，他们进去琢磨怎么做出自己的设备，满足我刚才讲的那些关于资本支出的标准，对吧。

And you create these chaku-chaku lines, you create um.

然后你做出这些着着（chaku-chaku）线，你做出，嗯——

chaku-chaku lines you create HANADASHI a quick changeover even no changeover, uh, that type of thing right.

着着线，你做出换型极快、甚至无需换型的设备，呃，诸如此类，对吧。

And the concept is this, if you and I are competing against each other.

理念是这样的：如果你我在互相竞争——

---

## [00:38:41] 同样的材料、人力、设备，差别只能来自怎么用

In whatever business. You and I can go out and buy the same, same materials.

不管什么行业。你和我都能出去买同样的材料。

We can go and buy the same labor. And we can also go out and buy the same equipment.

我们能雇到同样的劳动力。我们也能买到同样的设备。

And I guess it is what you do with that equipment that's going to give you the strategic competitive advantage with quality reduction of lead time and all that stuff, right.

我想关键在于你拿这些设备做什么，这才会给你带来战略竞争优势——质量、缩短交付周期这些，对吧。

Well. When you, when you when you do that. We can go out and buy equipment and I could do a great job on changeover and I can make improvements and that will be an advantage for me I. Short term. Couple three years until my. Competition figures out how to do it as well.

这个嘛。当你，当你这么做的时候——我们都能买设备，我可以把换型做得很好，我可以做改善，那对我是有优势——短期的。两三年，直到我的竞争对手也学会怎么做。

But if you build your own equipment, that takes all of the institutionalized waste that equipment vendors put into this equipment.

但如果你自己做设备，那就能把设备供应商塞进这些设备里的那些制度化浪费全部去掉。

And create it on your own. Taking a stamping press that's as big as the house to make a little part.

自己造出来。就像用一台跟房子一样大的冲压机去做一个小零件——

Then also you say, you know what my whole idea is I want to make.

然后你还会说，你知道吗，我的整个想法是，我要造——

---

## [00:39:53] 做一台不比零件大多少的机器

A machine that's no bigger than the part that it makes. Ah, maybe you won't be able to get down to that. But you can reduce the footprint and the size of this equipment, take a look at your parts and take a look at how big the equipment is, and ask yourself why do I have this big piece of equipment making this small little part. I see it all the time, okay. So you, you create moonshine and you develop flow.

一台不比它加工的零件更大的机器。啊，也许你做不到那么极致。但你可以缩小设备的占地和体积。看看你的零件，再看看设备有多大，然后问自己：我为什么要用这么大一台设备去做这么小的一个零件？我天天见到这种情况，好吧。所以你做出月光设备，你建立起流动——

You develop low or no changeo over, you build in your quality, you've got your ability to flex your capacity up and down as your takt time changes. Right. Uh, you're taking all the waste out and all that, but you're building it in, nobody in the world will have that capability if you build it yourself, and you just created an unbelievable competitive advantage.

你把换型做到很短甚至没有，你把质量做进去，你获得了随着节拍时间变化上下调整产能的能力。对吧。呃，你把所有浪费都去掉了，而且是把这些做进了设备里。如果你自己做，全世界没人会有这个能力，你就此创造了一个难以想象的竞争优势。

Now with one client we're dealing with, they were not only going to buy all this extra capital in, you know, create another facility which we stopped them from doing, but. But they were going to go out and acquire their competition.

我们服务的一个客户，他们不光要买这一大堆额外资本设备、还要再建一个厂——这个我们给拦住了——而且——而且他们还打算出去收购竞争对手。

And I said to the managing director, why would you do that. You don't need their equipment.

我对那位董事总经理说：你为什么要这么干？你不需要他们的设备。

You don't need the people and you don't need their facility.

你不需要他们的人，也不需要他们的厂。

---

## [00:41:15] 别收购对手，直接拿走它的市场

Why would you go buy them? Why don't you just take their market share.

你为什么要去买他们？你为什么不直接把他们的市场份额拿过来？

Because you're going to be you sell it to the same customers. Same OEM MS so what? Why don't you just go to those customers say, oh yeah, by the way, my lead time now instead of 24 days. Is two days, that's what we got them down to. And you don't not only have to carry the inventory, we're going to be as flexible as, so you call on, you call it at, at nine o'clock this morning, we'll have something for you this afternoon. Will be that flexible for you because our lead times are so low and oh yeah, by the way, our quality is better than anybody because we built that into our process.

因为你们卖给的还是同一批客户。同样的 OEM。那又怎样？你为什么不直接去找那些客户说：哦对了，顺便说一下，我的交付周期现在不是 24 天了——是两天，我们把它压到了这个水平。而且你不光不用压库存，我们还灵活到——你今天早上九点打电话来，我们下午就能给你货。我们能对你这么灵活，因为我们的交付周期太短了；哦对了，顺便说一句，我们的质量比谁都好，因为我们把质量做进流程里了。

Guess what? Who are they going to give the business to? Especially if you're selling into distribution.

你猜怎么着？他们还会把生意给谁？尤其是当你卖给分销商的时候。

Who gets measured on GI Roy gross margin? Return on investment? What do you think the biggest investment is? It's inventory.

分销商考核的是什么？毛利率、投资回报率。你觉得他们最大的投资是什么？是库存。

I talked about the fact that we did this with a temperature controller business In England.

我讲过我们在英国一家温控器企业做过这件事。

---

## [00:42:12] 英格兰温控器：28 天到 3 天

And we went from 28 days down to three days lead time. And we beat the pants off of Honeywell and Siemens, who we were competing with small little company in Brighton, England. And their volume went from. 30,000 units a year to 110,000 units in a year just because we were better suppliers. Our customers didn't have to keep all the inventory, our quality was better and we beat all the big boys. Okay, so.

我们把交付周期从 28 天降到了 3 天。我们把霍尼韦尔和西门子打得落花流水——我们只是英格兰布莱顿一家小公司，却在跟他们竞争。他们的产量从每年 3 万台涨到一年 11 万台，就因为我们供应商做得更好。我们的客户不用压那么多库存，我们的质量更好，我们把所有大块头都打败了。好，所以——

---

## [00:42:46] 设备可以变成战略武器，但要靠价值销售讲出来

You could turn your equipment into a strategic competitive weapon.

你可以把设备变成一件战略竞争武器。

Obviously you get get your salespeople to be able to know how to sell it from a value selling perspective, but by the way, the latest episode I just did. With my friend Randy fritzu from Danaher, he's now consulting and we talked about value selling. And how you actually take all these newfound capabilities that you create with lean and. In. Not only win business but I. Even in a commodity business, you can get price.

当然，你得让你的销售人员懂得从价值销售的角度去卖它，不过顺便说一句，我刚做的最新一期——是跟我在丹纳赫的朋友 Randy Fritzu 一起做的，他现在做咨询，我们聊了价值销售。以及你如何真正把这些用精益创造出来的新能力——不仅能赢下生意，而且——即使在大宗商品化的行业里，你也能拿到价格。

You can get price so. It all tie, that's why this is an enterprise wide business system, it all ties together, right? When' do you any good to reduce your changeo over times by 90% if your sales guys don't know about it. And don't know that you and nobody has the wherewith thought of going to change lead times. Okay with the customer. And we're still thinking along traditional ways because we haven't tied everybody in. So anyway. How do you get real breakthrough on this? Or first of all, you could start with your existing equipment.

你能拿到价格，所以——这些都串在一起，所以它才是一个全企业范围的业务系统，全都连在一起，对吧？如果你把换型时间缩短 90%，可你的销售不知道，那对你有什么好处？他们不知道你已经做到了，也没人有那个意识去跟客户谈改交付周期——跟客户谈，对吧。我们还在按传统思路想问题，因为我们没把所有人串起来。总之。你怎么才能在这方面取得真正的突破？首先，你可以从现有设备开始——

And do the things I just mentioned, okay, with feeds and feeds and all the other stuff. But ultimately, you want to get to a point where you're building your own equipment.

去做我刚才提到的那些事，好吧，改进给、转速这些参数之类的东西。但最终，你要走到自己做设备这一步。

And that's where moonshine comes in, and we're going to be doing a lot more.

月光工程就是干这个的，我们以后会做更多——

---

## [00:44:11] 他们要做一门 moonshine 的课

On moonshine, a matter of fact we're going to be putting together a a course for moonshine. Uh, nobody out there is doing that and if they are, they don't have the skill and talent to really do it. I know the players out there and. And, uh, and I feel, you know, John Boucher, for example, to me is the best I've ever met. In terms of engineering. And in terms of the whole moonshine, uh, uh, uh, methodology, okay, uh, and he's got the, he's got the track record to prove it started out as a tool die. A tool and diey apprentice and worked his way all the way through all the engineering degrees and everything else and then he basically was a.

关于月光工程的内容。事实上我们正准备推出一门月光工程的课程。呃，外面没人做这个，就算有，他们也没有真正做这件事的技能和人才。外面那些玩家我都认识，而且——而且，呃，我觉得，你知道，比如 John Boucher，在我看来是我见过最好的。从工程角度讲。以及从整套月光工程方法论来讲，好吧。他有实绩能证明这一点——他是从模具钳工做起的。从模具钳工学徒做起，一路读完了所有的工程学位之类的东西，然后他基本上成了——

Chihiro nako's protege when it came to three p. And moonshine, okay, so we're gonna do a lot more on that and so stay tuned for that as, as, as time goes on. Okay.

中尾千寻在 3P 上的门徒。还有 moonshine，好，这个我们后面还要讲很多，所以请持续关注，随着时间推移我们会继续深入。好。

mark@lean911.com is the email mark@lean911.com and I'll be happy to send you the changeover model that I talked about earlier and also the capex, uh, the capex, uh.

mark@lean911.com，邮箱就是 mark@lean911.com，我很乐意把我前面讲过的换型模型发给你，还有那个资本支出……呃，那个资本支出……

---

## [00:45:31] 必须把 CFO 拉上船

Guidelines okay and you can get those off of you know off of uh, episode eight going all the way back to uh, that because I do show those guidelines on that episode but if you want me to send you the powerpoint slide on I can, I can easily do that you got to get your CFOs on, on job on board though okay if you don't get your CFOs on board with this forget it okay and and I have all kinds of. Episodes on that matter of fact episode 78 the CS CFO versus lean, the fight that gets lean leaders fired because CFOs don't get what we're doing, they're still, their heads are stuck in traditional financial management and they don't understand how.

准则，好，这些你也可以从……你知道，从……呃，第 8 集里拿到，一直往前翻到那一集，因为我在那集里确实展示了这些准则，但如果你想让我把那个 PowerPoint 幻灯片发给你，我可以，我很轻松就能做到，不过你得把你的 CFO 拉上船，明白吗？如果你不让 CFO 参与进来，这事就别谈了，好吗？而且我还有各种各样的……关于这个的节目，事实上第 78 集就是《CFO 对决精益》，这场斗争会让精益领导者被炒掉，因为 CFO 们不理解我们在做什么，他们还……他们的脑袋还卡在传统的财务管理里，他们不明白……

Detrimental. Their mindset, processes and measures are to a lean transformation. So we don't get that fixed, okay? And it may not matter, right? Because you'll, you'll run into roadblocks that I talk about on episode 78. Okay. I hear my dog barking in the background, it looks like he's ready for lunch but uh, and I guess so am I but anyway, thank you very much again, episode 81 your machines are lying to you and so are your equipment vendors the hidden waste most manufacturing engineers. Ignore. Check it out. And. Email me with any questions and if you want those files let me know and God Bless, thanks for listening and I.

这些东西有多大的破坏性。他们的思维模式、流程和考核指标对精益转型来说是多大的伤害。所以这个问题不解决，行吗？而且可能也无所谓，对吧？因为你会撞上我在第 78 集里讲的那些路障。好。我听到背景里我家的狗在叫，看样子它是准备吃午饭了，不过……我估计我也一样，但不管怎样，再次非常感谢你，第 81 集，《你的机器在骗你，你的设备供应商也在骗你》，大多数制造工程师忽视的隐性浪费。去看看。然后，有任何问题给我发邮件，如果你要那些文件就跟我说，上帝保佑你，感谢收听，我……

---

## [00:47:15] 片尾

Stay lean. Thanks for listening to the Lean 911 podcast. I'll be happy to address your questions or feedback on future episodes emailme@mark@lean911.com.You can check out our other episodes by visiting our website site at lean911.com or our YouTube channel. Wherever you listen to podcasts, this is your host, Mark DeLuzio. Thanks for listening.

保持精益。感谢收听 Lean 911 播客。我很乐意在以后的节目里回答你的问题或回应你的反馈，发邮件到 mark@lean911.com。你可以访问我们的网站 lean911.com 或者我们的 YouTube 频道来查看其他节目。无论你在哪里收听播客，我是你的主持人 Mark DeLuzio。感谢收听。
