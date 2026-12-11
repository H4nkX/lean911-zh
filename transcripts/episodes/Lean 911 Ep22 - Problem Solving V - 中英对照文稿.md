# Lean 911 — Episode 22: Problem Solving V — Types of Problems（问题的类型）（中英对照）

**播客：** Lean 911　|　**主讲：** Mark DeLuzio（Lean Horizons Consulting 总裁兼 CEO，丹纳赫业务系统首席架构师）
**时长：** 约 22 分 13 秒　|　**段落条目：** 187 条　|　**说明：** 对照文稿，未生成 SRT 字幕

> 英文侧保留口语原貌（已修正人名与术语：Mark DeLuzio / Deming / LEGO / John Shook / poka-yoke / hidden factory / 七大浪费 等）。
> 时间轴来自语音识别分段，长句按句号切分、时间按字数比例分配。

---

## [00:00:05] 片头

Thanks for tuning in to the Lean 911 podcast where you'll have a voice directly from the gemba. I will rely on my three decades of lean successes as well as my failures to answer your most challenging questions regarding your lean transformation. I'm your host, Mark DeLuzio, President and CEO of Lean Horizons Consulting. and the principal architect of the Danaher Business System. Looking forward to your questions. Now let's go to the gemba. Hi.

感谢收听 Lean 911 播客，在这里你能听到来自现场（gemba）的直接声音。我将依靠我三十年精益的成功经验、以及同样多的失败教训，来回答你关于精益转型最具挑战性的问题。我是你的主持人 Mark DeLuzio，精益地平线咨询公司总裁兼 CEO，也是丹纳赫业务系统的首席架构师。期待你的提问。现在让我们去现场吧。嗨，

---

## [00:00:30] 开场：第 22 集——问题解决系列第五集：问题的类型（第六集在路上）

mark de luuzio here. Uh, welcome to episode number 22. And this is going to be a part five.

我是 Mark DeLuzio。欢迎收听第 22 集。这是

Of my problem solving series, which this one's called types of problems and I said earlier that there were going to be five.

我的问题解决系列的第五集，这一集叫「问题的类型」。我之前说过这个系列会有五集，

Parts to this problem solving series and there may be more in the future. Well there will be another one, there will be a part six coming up after this one but anyway this one here I want to talk about types of problems.

以后可能还会更多。其实还会再有一集——这一集之后会有第六部分。总之，这一集我想谈谈「问题的类型」。

---

## [00:01:03] 更新迟到的说明：印度客户之行、每月 1 号与 15 号发布、今晚「批量录制」的自嘲

And before I do that by the way we're a little bit behind on our on our podcast. I was in India for two weeks, it's my fourth time this year being there and we've got a great client over there that we're working with and it's, I love going there, people are great and these guys really want to get better and it's so much fun to work with them and and see their enthusiasm every time we leave, they're more excited than we, we when we got there. So anyway we're a little bit behind on our. Posting so this one here should have been the November first uh podcast, and it's going to be a little bit late but we'll get back on track on the on the 15TH, we post every first and 15th of the month so we'll get back on track because tonight I'm going to be doing a bunch of them in batch.

在这之前顺便说一下，我们的播客有点落后了。我在印度待了两周，这是今年第四次去。我们在那边有一个很棒的客户，我很喜欢去那里：人很好，而且他们真心想变得更好，跟他们合作特别有意思——每次我们离开时，他们比我们刚来时还要兴奋。总之，我们的更新有点落后了。这一集本该是 11 月 1 日的播客，会稍微晚一点，但我们会在 15 号回到正轨——我们每月 1 号和 15 号各发一期。因为今晚我要批量录好几集。

I know that's bad for a lean guy to say I'm going to do batch, but maybe I'll change my shirt so that everybody who's watching thinks that I'm actually doing them at a different time, so they think I'm practicing one piece flow but anyway, um, but anyway, let's talk about types of problems now before I get into the types of problems.

我知道一个精益人说「我要批量做」很不好笑——也许我会换件衬衫，让看的人以为我是在不同时间录的，以为我在践行单件流。总之，我们来聊聊「问题的类型」。在进入正题之前，

---

## [00:02:07] 故事：圣路易斯化工公司——没有标准的 CEO 指责员工「犯错」

I want to tell you a story. I was at a potential client, well I guess it was a client which I ended up deciding not to work with.

我想先讲个故事。我当时在一家潜在客户那里——严格说是客户，但我最后决定不跟他们合作。

呃。 And we're at this company was in St. Louis, is a chemical company and and The CEO was a chemical engineer.

这家公司在圣路易斯，是家化工公司，CEO 是个化学工程师。

And he could not understand why all these different mistakes were being made.

他怎么也想不明白：为什么会有这么多各种各样的错误。

And his people were making all kinds of mistakes and, and you know, they're dealing with chemicals, so it's kind of a big deal and by the way, they had unbelievable safety violations at this company, uh, in so many different aspects, but that's a another story for another day, so.

他手下的人一直在犯各种错误，而且他们处理的是化学品，这可不是小事。顺便说一句，这家公司的安全违规多到难以置信，方方面面都有——不过那是另一天的故事了。

We got, he wanted me to address his his team, there were about 30 people in the room, all good people, I got to talk to them and all these people wanted to do the right thing, right. And he stood up in front of them and says, how can I get these people to engage right in front of them and, and how was it that they keep making all of these mistakes.

他要我给他的团队讲讲，房间里大概有 30 个人，都是好人，我有机会跟他们聊：这些人都想把事情做对，对吧。然后他当着他们的面站起来说：我怎么才能让这些人有参与感？他们怎么老是在犯这些错误？

---

## [00:03:13] 30 人里只有 3 个化学工程师、3 个里只有 2 个知道两药不能混——你怎么知道他们犯了错？

Now he had no standards established anywhere, okay and he was complaining at this point about mixing chemical a with chemical b and everybody should know that those two chemicals can't be near each other, and in all this right so so I asked first asked the question well how many people here are chemical engineers like uh let's just call him Charlie, uh wasn't his name but and uh only three people out of the 30 raised their hands, okay uh, how many people know that. That chemical can't be mixed with that chemical and uh, believe it or not, two of the three engineers raised their hand, uh, which is kind of scary, um, so, um.

而他在任何地方都没有建立过任何标准。他这时正在抱怨「把化学品 A 和化学品 B 混在一起」——每个人都应该知道这两种化学品不能放在一起——等等。所以我先问了个问题：这里有多少人是化学工程师？我们姑且叫他 Charlie 吧（这不是他的真名）。30 个人里只有 3 个举了手。好。那多少人知道这种化学品不能和那种化学品混？信不信由你，三个工程师里只有两个举手。这有点吓人。

I looked at The CEO and at this point, once he did that, I said, I'm not working with this idiot, okay, sorry, you know, I've got my standards and I felt bad for the people there because they're good people, but I looked at him right in front of these 30 people and I said, how do you know they made a mistake.

我看着 CEO——就在他做完这一切之后，我心想：我不跟这个白痴合作了，好吧，抱歉，我有自己的底线。我为那里的人感到难过，因为他们是好人。但我当着这 30 个人的面看着他，问：你怎么知道他们犯了错？

Well, it's obvious you should everybody should know. Yeah, but I want to know how do you know. They made a mistake. And he says, well, it's obvious, I mean, anybody would know that you don't mix a with b and you don't do this, and you don't put this over here and he went on all the different mistakes that are continually being made in this company.

「这很明显啊，所有人都应该知道。」「是啊，但我想知道：你怎么知道」「他们犯了错？」他说：「这很明显啊，任何人都知道不能把 A 和 B 混在一起、不能这么做、不能把这个放这里。」他把这家公司不断重复犯的各种错误又数了一遍。

---

## [00:04:35] 「你有标准吗？」没有标准，你就没有资格说别人犯错——那只是你的看法

I said, well, do you have a standard. That you're comparing their performance against, you know, do you have a any kind of document that says here's the policy, here's the standard.

我说：那好，你有标准吗？你有拿来对照他们表现的标准吗？你有没有任何一份文件写着：这是规则、这是标准？

Well, no, I mean we, we should, you know, people should know better. I said, well look, if, if you don't, if you don't have a standard. Then you cannot sit there and. And say they made a mistake. You cannot do that, okay. Because it's your opinion now. And I know you're a chemical engineer, except for, you know.

「呃，没有。我们……应该有的，人们应该更懂事。」我说：听着，如果你——如果你没有标准，那你就不能坐在那里说「他们犯了错」。你不能这么做，好吗。因为那现在只是你的个人看法。我知道你是化学工程师，但是——你知道——

---

## [00:05:10] 该做的是防错（poka-yoke）：把质量建进流程，而不是事后追责

You want to make it so foolproof and this stuff is kind of dangerous, you want to make it so poka-yoked, if you will, that you can't make a mistake.

这种东西有危险性，你应该把它做得万无一失，做成防错（poka-yoke）的，让人想犯错都犯不了。

And that's what process improvement is all about, building quality into the process, not fixing it after the fact.

这就是流程改进的全部意义：把质量建进流程里，而不是事后补救。

And so this guy didn't get it right, he wrote me some nasty emails afterwards and anyway, I he didn't want to pay me. Which I basically ended up getting paid, so, um.

这家伙没听进去，后来还给我写了几封很难看的邮件，而且他一开始不想付钱——不过最后我还是拿到了报酬。

---

## [00:05:35] 戴明：约 94% 的问题系统（流程）问题；审问流程，而不是审问人

But, you know, I just wanted to tell you that story because how many times in, you know, your experience have you heard somebody say, well, that guy really screwed up.

我讲这个故事，是因为在你的经历里，你听过多少次有人说：「那家伙真是搞砸了。」

And I want to go back to what Deming said, Deming said, you know, I think he came up with a number like 94% of a company's problems or system problems or what he really meant was, is, was process problems and.

我想回到戴明（Deming）说过的话：他提出过一个数字——公司的问题里大约 94% 是系统问题。他真正想说的是：是流程问题。

So. There's a big difference with interrogating the process.

所以，「审问流程」和

As opposed to, you know, interrogating the person.

审问人」有天壤之别。

---

## [00:06:07] 「嘿 Bill 你怎么回事」vs「Bill 这个流程不管用了，帮我们改善」——两种对话

You know, hey Charlie, why did you make a mistake? What's wrong with you? You've been here for 20 years, you should know better or hey, Charlie. Uh, I shouldn't use Charlie because that was the name I assigned to him, but hey, bill, uh, you know, you've been here for 20 years and. How could you make that mistake? What's wrong with you right now? It's personal, he's defensive or hey bill, look, you've got 20 years of experience on this process. This process isn't working. I need your help and your experience to help, you know, get on a kaizen team let's say and and actually make this process better.

「嘿 Charlie，你怎么犯了错？」「你到底怎么回事？」「你在这儿干了 20 年，你应该更懂事。」——或者「嘿 Charlie——」呃，我不该用 Charlie，那是我给他起的名字——「嘿 Bill，你在这儿干了 20 年了，你怎么会犯那种错？」「你现在到底怎么回事？」——这就变成针对个人了，他会进入防御姿态。或者换个说法：「嘿 Bill，你有 20 年的流程经验。这个流程不管用了。」「我需要你的帮助和经验——比如说，加入一个改善团队，真正把这个流程变得更好。」

What do you think? Because we're not going to let this process do this to us again, that's a whole different conversation, right? So anyway, I thought I'd start with that because I.

「你觉得呢？」「因为我们不会允许这个流程再这样坑我们。」——这完全是另一种对话，对吧？所以我先讲这个故事，因为它

It ties back into a.

正好呼应

---

## [00:06:51] 引出三种类型的问题（我的看法）：零型、一型、二型

Problem solving, creating standards and and performing to the standard which again leads me into the three types of problems. Now these are my I. Views on types of problems, you know, I think there's a lot of literature out there and some of the academics probably want to make it a lot more complicated than it needs to be, but I look at problems one of three ways I.

问题解决、建立标准、按标准执行——而这也把我引到「三种类型的问题」。下面这些是我自己的看法。这方面文献很多，有些学者大概想把它弄得更复杂。但在我看来，问题分三种。

---

## [00:07:14] 零型问题：标准不存在——用「零」命名的原因

One. I call it a type zero problem. I use the word zero or the number zero because. It's zero, that basically means no standard exists. So that's why I use zero, okay? You got a type zero problem if you don't have a standard, okay?

第一种：我叫它「零型问题」。我用「零」这个字，是因为它就是零——意思是没有标准存在。这就是我用零的原因，好吗？如果你没有标准，你就有一个零型问题，好吗？

---

## [00:07:33] 预告「流程十条法则」：没有文件化就不许叫流程；但文件化≠流程

Now down the line, I'm going to be doing a a episode on my 10 rules of a process.

以后我会专门做一集讲我的「流程十条法则」，

Which you can argue are standards, right? And the first rule of the 10 rules that I have is. If it's not documented. You're not allowed to call it a process because you know if it's in your head. In somebody else's said in my head, we got at least three versions of that. Quote, unquote process so you can't call it a process, right? So, um. There'll be more on that later, but keep in mind though, that just because it's documented does not mean you have a process because there are nine more rules you have to think about.

你可以说那些法则就是标准。十条法则的第一条是：如果没有文件化，你就不许把它叫流程。因为如果它只在你脑子里——只在这个或那个人的脑子里——那我们至少有三种版本的所谓「流程」，所以你不能叫它流程，对吧？以后会细讲。但要记住：文件化了不等于你就有了流程，因为还有九条法则要满足。

---

## [00:08:14] 大富翁类比；「你们有流程吗？」——价值流图现场大辩论

As you go through all right, but the one that the first rule is kind of like monopoly, you know, you cannot pass go, you cannot collect your 200 dollars um.

再往下走。不过第一条法则就像大富翁游戏：你过不了「起点」，就领不到那 200 块。

And so do you have a process? So, so many times you walk into a company and they say, hey, we got to solve this issue. Well, show me the standard, show me the process. Well, you know, we don't have one and how many, how many people out there have done process mapping or value stream mapping and you get, you know, all the constituencies in a room and they argue about how something works. You know that's not that's not what happens over there. Yeah it does. I do it every day. I didn't know that well geez, I didn't know you needed this you know I you didn't talk to me you know so this goes back into value stream management and all that other stuff, right but but you know when you look when you look at.

所以，你有流程吗？太多公司你去一看，他们说：「嘿，我们得解决这个问题。」「行，把标准给我看，把流程给我看。」「呃，我们没有。」——有多少人做过流程图或价值流图：把所有相关部门拉到一间屋里，然后大家争论起「这事到底是怎么运作的」。「那边不是这么干的。」「不，就是。」「我天天都这么干。」「呃，我不知道……天哪，我不知道你需要这个——你根本没跟我说过。」这就又回到了价值流管理那些话题。但你会发现：

---

## [00:09:07] 公司整体往往不知道自己怎么运作：优化职能＝企业次优化

Many times. Companies as a whole just don't know how their company works. They may know their little area, but they don't have a good picture of how it all ties in together and this goes back into a discussion I've had in other episodes and you know, and I'll talk more about it later is is you can't create great functions, you know, if you try to if you try to optimize a function you'll sub optimize the enterprise, right? So everybody's in a little space doing the best they can all with great intent, but they're not looking at the big picture, so you get all these arguments and debates when you put do a value stream map or when you do a more detailed process map and.

很多时候，公司作为一个整体根本不知道自己公司是怎么运作的。他们可能了解自己那一小块，但对整体怎么咬合没有清晰图景。这在别的集里我谈过，以后还会展开：你造不出伟大的「职能部门」——如果你想优化某个职能，你就会让整个企业次优化，对吧？于是每个人都缩在自己的小空间里、怀着一腔好意尽力而为，却没人看大局。所以你一做价值流图或更细的流程图，就会冒出这些争论和辩论。

---

## [00:09:48] 遇到问题先问：是哪种类型？零型＝没有标准

But at the end of the day, you got to ask yourself when you have a problem, what type of problem it is? Is it a type zero problem? I don't have a standard, okay? And I'll talk more about that later in terms of what you need to do about it.

但归根结底，当你遇到问题时，你得问自己：这是哪种类型的问题？它是零型问题吗？我没有标准，好吗？以后我会细讲面对它该怎么办。

---

## [00:10:01] 一型问题：标准存在但没被执行；乐高的纯图片全球通用说明书

A type one standard would be a standard does exist a.

一型问题：标准是存在的。

It's documented you know and and I've got some rules in terms of the merits of documenting something in words versus visually. You know I used to work for LEGO and the instructions we gave I. In the LEGO kits were universal, whether you're In Japan, Saudi Arabia, America, India, it doesn't matter where you are, they can put LEGO together off the same set of instructions because it's all pictures. Right? And we actually have an exercise that talks about how quickly you could put a little LEGO model together versus somebody doing it, you know, based on words, okay?

它文件化了。关于「用文字写」还是「用图示化」来文件化，我有一些自己的原则。我以前在乐高（LEGO）工作，我们给的乐高套件说明书是全球通用的：不管你在日本、沙特、美国还是印度，拿着同一套图就能把乐高拼起来，因为全是图片。对吧？我们甚至有一个练习：看谁更快把一个小乐高模型拼出来——是照图的人快，还是照文字说明的人快。

So, but anyway, do we have a standard.

总之，我们有标准吗？

Yes, we do have a standard, so it's a type one problem, but it's, but it's not being followed. Okay, and we'll talk more about maybe WHY, why isn't it being followed a little bit later?

有，我们有标准。所以这是一型问题：但它没被执行。为什么呢——为什么没被执行？这个我们待会儿细讲。

---

## [00:10:53] 二型问题：标准存在但给不出预期的可持续结果——坏标准

So I have a standard it's not being followed or that's a type one problem, so type two problem would be a. I have a standard. But it doesn't give me the, the sustainable results that we intended with this particular standard or with this particular process, right? So, so a standard exists, but let's just call it, maybe it's a bad standard.

我有标准，但它没被执行——这就是一型问题。那么二型问题是：我有标准，但它给不出我们当初定这个标准、这个流程时想要的可特续结果，对吧？也就是说，标准存在，但说白了，也许它是个糟糕的标准，

---

## [00:11:16] 回顾三型（幻灯片）：零型/一型/二型的定义

And it needs to be improved so I. Type zero just to review matter of fact, I'm going to share my screen and show you this. I've got it on a slide for people who are watching on on video. Uh, let me share my screen for a minute. And, you know, as, as, as you start looking at, at these problems, it really is helpful for you to understand the. What exactly? Are these, uh, these, these types of problems.

需要改进。好，简单回顾一下零型——干脆我把屏幕共享出来给你们看。我做了一页幻灯片，给看视频的朋友。我共享一下屏幕。你知道，当你开始审视这些问题时，真正理解这些问题的类型到底是什么，会非常有帮助。

And it helps you think through, you know, what it is, what you know, what course of action you're going to need. All right? So anyway, let me share this screen with you a little bit here if you are watching. And all I'm doing here is just kind of putting a slide up that says, that says type one, type 0, 1, 2 and standards, just as a little visual for you to look at here, okay? And again, type zero, no standard exists, type one, standard exists but it's not being followed, and type two problems are standard exists but it's poor standard.

它能帮你想清楚：你到底需要什么样的行动路线。好。如果你在看视频，我把屏幕共享一下。我只是放了一页幻灯片，上面写着：零型、一型、二型——标准。再重复一遍：零型，标准不存在；一型，标准存在但没被执行；二型，标准存在但它是糟糕的标准。

Right? Asking yourself that upfront is really key. Why is it key.

对吧？事先问清楚这一点非常关键。为什么关键？

---

## [00:12:27] 为什么先分型很重要：零型 → 做改善把标准建出来（10 人 20 个版本）

Well, if you have a type zero. You know, problem. Where no standard exists. That sort of suggests you have to do a kaizen and actually create the standard, right.

因为如果你遇到的是零型问题——标准根本不存在——

Because it doesn't exist and you're going to find that. You know, if you've got 10 people in the room, you might end up with 20 different versions of how that process is being put together.

那大概意味着你得做一次改善，真正把标准建立起来，对吧。因为它不存在。而且你会发现：屋里若有 10 个人，你最后可能得到 20 种版本的「这个流程是怎么运作的」。

A type one problem is a.

一型问题

---

## [00:12:51] 一型的「隐藏工厂」：绕开标准的暗箱操作；离干活的人越远方案越差

Is interesting because. This is where the hidden factory kind of comes in, right? The things that happen around the standard that nobody knows about and remember I've always contended, and I talked about this in an early episode with problem solving, that solving problems at the lowest level, your best consultants are your operators and people closest to doing the work, right? The further you get away from people who are actually doing the work the. The less likely the quality of the solution, so that's why I don't like, you know, executives doing what I call conference room, boardroom, kaizen, where they're trying to solve a problem when they're not only, you know, five or six levels removed.

很有意思，因为「隐藏工厂」就在这里登场，对吧？因为「隐藏工厂」就在这里登场，对吧？那些围绕标准发生、却没人知道的事情。记住我一直主张的——我在早期的问题解决集里讲过——在最低层级解决问题：你最好的顾问就是操作工、就是离干活最近的人，对吧？你离真正干活的人越远，方案的质量就越差。所以我讨厌高管们搞我所谓的「会议室改善」：他们想解决问题，可不但隔了五六个层级，

---

## [00:13:32] 重温 John Shook 的丰田规矩：没观察过就没有资格评论

But sometimes five or 6000 miles away, so, so you know and and remember my friend John Shook, uh, told me that Toyota had a policy when he worked there that said that if you have not observed a problem.

有时候还隔着五六千英里。记住我的朋友 John Shook 告诉我的：他在丰田工作时，丰田有条规矩——如果你没有亲自观察过问题，

You are not allowed to opine on it. You have to personally observe the issue, the problem okay at hand. I thought that was interesting. How many meetings would you guys get out of if you followed that doctrine so.

你就没有资格对它发表意见。你必须亲自观察手头的这个问题。我觉得这很妙。如果照这个原则办，你们能少开多少会？

---

## [00:14:02] 一型的追问：为什么没被执行？

So, so now you've got a standard, you know, type one problem, you've got a standard but it's not being followed well now you gotta ask yourself WHY. Why isn't it being followed? And there's a number of different reasons why it may not be followed. One might be.

好，现在你有了标准——一型问题：有标准但没被执行——那你就得问自己「为什么」。为什么没被执行？原因可能有很多。其中之一：

---

## [00:14:16] 原因一：制定标准的人不是使用标准的人——没有参与必然被抵制

The people who created the standard weren't the people who have to use it and we don't involve, let's say operators or, or the users of the standard, so now this standard is being forced upon them. And I don't give a darn if you come up with the most elegant. Perfect standard process, whatever you want to call it, if you're not involved in the people who have to use it, it will be rejected. Because you didn't get their buy in, it doesn't matter how good it is, you can cure cancer and they'll reject it if you don't bring them in into the process, okay?

制定标准的人不是要用标准的人——比如没有让操作工、让标准的使用者参与——于是这个标准被强加给了他们。我才不在乎你拿出多么优雅、多么完美的标准或流程——不管你怎么称呼它——如果要用它的人没有参与，它就会被抵制。因为你没有得到他们的认同。它再好也没用：就算你能治愈癌症，只要不把他们拉进过程，他们照样抵制它，好吗？

So, so that's an important part, right?

所以，这一点非常重要，对吧？

---

## [00:14:49] 让懂行的人参与，标准质量会好得多（重温英国操作工的故事）

And by the way, the quality of the standard is going to be so much better when you get the people who know what's going on. And again, those are the people on the line that really know what's going on, and I think I told you about a story. In the solving problems at the lowest level episode where I went to England and and they weren't involving the operators, and it was the operators that solved this particular unbelievably nagging problem that they had, I had to fly all the way to England, just ask the dumb question, did you involve the operators right?

顺便说，当你让懂行的人参与进来，标准的质量会好得多。再说一遍，真正知道现场在发生什么的是产线上的人。我记得我在在最低层级解决问题」那一集讲过去英国的故事：他们没让操作工参与，而最后正是操作工解决了那个折磨他们很久的问题。我飞了几千英里，就为了问一句蠢话：「你们让操作工参与了吗？」对吧？

So anyway, so it could be that you didn't involve the operators and they're not buying into the standard, okay.

所以，可能就是你没让操作工参与，他们不认同这个标准。

---

## [00:15:23] 原因二：考虑不周 → 其实是坏标准（升级为二型）

Or it could be that the, the people who created the standard did not consider, you know, a. Everything that they needed to know to do this particular job or process or whatever. And. It is a bad standard. Okay, which brings you to a type two standard.

也可能是制定标准的人没有考虑到干好这份工作、这个流程所需要知道的一切。那就是——它是个糟糕的标准，好吗？这就把你带到「二型标准」。

---

## [00:15:43] 原因三：标准纪律——日常管理；黄线上压托盘：标准「不重要的」信号

Or it could be just standard discipline, many companies I've walked into, you know, just don't have the fundamental discipline of. To do what you need to do to adhere to a standard and and and this is where it start verges in on daily management and are we able to.

也可能只是标准纪律问题。我走进过很多公司，它们根本不具备遵守标准所需的基本纪律。而这已经开始触碰日常管理：我们能不能

Sustain and have the discipline of following the things we say we need to follow. You know, even something as simple as a. Drawing a yellow line on the ground and then putting a skid on the yellow line, we just broke our standard, all right? And that sends messages all over the place that standards don't really matter.

坚持下来、有没有纪律去遵守我们自己说必须遵守的东西？你知道，哪怕简单如——在地上画了一条黄线，然后又把托盘压到黄线上——我们已经破坏了自己的标准，好吗？而这会到处传递一个信息：标准其实并不重要。

---

## [00:16:23] 化工 CEO 式管理：灾难才算事，顺利就不管

If you're like the chemical CEO, yeah, unless something really happens that's catastrophic. Then it's a big deal and then he'll call you on the carpet on it but if things go right.

就像那位化工 CEO：除非真的发生了灾难性的大事，那才是大事，他才会把你叫去训一顿；只要事情顺顺当当，

He doesn't care, all right, so. We even when things go right, if we're not following the standard, we should call that to the, to the, to the, you know, bring that to the, to the forefront and find out why isn't the standard being followed, okay?

他就不管了，好吗。所以，哪怕事情顺利，只要我们没有遵守标准，我们也应该把这一点摆到台面上，查清为什么标准没被执行，好吗？

---

## [00:16:48] 隐藏工厂与「绕标准的人」；还需要目视化异常侦测系统（十条法则之一）

So there's a lot of issues here and there's probably more, but this is again, where you can get the hidden factory. And you're gonna get the, the, the people who, you know, uh, work around.

这里有很多问题，可能还不止这些。但这又是一个会滋生「隐藏工厂」的地方：你会得到那些

Your standard and when I say your standard because you'd involve them, right. Okay, that's, that's, and, and by the way, you have not put a system in. To detect abnormalities from the standard so that it's at a glance and it's visual. Right, that's another part of my, of my 10 steps, 10 rules of a, of a process is uh, can we easily detect.

绕开你标准干活的人——我说「你的标准」，是因为你让他们参与过制定，对吧。好。还有，顺便说，你没有建立一套发现「偏离标准的异常」的系统——让人一眼可见、目视化的。对，这是我「流程十条法则」里的另一条：我们能不能轻松地发现

---

## [00:17:27] 二型问题：标准存在但不稳健——对标准本身做改善

When the standards not being followed. The that leads us, of course, to the last.

标准没被执行？这就自然引到最后一种

Last. Type of problems, type two, which is a. The standard exists, but it's just not a robust standard. It's just not going to get you to where you need to be. And again, a lot of times that does happen because we didn't involve the right people in putting the standard together. Okay? So it's important for you and what would you do in that case?

问题类型——二型问题：标准存在，但它不是一个稳健的标准。它根本没法把你带到你需要到达的地方。再说一次，这种情况经常发生，因为我们制定标准时没有让对的人参与。好吗？所以这很重要。那种情况下你该怎么办？

---

## [00:17:53] 怎么改：As-is/To-be、现状/未来价值流；诊断工具别滥用，聚焦问题陈述

Well, what would you would do is you, you do kaizen on that standard to make it better. You know, if it's process mapping, you do the as is in to be or value stream, the current state versus the future state, right and understand. What it is we need to do and and maybe you have to do kaizen and one part of the process, you know, you got to look at this and I wouldn't recommend whacking in a bunch of value stream maps every time and in process maps, these are all diagnostic tools, you may look at a standard and find out that not, you know, 90% of the issue in the process that you created.

你要做的是：对这个标准做改善，把它变好。如果是流程图，就做「现状图 → 未来图」；如果是价值流，就做「当前状态 vs 未来状态」，对吧——并且搞清楚我们到底需要做什么。也许你只需要对流程中的某一段做改善。你要看清这个：我不建议每次都大动干戈画一堆价值流图和流程图——它们都是诊断工具。你可能一看标准就发现，

Is in one part of the process, and maybe that's where you have to focus your problem statement and go after that particular part and aspect of the of the of the process, okay so and by the way I'm using process and standards as interchangeable here so I hope hope you caught on to that but.

流程里 90% 的问题都集中在某一段，那也许你就要把问题陈述聚焦在那里，专攻流程的那个部分、那个环节，好吗？顺便说明，我在这里把「流程」和「标准」当同义词混用，希望你注意到了。

---

## [00:18:46] 每个标准都不完美：别让「完美」挡住「更好」；先 70%，再持续改善

Anyway. Uh, we need to up our game in the standard now. Every standard that we create will be imperfect, right? And one of the things, of course, and one of the rules of kaizen that I talked about in one of the previous episodes is you can't let perfect get in the way of better. A lot of times we, we go into stagnation in getting that last 5% covered in a particular process and nothing changes and then you lose steam. I'd rather have 70% of the issue solved with a standard and then continue kaizen going forward to move towards 100 but waiting is probably the biggest waste of.

总之，我们需要在标准上提升水准。我们要建立的每一个标准都不会完美，对吧？而改善法则之一——我在之前某集里讲过——就是：别让「完美」挡住「更好」。很多时候，我们为了把某个流程的最后 5% 补齐而陷入停滞，什么都没变，然后劲头就泄了。我宁愿用标准先解决 70% 的问题，然后继续改善往前走到 100%。而「等待」可能是最大的浪费——

---

## [00:19:23] 等待是大野七大浪费之一：按兵不动等完美，你永远等不到

And that is one of the seven Ohno wastes, right? Waiting and it's not only based on inventory or processing a document, it's things like like this where you just hold off because you're trying to be perfect. Uh, you got to realize you never will be, all right? If you believe in continuous improvement, there's this notion of perfection that we're always going to try to go after. However, I. We'll never reach there, right? And we've got to continue to evolve.

它正是大野的七大浪费之一，对吧？等待，不只是库存或文件处理上的等待，也包括这种情况：你因为追求完美而一直按兵不动。你要认清：你永远不会完美，好吗？如果你相信持续改善，那确实有一个我们永远追求的「完美」的概念。可是我——我们永远到不了那里，对吧？我们必须不断进化。

---

## [00:19:51] 总结：先分清问题类型，再定行动路线；零型、一型、二型

So anyway, I thought I'd just throw this out there. You know, the, the three types of problems, I found it very helpful to think about what problem, what type of problem I have before I start looking at.

所以，我把这套东西抛出来给你们。这三种问题类型——我发现先想清楚自己面对的是什么类型的问题，再去看

You know. A problem definition or be more specific about problem solving. Because it will lead you to a proper course of action if you understand the animal that you're trying to, trying to, trying to, trying to improve, okay? And so again, type zero, one, and two.

问题定义、再深入问题解决，非常有帮助。因为如果你理解了你要改善的这只「动物」，它会引导你走上正确的行动路线，好吗？再说一遍：零型、一型、二型。

---

## [00:20:29] 预告第 23 集：挑战现状——里根的「信任，但要核实」

So I'll stop there, uh, our next, uh, our next one, our next problem solving, uh, problem episode will be episode 23 which I'm going to record next, and it's about challenging the status quo. And to take a line out of Ronald Reagan.

我就讲到这里。下一集问题解决将是第 23 集，我接下来就录，主题是「挑战现状」。借用罗纳德·里根的一句话：

---

## [00:20:50] 收尾：准时交付红灯区的自嘲、澳大利亚的 000、联系方式

Trust but verify okay and I'll talk more about that in the following episode so anyway mark de luzio, thank you for listening episode 22, and we're gonna get this one up as fast as we can and get get us back on track because I am, my on time delivery is in the red zone and that's not good for a lean guy to have that happen so anyway, thank you any questions please uh email me at mark m a r k at mark@lean911.com. I just did a podcast in Australia and I learned that they don't use 911 over there, they use

「信任，但要核实。」下一集细讲。总之，我是 Mark DeLuzio，感谢收听第 22 集。我们会尽快把这集发出来、回到正轨——因为我的准时交付率已经进了红灯区，一个精益人落到这步可不好。有问题请发邮件：mark，m-a-r-k，mark@lean911.com。

000. So, if you're in Australia watching this, it's still Lean 911, okay? But anyway, all my friends in Australia, anyway, talk to you soon, see you next time. Bye bye. I'll be happy to address your questions or feedback on future episodes email me at mark@lean911.com. You can check out our other episodes by visiting our website at lean911.com or our YouTube Channel. Wherever you listen to podcasts this is your host, Mark DeLuzio. Thanks for listening.

我最近在澳大利亚做了一期播客，得知他们那边不用 911，用的是 000。所以澳大利亚的朋友，如果你在看——它还是 Lean 911，好吗？总之，澳大利亚的朋友们，回头聊，下次见。拜拜。感谢收听 Lean 911 播客。我很乐意在以后的节目里回答你的问题或反馈。发邮件到 mark@lean911.com。你也可以访问我们的网站 lean911.com 或我们的 YouTube 频道，查看其他节目。无论你在哪里听播客，我是主持人 Mark DeLuzio。感谢收听。
