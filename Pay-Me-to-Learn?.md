#### 背景
今天早上才想起来，自己还欠着一件事情没有做完。很久在人人上之前看到过这样的一句话：
> I dropped out of college after Google SoC, because I had work that paid me to learn.

然后就在微博上大发感慨说：“突发奇想：等我搞定Google Summer of Code（不管最终结果如何），我就写一篇文章：什么叫做pay me to learn!”，事实上，估计我写的东西没有多少人会看。不过既然说了就要做到！好吧，接下来将写一下以下几点：

1. Google Summer of Code简介
2. 我怎么就能被选上呢？
3. 在参加GSoC的过程中我做了什么事情？
4. 我学到了什么呢？

#### Google Summer of Code简介
Google从2005年其就开始举办这样的全球性活动，简单地用一句话概括一下，就是Google出钱给学生为开源项目写代码，而这个项目是在学生暑假期间举行，被选择上并成功完成的学生最终能够获得`5000美刀`的奖金。当然，Google的这个项目最想得到的是：提供给学生机会参与到真实的软件开发中，在项目结束后能够有所收获，并且还能继续投入到开源中，为开源社区做贡献。Google提供的是一个平台，在这上面开源项目可以找到对可能对项目发展有帮助的学生，学生可以申请参与到某个开源项目中。以上是我个人的一点理解，当然，也只有Google这样的公司才能耗费如此大的财力和物力做这样的意件事情，每年150+个开源项目， 1000+遍布世界的学生，这得花多少钱。哈哈，虽然对于大公司来说这个是小钱啊。

更详细官方的介绍还是要自己去官网上了解啊，这里提供一个[传送门][0]。

#### 我怎么就能被选上呢？
当时我正大四下学期，从`Intel`实习结束回来的我还在努力地为node-webkit写着代码，每天查邮件，查issue，写代码的生活虽然很枯燥，但在解决问题及与人交流的过程中也学到不少。看着一个开源项目从`1000+ star`慢慢地增长到Github C++排名前几的过程对于我来说也算是一件值得骄傲的事情，尽管我只是一个默默无闻的贡献者。也就在这个过程中，在微博上看到了GSoC的宣传微博，顿时就觉得我应该可以去申请参与这样的一个事情。吸引我的另外一点当然还是钱的问题，毕竟那可以用来支付我研究生的一年的学费和生活费了。

看到可以申请的开源项目公布的时候，我有点失望的是node-webkit没有去申请。抱着一点点的希望，我扫了一遍那个列表，当发现有Chromium的时候有点欣喜。但同时我也在怀疑自己有没有机会。补充点点背景知识，node-webkit是一个将chromium和node.js整合在一起的App运行环境，也就是说，对于Chromium这么大的一个项目，我是有一点点....点点基础的。于是我就开始准备写申请。在chromium-dev的邮件列表中可以找到要求的大概是什么[传送门][1]？简简单单的几句话就完了，而且好像也没有多少人关注。

照着要求，我就开始挑些比较简单的Bug。我第一个选择的bug是[Issue 148463][2]：Report an error when chrome.app.window.create is called with a URL that doesn't exist. 看上去很简单解决嘛，直接加个代码检查文件是否存在不就OK了。但是问题远没有想象中的简单，当时我还不知道这样的一个操作是很耗费时间的IO过程，就算文件存在也不一定能够被加载等等问题。具体细节有兴趣的话可以看看当时我用我蹩脚的英文写的记录，[传送门][3]。

在第一个Bug未能解决后，坚哥建议我去看一下他发现的一个问题。[Issue 159302][4]: Extension icon doesn't refresh after reload the extension in chrome://extensions. 虽然一开始很顺利的解决，但是reviewer不赞同这样子的做法。经过一段曲折的过程，最终还是我解决的。中间的过程就忽略吧。而我第一个成功提交到chromium代码树中的是一个关于Content Shell的Tooltips在windows上不能够显示出来的问题，在提交的过程中还是遇到了一些小问题，不同平台下的文件换行符真是害死人啊，好在当时方觉给了点Tips！在这里顺便再次感谢。哈哈，从这个commit开始，源代码目录下的Author文件就有了我的名字和邮箱！

而我具体写的申请是在chrome的extensions/apps中加入全局快捷键的支持，发出去之后一直没有收到回复，所以我就觉得应该还做点什么事情的。幸运的事情是我看到了Chromium的Issue List中有人提到了相应的需求但是没有被实现，于是我就果断地发了一封邮件给了提需求的Google的工程师。他帮我把邮件转发给了另外一个感兴趣的组，当时我收到回复的时候真心感动得哭了！也就在他的帮助下，我觉得我应该能够被选中了！哈哈。

#### 在参加GSoC的过程中我做了什么事情？


#### 我学到了什么呢？

[0]: https://developers.google.com/open-source/soc/
[1]: https://groups.google.com/a/chromium.org/forum/#!topic/chromium-dev/-a7dsB88KxA
[2]: https://code.google.com/p/chromium/issues/detail?id=148463
[3]: http://zhchbin.github.io/coding/2013/04/25/first-attempt-to-fix-a-bug-of-chromium/
[4]: https://code.google.com/p/chromium/issues/detail?id=148463