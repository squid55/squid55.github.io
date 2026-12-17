---
title: "What is productization?"
description: "The remaining 30 points come from the field, from the finish, and from the judgment of choosing what to give up. With Kiyonari Tadao's craftsmanship alongside"
date: 2026-10-26T18:15:00+09:00
tags: ["ai", "hardware", "productization", "thoughts", "venture"]
cover: "img/kiyonari-tadao.jpg"
---

![Kiyonari Tadao (清成忠男)](img/kiyonari-tadao.jpg "Kiyonari Tadao. Photo source: Topclass (topclass.chosun.com)")

## The person who coined the word "venture"

Kiyonari Tadao (清成忠男) is an economist regarded in Japan as a leading authority on small and medium enterprise research, and a professor emeritus at Hosei University. Around 1970, while he was in the research department of the People's Finance Corporation, he and Professor Nakamura Hideichiro of Senshu University identified the small and medium companies that were newly emerging with knowledge as their capital and called them "venture businesses". In 1971, with Nakamura Hideichiro and Hirao Koji, he published "Venture Business: Small Big Companies That Sell Brains". The word "venture company" (벤처기업) that we use in Korea was also coined in Japan at this time and crossed over to Korea. In 1997 he founded the academic society for ventures, and the society created an award named after him. For 10 years until 2005 he served as both president and chairman of the board of Hosei University, during which the university became the first in Japan to receive a credit rating and to issue university bonds.

Some of what he said in an interview with Topclass touches the thinking in this post.

- With no record of graduate school on his resume, he says that a scholar is useless without knowing the field, however outstanding the theory.
- He stresses that in the 20th century a company could survive on thorough craftsmanship alone, but in the 21st century only companies that add the management mindset of "value creation" to craftsmanship survive.
- He names continuity, autonomy and creativity as what management needs, and says the most important of these is continuity. He cited the Japanese saying "continuing is itself strength" as the one phrase that sums up craftsmanship.
- Asked about the difference between Korean and Japanese products, he answered that it is a difference in the "finish". The attitude of steadily polishing something that makes no profit is what creates that difference.

The subtitle he gave the book, "Small Big Companies That Sell Brains", does not read as unfamiliar today. It means that a small organization does the work of a big company through knowledge, and it seems to connect somewhere with the present, when the range one person can reach has widened a little since AI arrived. Of course, I do not mean to compare what I do to that kind of venture. I only feel, little by little these days, that as the range has widened, the problems I have to answer for have widened with it.

## What development is

I think development is, in the end, the work of designing the product consumers want and turning it into a product. The range that development refers to differs with the size of the company, and part of it may not be my area of responsibility. But since AI arrived, the range one person can reach has become much wider. Of course, it is that much harder too.

## What remains where development time shrank

One company's case alone shows it. As the company brought in AI aggressively, the time spent on development dropped sharply, and thanks to that there was much more time to think about and design for other problems. But those other problems turn out to come from places nobody would have dared to touch before AI. Things like problems in the components themselves, or software security bugs.

As the times changed, software became easily exposed to security vulnerabilities, and hardware reached the point where a design can be finished as fast as possible and a prototype completed with productization as the goal. That does not mean nothing goes wrong. When a prototype is finished quickly and actually installed, hardware problems often show up there. I think this is the biggest problem I face now.

## Hardware problems that appear in the field

Hardware can have many kinds of problems.

### Heat inside a sealed camera

Companies want AI parking recognition systems, so AI cameras get mounted in parking lots. A CCTV camera is designed as a completely sealed enclosure, so the heat from the NPU and the peripherals inside builds up to an extreme degree. So a heatsink is sometimes attached to compensate, and some products go as far as designing the outer case from a metal with high thermal conductivity, putting the NPU in contact with the case and moving the heat outside quickly.

{{< svg src="heat-en.svg" caption="Two ways to handle NPU heat in a sealed AI camera (conceptual sketch)" >}}

### Memory prices and reliability

![A Samsung Electronics memory module carrying four LPDDR5X chips, an SPD and a PMIC](img/lpddr5x-module.jpg "A memory module carrying four LPDDR5X chips, an SPD and a PMIC. Image: Samsung Electronics")

As LPDDR RAM prices soared, some have no choice but to reball used RAM with cream solder (solder paste) to stay price competitive. Reballing means melting and removing the solder balls under the chip, placing new balls on the pads, and reflowing again to attach it. The chip has already been through soldering and heat once, and reballing puts it through heat a few more times. There is also no guarantee that every single joint bonds as evenly as on a new chip. Memory reliability then drops, the product's error rate rises, and the replacement cycle becomes too short.

![Six steps of placing a solder ball and reflowing to form a joint between two substrates](img/solder-ball-joint.jpg "How a solder ball joint is formed (example): ball placement → first reflow → substrate placement → second reflow → spacer removal → finished joint. Even making a single joint takes two reflows")

### What cannot be seen from the desk

Problems like these are hard to see at the design stage. Kiyonari saying that theory without knowing the field is useless is the same point. It was the same in the [sewing machine pedal circuit analysis](../../guides/circuit-guide-01/index.md) I wrote up recently. AI checked everything drawn on the schematic without missing anything, but it did not know the things that can only be known in the field, such as where the signal comes from, or the fact that touching the scope ground trips the production line breaker.

## The mindset to have when using AI

In the end, I think the mindset to have when using AI comes down to three things.

First, the barrier to entry for making a well-finished product that buyers want has come down, so do not be afraid of learning the technology needed to reach the goal.

Second, do not forget that although AI has made it easy to get from 0 to 70, getting from 70 to 99 can still take as much time and money as before. The "finish" Kiyonari spoke of is exactly this stretch. Polishing, one by one, the problems that show up in the field, like a case that does not shed heat or memory that does not last, is not something AI finishes for you.

{{< svg src="curve-en.svg" caption="The stretch AI shortened and the stretch it did not (conceptual sketch)" >}}

Third, when placed in an environment where what is wanted cannot be built as is, the decision of what to give up as a trade-off belongs to a person. Choices such as whether to deal with the heat of a sealed case with a heatsink or switch to a metal case, or how much reliability to give away to meet the memory price, are of this kind.

What I have to do is not avoid AI, but choose well what can be made with AI and how to go about it. I feel I should follow the decision that is best for the given situation, even if it is not the best possible.

To borrow Kiyonari's words, the era of holding out on craftsmanship alone has passed, and it is now an era in which value creation has to be added to survive. I suspect that what connects the two is judgment. I have no intention of placing myself today next to the story of ventures selling brains half a century ago. I only feel that the work of choosing what to make with AI and what to give up is the part that I, still a person, have to hold on to.

## Related posts

- [How a firmware developer reads a single schematic](../../guides/circuit-guide-01/index.md): compares what AI did and did not do on the same circuit.
- [EN683 NPU real-time detection: problems and fixes](../../guides/en683-npu-issue/index.md): a write-up of where I got stuck while actually running the NPU of an IP camera.

## References

- Interview with Kiyonari Tadao, Topclass (topclass.chosun.com): career, the quoted remarks, and the photo
- Hosei University academic repository document [ino_1_yamazaki.pdf](https://hosei.ecats-library.jp/da/repository/00003279/ino_1_yamazaki.pdf): how the name "venture business" was given, the 1971 book, the founding of the association in 1974
- 文部科学省 中央教育審議会 議事録(2004), [役員名簿](https://www.mext.go.jp/b_menu/shingi/chukyo/chukyo4/003/gijiroku/04091401/004/001.htm): the title of president of Hosei University
- 소준섭, ["'벤처 기업', 이 말도 일본식 영어입니다"](https://www.ohmynews.com/NWS_Web/View/at_pg.aspx?CNTN_CD=A0002804896) ("'Venture company' is Japanese-made English too"), OhmyNews, 2022: the route by which the word "venture company" (벤처기업) entered Korea
