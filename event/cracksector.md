---
time: 2024-4-15
write_in: 2026-12-09
---
## Crack The Starsector

由于此事发生的时间有些漫长了，基本上很多细节已经消失/无法查证了。  
本文可能存在某些事后脑补与不准确。

另外防止笔者在此游戏社区[混不下去](https://zh.wikipedia.org/zh-cn/%E6%89%B9%E6%96%97)，笔者已将部分关键细节描述模糊化。  
[祝阿列克谢先生永远饿不死！](https://zh.wikipedia.org/zh-cn/%E6%9E%97%E5%BD%AA)

### 什么是Starsector

你说的对，但是[《远行星号》](https://zh.wikipedia.org/wiki/%E5%85%83%E7%A5%9E)是由Fractal Softworks, LLC.自主研发的一款2D宇宙战争游戏。  

这是一款支持「Windows、Linux、Mac OS」的跨平台游戏，在这里，被Alex选中的人将被授予「授权」，引导字节码神力。  
你将扮演一位名为「黑迪克」的神秘角色，在不自由的逆向工程中邂逅性格各异、能力独特的DMCA，被它们一起击败，失散Alex的亲人——同时，逐步发掘「密码学」的真相。  

简单来说，这款游戏是一个风味4x的太空2d碰碰车大战，以及最重要的——它使用Java。  
### Ez CrackMe？

一切的开始只是因为笔者想把游戏分享给朋友来[进行一些仇人陷害](https://warthunder.com/zh/game/about/)。  
但很明显这款游戏存在一个[DRM](https://zh.wikipedia.org/wiki/%E6%95%B0%E5%AD%97%E7%89%88%E6%9D%83%E7%AE%A1%E7%90%86)。

众所周知，对于[爪洼](https://zh.wikipedia.org/wiki/%E7%88%AA%E5%93%87%E5%B2%9B)编写的程序直接将整个[罐子](https://en.wikipedia.org/wiki/Jar)丢给[溜溜梅](https://en.wikipedia.org/wiki/LLM)即可一键开裂[^1]，因为[爪洼虚拟机比特代码](https://en.wikipedia.org/wiki/JVM_bytecode)是一种IR语言，而IR语言非常容易被还原。  
但很可惜，当时身处2k24的笔者无法使用最新最热的[生成式预训练变形金刚聊天6.1太阳](https://chatgpt.com/)或者[深度求索4.1版本闪光](https://deepseek.com/)来对这个[罐子](https://en.wikipedia.org/wiki/Jar)进行一个操操操。  
<img src="../img/meme/ccb/caobudao.jpg" />

不过在这里还请各位读者选择[相信](https://www.cloudflare.com/learning/security/glossary/what-is-zero-trust/)Alexander Mosolov先生的[软件工程水平](https://baike.baidu.com/item/%E8%8D%89%E5%8F%B0%E7%8F%AD%E5%AD%90/4713080)。  
因为笔者本人从神秘[开裂我](https://en.wikipedia.org/wiki/Crackme)网站下载下来的[无混sh1t c0de crackme](https://ctf-wiki.org/reverse/obfuscate/control-flow-flatten/)都比[A一串字母](https://www.anthropic.com/)先生对游戏[罐子](https://en.wikipedia.org/wiki/Jar)施加的[模糊](https://zh.wikipedia.org/%E4%BB%A3%E7%A0%81%E6%B7%B7%E6%B7%86)难以攻破TREE(3)倍。
#### Obfsector

显而易见地，我们的亚历山大莫索洛夫先生无法支付足够的[金圆券](https://en.wikipedia.org/wiki/United_States_dollar)以进行一个[泽里克斯类型大师](https://www.zelix.com/klassmaster/index.html)的购买。  
于是阿来克斯先生选择使用[安卓混淆](https://github.com/Guardsquare/proguard)的近亲——[不是苹果混淆](https://www.yworks.com/products/yguard)。  

远神采取了rename-only轻量级混淆，list of top 5 obf pattern:  
1. [魔丸](https://zh.wikipedia.org/wiki/%E7%9D%BE%E4%B8%B8)。
2. 关键字与原始类型名。
3. [大写单字母](https://en.wikipedia.org/wiki/B)。
4. JDK类型名。
5. [一大坨雷霆长的由随机魔丸](https://ja.wikipedia.org/wiki/%E5%A4%9A%E7%B2%BE%E5%B7%A3%E7%97%87)组成的超长字符串能把你[视窗操作系统](https://zh.wikipedia.org/wiki/Windows)的[新类型文件系统](https://en.wikipedia.org/wiki/NTFS)吓的[钻进被窝偷偷哭泣](https://zh.wikipedia.org/wiki/%E5%B4%A9%E6%BA%83)。

>![CAUTION] 
>人生自古谁无死？不幸地，bandizip已经逝世，因此无法继续与您互动，让我们永远缅怀它，，，  

不幸地是，number 5成功的导致了2k24的笔者在尝试检查[包结构](https://www.louisvuitton.cn/zhs-cn/homepage)的时候引发了bandzip的惨死。  
但[好消息](https://zh.wikipedia.org/zh/%E6%B0%A2%E5%BC%B9)是——如果你直接将其[拖入](https://zh.wikipedia.org/wiki/%E6%8B%96%E8%BD%A6)recaf，那么这些东西对于你的[防护作用](https://zh.wikipedia.org/wiki/%E5%AE%89%E5%85%A8%E5%A5%97)和<span style="color:transparent">棍母</span>没有任何区别。  

<img width=192 src="../img/meme/hack/deobf2.png" />

不过由于2k24的笔者[推理](https://baike.baidu.com/item/%E5%AF%BB%E6%80%9D/1569393)时并未使用Loop Transformer架构，所以在面对[一大坨狗屎命名的上下文](https://baike.baidu.com/item/%E5%9E%83%E5%9C%BE%E5%A1%AB%E5%9F%8B%E5%9C%BA/2327321)时成功的注意力涣散了。  
但[笔者](https://zh.wikipedia.org/wiki/%E9%82%93%E5%B0%8F%E5%B9%B3)其实在[很久以前](https://zh.wikipedia.org/wiki/%E6%94%B9%E9%9D%A9%E5%BC%80%E6%94%BE)就明白了一个道理——**造不如买，买不如租**。

于是2k24的笔者火速打开了一个神秘的[数字字母字母中文互联网论坛](https://www.3dmgame.com/)，并下载了一个从[哎呀，米国人！](https://zh.wikipedia.org/wiki/%E6%88%B0%E5%9C%B0%E9%A2%A8%E9%9B%B24)那[搬运](https://zh.wikipedia.org/zh-hans/%E5%81%B7%E7%AB%8A)的[补丁后](https://en.wikipedia.org/wiki/Patch_(computing))版本游戏[罐子](https://en.wikipedia.org/wiki/Jar)。  
在下载完毕之后，2k24的笔者通过[喷气大脑智慧点子](https://www.jetbrains.com/idea/)的归档差分功能得到了一个令人啼笑皆非的发现——  
这个太空2d碰碰车游戏他压根**没有进行[任何其他的code状态校验](https://baike.baidu.com/item/%E6%9A%97%E6%A1%A9/4311194)，也没有任何的联网检查**。

这位[哎呀，米国人！](https://zh.wikipedia.org/wiki/%E6%88%B0%E5%9C%B0%E9%A2%A8%E9%9B%B24)黑色客人只是修改了某个控制页面流转逻辑的if-else就**跳过了整个[code](https://opencode.ai/)逻辑！**  
我的天哪😨 top 100 反海盗。

在震惊之余笔者惊讶的意识到了一个[事实](https://grok.com/)——这个游戏的[开裂](https://zh.wikipedia.org/wiki/%E5%AF%86%E7%A0%81%E5%88%86%E6%9E%90)者如同其游戏的[国防部](http://www.mod.gov.cn/)开发者一样落后于世界。  
米国人的[开裂](https://zh.wikipedia.org/wiki/%E5%AF%86%E7%A0%81%E5%88%86%E6%9E%90)手法居然需要对每个版本的[罐子](https://en.wikipedia.org/wiki/Jar)[独立](https://baike.baidu.com/item/%E7%BE%8E%E5%88%A9%E5%9D%9A%E5%90%88%E4%BC%97%E5%9B%BD%E7%8B%AC%E7%AB%8B%E6%97%A5/65287479)进行[重新补丁](https://en.wikipedia.org/wiki/Patch_(computing))，而他[补丁](https://en.wikipedia.org/wiki/Patch_(computing))的地方还是稳定的非[模糊](https://zh.wikipedia.org/%E4%BB%A3%E7%A0%81%E6%B7%B7%E6%B7%86)范围。？

于是笔者当场使用[相同的思路](https://santi.huijiwiki.com/wiki/%E4%B8%89%E4%BD%93%E4%BA%BA)编写了一个[爪洼特工](https://en.wikipedia.org/wiki/Java_Agent_Development_Framework)，通过神秘的[ASM](https://zh.wikipedia.org/wiki/%E6%B1%87%E7%BC%96%E8%AF%AD%E8%A8%80)完成了一个跨版本通杀。

<img src="../img/meme/art/obfsector.png" />

全剧终。
#### 后记

其实笔者当年如果顺着[code](https://opencode.ai/)提示字符串搜索找到的按钮[打电话回去](https://zh.wikipedia.org/wiki/Callback)函数[跟踪](https://zh.wikipedia.org/wiki/%E8%B7%9F%E8%B9%A4)下去，还能找到更奇异搞笑的东西。  
并且笔者也确实这样做了，所以这里是来自2k26的笔者。

焚决：yGuard不混字符串。

你可以通过正则搜索某个字符串模式来找到一个类，或者干脆直接搜索[某个特定字符串](https://zh.wikipedia.org/wiki/%E7%A7%8D%E5%AD%90%E6%96%87%E4%BB%B6)。

再多说估计就要被[操操操](https://zh.wikipedia.org/wiki/%E5%A4%84%E5%86%B3)了，但笔者认为[开裂](https://zh.wikipedia.org/wiki/%E5%AF%86%E7%A0%81%E5%88%86%E6%9E%90)远神真比攻破[开裂我](https://en.wikipedia.org/wiki/Crackme)简单。


[^1]:溜溜梅连ZKM+JNIC+VMP也能裂，神了。一堆方块人黑客端受害。
