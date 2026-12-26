---
title: LLVM and Dune
url: https://maskray.me/blog/llvm-and-dune
source: MaskRay
date: 2026-12-25
fetch_date: 2026-12-26T07:57:15.980153
---

# LLVM and Dune

[Skip to content](#main-content)

[MaskRay](https://maskray.me/blog/)

* [Archives](https://maskray.me/blog/archives)
* [tags](https://maskray.me/blog/tags)
* [Feeds](https://maskray.me/feeds/)
* [TIL](https://maskray.me/til/)
* [Presentations](https://maskray.me/presentations/)

# LLVM and Dune

[MaskRay](https://maskray.me/blog "MaskRay")
* 25th Dec 2026
* â¢9 min read
* â¢Tags:
* [llvm](https://maskray.me/blog/tags/llvm/)

### Table of Contents

* [The Scattering](#the-scattering)
* [ä¸­æç](#zh)
  + [å¤§ç¦»æ£](#zh-scattering)

I recently watched *Dune: Part Three*, and it made me think of LLVM. (No spoilers for the film, but I do mention plot points from the later books.)

[ä¸­æç](/blog/llvm-and-dune#zh)

LLVM is more than twenty years old. Many incremental improvements are still worth making, but they can't solve the fundamental problems, such as performance: some modules need to be rewritten.

Coding agents have made writing code extremely cheap. This is true in my own experience: I [rewrote the ELF linker](https://github.com/MaskRay/auld) (out-of-tree), and it runs much faster. With ld.lld and a test suite to check the output against, the code doesn't have to be read line by line.

Most of LLVM has no such reference to check against. The only safeguard is people who understand the code. A rewrite always brings a batch of miscompiles, which is not frightening in itself: in the past, after a period of fixing, the code would stabilize, because someone understood it and each fix meant one bug fewer. Code that nobody has read is different. The fix may well be another patch nobody understands, and the process may never converge. A miscompile might not surface until months later, in someone else's product.

Once code is cheap, what's expensive is judgment.

In *Dune*, the Navigators rely on spice to foresee the dangers along their route; without spice, the ships dare not fly. LLVM's spice is the judgment of the few people who really know the field: whether a patch will cause trouble months from now, whether it is good or bad for the project as a whole, only they can tell.
In many areas, patches don't actually lack reviewers: at many companies, their own people write them, their own people approve them, and their own people merge them. What's lacking is people who review on behalf of the whole project. Being useful to your own product and making LLVM better are two different things.

Spice comes from sandworms, and a sandworm takes many years to grow. So do reviewers: you write patches, get reviewed, and come to know a module inside out, which for some modules takes years. The Fremen dream of turning Arrakis green, but water is poison to the sandworms. Cheap code is that water: if a newcomer's patch came from an agent, the review comments are no longer teaching a person.

The books have synthetic spice too: the Tleilaxu learn to mass-produce it, and Arrakis is no longer indispensable. Having agents do the reviewing may be LLVM's synthetic spice. It can catch plenty of mistakes; the real consequence is that there is even less reason for anyone to raise sandworms. Maintainers grow out of reviewers: when this generation steps down, no one will take over, and no one will be qualified to say the agent is wrong.

The Bene Gesserit did not rely on synthetic spice alone. They carried off the last sandworm, and for its sake turned their own lush green planet into a desert.

## The Scattering

The backdrop of Herbert's later books is the Scattering: humanity disperses in all directions, and there is no longer a center to depend on. LLVM may be heading the same way. The companies already write, approve, and merge their own patches; one step further, and each maintains its own implementation, sharing only file formats and tests, and perhaps not even the IR.

Those without a House won't necessarily be left with no one to look after them: distributions can pick a House, small languages can maintain their own branches, and hobbyists will take over the obscure architectures. It's just that today, when one miscompile is fixed, everyone benefits; after the Scattering, the same bug has to be fixed many times over.

Conversely, if a rewrite that nobody has read through, and that has no reference to check against, is merged upstream today, everyone is hit at once; after the Scattering, it harms only one House. In the books, the Scattering is exactly this kind of insurance. Whether it's worth it, I can't say.

But this insurance doesn't come for free. The books call the road to it the "Golden Path": Leto II rules for three and a half thousand years, keeping his grip on the spice and suppressing travel, so that humanity will never again tie its fate to a single center. After his death the spice supply is cut off, famine follows, and humanity scatters. The famine was part of his plan.

If LLVM has a Golden Path, it won't be preserving a unified upstream. It will be using the time while LLVM is still the center to move what is shared out of a single implementation and into contracts: IR semantics, file formats, tests not tied to any particular implementation, verification tools. That way, after the Scattering, the various implementations can still be checked against one another. Tests and verification tools are something one person can start on; a specification needs everyone's acceptance, but someone has to write it first.

Leto could do all this because he could hold people back: for three and a half thousand years no one could leave, and he let go only once he was ready. LLVM can't hold anyone back. No one can tell the Great Houses, "If you touch the common parts, approval by your own people doesn't count." And if someone did say it, they would simply turn and walk away.
When that day comes, each House will be holding a body of code that nobody has read through, with no way to check one against another.

## ä¸­æç

æè¿çäºãæ²ä¸3ãï¼æ³å°äº LLVMãï¼ä¸æ¶åçµå½±å§éï¼ä½ä¼æå°åèåå é¨çæèãï¼

LLVM å·²ç»äºåå¤å²äºãå¾å¤å¢éæ¹è¿ä»ç¶å¼å¾åï¼ä½è§£å³ä¸äºæ ¹æ¬é®é¢ï¼å¦æ§è½ï¼ï¼æäºæ¨¡åéè¦éåã

coding agent è®©åä»£ç åå¾æå¶ä¾¿å®ãç¡®å®å¦æ­¤ï¼æ[éåäº ELF linker](https://github.com/MaskRay/auld) (out-of-tree)ï¼è¿è¡å¿«äºå¾å¤ââæ ld.lld åæµè¯éå¯¹ç§è¾åºï¼ä»£ç ä¸å¿éè¡å»è¯»ã

LLVM çå¤§é¨åä»£ç æ²¡æè¿æ ·çå¯¹ç§ç©ï¼è½æå³çåªæè¯»æä»£ç çäººãéåæ»ä¼å¸¦æ¥ä¸æ¹è¯¯ç¼è¯ï¼è¿æ¬èº«ä¸å¯æï¼ä»¥å¾ä¿®ä¸ä¸æ®µæ¶é´ï¼ä»£ç å°±ç¨³å®ä¸æ¥ï¼å ä¸ºæ»æäººæå®ï¼ä¿®ä¸å¤å°ä¸å¤ãæ²¡äººè¯»è¿çä»£ç ä¸æ¯è¿æ ·ãä¿®å¤å¾å¯è½æ¯åä¸ä¸ªæ²¡äººçå¾æçè¡¥ä¸ï¼ä¹æªå¿ä¼æ¶æãä¸æ¬¡è¯¯ç¼è¯å¯è½å ä¸ªæåæå¨å«äººçäº§åéæ´é²ã

ä»£ç ä¾¿å®ä¹åï¼è´µçæ¯å¤æ­ã

ãæ²ä¸ãéï¼é¢èªåé é¦æé¢è§èªè·¯ä¸çå±é©ï¼æ²¡æé¦æï¼è¹å°±ä¸æ¢å¼ãLLVM çé¦ææ¯å°æ°æè¡çäººçå¤æ­ï¼ä¸ä¸ªè¡¥ä¸ä¼ä¸ä¼å¨å ä¸ªæååºäºï¼å¯¹æ´ä¸ªé¡¹ç®æ¯å¥½æ¯åï¼åªæä»ä»¬çå¾åºæ¥ã
å¾å¤é¢åçè¡¥ä¸å¶å®ä¸ç¼ºäººçï¼å¾å¤å¬å¸èªå·±äººåï¼èªå·±äººæ¹ï¼èªå·±äººåãç¼ºçæ¯æ¿æ´ä¸ªé¡¹ç®ççäººãå¯¹èªå®¶äº§åæç¨ï¼åè®© LLVM åå¥½ï¼æ¯ä¸¤åäºã

é¦ææ¥èªæ²è«ï¼æ²è«è¦å¤å¹´æè½é¿æãå®¡éèä¹ä¸æ ·ï¼åè¡¥ä¸ï¼è¢«äººå®¡ï¼åéä¸ä¸ªæ¨¡åï¼æäºæ¨¡åéè¦å å¹´çç§¯ç´¯ãå¼é·æ¼äººæ¢¦æ³è®©åæç§æ¯åç»¿ï¼å¯æ°´å¯¹æ²è«æ¯æ¯è¯ãå»ä»·çä»£ç å°±æ¯è¿æ ·çæ°´ï¼æ°äººçè¡¥ä¸è¥åºèªæºè½ä½ï¼å®¡éæè§æä¼çå°±ä¸åæ¯ä¸ä¸ªäººã

ä¹¦éä¹æäººé é¦æï¼ç¹è±æäººå­¦ä¼éäº§ï¼åæç§æ¯ä¸åä¸å¯æç¼ºãè®©æºè½ä½æ¥å®¡éï¼ä¹è®¸å°±æ¯ LLVM çäººé é¦æãå®è½æåºä¸å°éï¼çæ­£çåææ¯æ´æ²¡äººæçç±å»æ²è«ãç»´æ¤èæ¯ä»å®¡éèéé¿åºæ¥çï¼è¿ä¸ä»£äººéä¸å»ï¼æ²¡äººæ¥æï¼ä¹æ²¡äººæèµæ ¼è¯´æºè½ä½éäºã

å§å¦¹ä¼æ²¡æ...