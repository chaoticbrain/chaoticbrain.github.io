---
title: "We Are in the Golden Age of AI Development"
description: "AI is cheap, good, and accessible, for now. If you have a project that can benefit from agentic engineering, now is the time to build it."
pubDate: "Jan 1 2027"
tags: [ "AI", "software engineering", "workflow" ]
---

## We Are in the Golden Age of AI Development

I think we are living through the golden age of AI development, or more precisely, agentic engineering. AI is cheap,
good, and accessible. For now.

* The models are good enough.
* The human is still in the loop, but the loop has changed.
* The barrier between "idea" and "working software" has collapsed.
* One engineer can cover a lot more ground.
* Access is cheap, for now.
* The ecosystem is still open, for now.
* The writing is on the wall.
* So build.

---

### The models are good enough.

A few years ago AI coding tools were a fancy autocomplete. They were fun, sometimes useful, often wrong. That is no longer the case. Current models can read an unfamiliar codebase, follow the conventions already in it, plan a change across many files, run the build, read the error, and fix their own mistakes.

The latest models are so much faster than humans at writing code, and with guidance they will write GOOD code. An
individual can now produce software in hours, days, or weeks that would have taken weeks, months, or years. A single developer used AI to build [ArtCraft](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html),
a suite of open source substitutes for seven Adobe apps, in a matter of weeks. They are not perfect, but they are usable.

The current models are actually good enough to create production-grade software in timeframes that were unbelievable just a year ago. And they do it at a cost that individuals can afford.

### The human is still in the loop, but the loop has changed.

Last spring I wrote that [the code review is your signature](/blog/in-the-age-of-ai-the-code-review-is-your-signature):
the human should review the code. I have already adjusted my opinion: the human should review the commit message *and* the code.

The partnership is what makes this time so productive and, honestly, so fun. The AI is good enough to do real work, with lightweight supervision now. I make the decisions, the AI does the heavy lifting, and I review what it did. I still need to understand the architecture. I still need to know why the code works. I still own the result.

### The barrier between "idea" and "working software" has collapsed.

How many side projects have you shelved because the boring parts were too much work? The scaffolding, the build config, the auth, the deployment pipeline, the "I just need to learn this one library first."

The current power and cost of AI has let me build a few projects that have been on my mind
for literal years but that I never had the time for. With AI, they became weekend projects:
[Project Greenfly](/projects/project-greenfly), the [Spektrum VTX Controller](/projects/analog-vtx-controller-for-spektrum-radios), and a
few more unpublished projects.

And it is not just me. Look at CAD. Six months ago, if you wanted to do CAD without paying thousands for professional software, your options were pretty limited:

* **Autodesk Fusion 360 hobby license:** Free (as in beer), but you cannot sell your designs.
* **Onshape:** Free (as in beer), but all your designs are forced open source.
* **OpenSCAD:** Free (as in speech), but you write a program to create your design. No direct modeling.
* **FreeCAD:** Free (as in speech), but the learning curve is a BRICK WALL.

*Side note:* When Fusion 360 changed its license from "you can make up to $1,000/year" to "you cannot sell for profit," I pulled all of my designs and started, painfully, learning FreeCAD. I now use FreeCAD exclusively, and in the past year it has come a long way in terms of usability.

In the past three to six months, hobbyists armed with AI budgets have created multiple new CAD packages that are as easy to use as Fusion 360 and as free as FreeCAD. [SolidCraft](https://solidcraft.io/), [MitCAD](https://mitcad.org/), and a
few others are making both Fusion and FreeCAD run for their hobby market share.

### One engineer can cover a lot more ground.

I am a software engineer. I am not an electrical engineer, a mechanical designer, or a technical writer, but my hobby projects need all of those. AI does not make me an expert in those fields, but it makes me a competent beginner much
faster. It explains the datasheet. It catches the obvious mistake in the schematic. It points me at the right question to ask.

This is the part I think gets lost in the "AI will replace engineers" noise. For people who already know how to build things, AI widens the range of what they can build. The depth still comes from you. The breadth is now a lot cheaper.

### Access is cheap, for now.

Right now, for the price of a couple of streaming subscriptions, you get access to some of the most expensive computing ever built. The AI companies are fighting for market share, and that fight is being paid for with investor money.

This is the drug dealer strategy: get people hooked before you pull the rug. My guess is that the rug will not get pulled until regulation lets them prevent competition (regulatory capture), or until their shareholders demand actual profits. We have seen this pattern before with ride-sharing, streaming, and cloud hosting. Cheap first, profitable later.

### The ecosystem is still open, for now.

Today you can choose your model, your editor, your agent, and your workflow. You can write your own skills and tools, connect them to your own systems, and share them with others. Open-weight models are competitive, and you can run them on your own hardware.

That last part is what the big AI companies are afraid of. If local AI gets "good enough," it crashes their business model.

### The writing is on the wall.

I do not think this era will last. Look at what the people running these companies are already doing and saying:

* Anthropic is putting "guardrails" in place: its terms prohibit reverse engineering and using Claude's output to train other models, and it has said it will
  [block research on LLM pretraining](https://xenospectrum.com/en/anthropic-opus-pretraining-research-block/) starting
  with its next Opus model, while exempting its own internal research models. They are also starting to [block medical research](https://www.scientificamerican.com/article/why-scientists-are-pushing-back-against-anthropics-claude-ai-restrictions/). 
* OpenAI has floated taking
  [a cut of the revenue from discoveries made with its models](https://news.aibase.com/news/24859), starting with drug discovery, and is considering the same "profit sharing" model for other areas.
* OpenAI's CEO, Sam Altman, said it is ["quite terrible"](https://www.tomshardware.com/tech-industry/data-centers/openai-ceo-says-its-quite-terrible-for-your-pc-to-have-ram-sam-altman-says-data-centers-offer-better-utilization) for RAM to sit in your PC instead of a data center.
* Meta's chief AI officer, Alexandr Wang, [called humans "so stupid"](https://www.cnn.com/2026/12/30/business/meta-ai-chief-alexandr-wang-apology-hnk) (along
  with a slur) at a private founders' event, and said tech giants would slowly hollow out "the entirety of human society and economy." He later apologized and said his words were taken out of context. 

The writing is on the wall in very bold letters:

* **WE WANT TO BE THE SOLE PROVIDERS OF AI.**
* **WE WANT TO CONTROL WHAT YOU CAN AND CANNOT DO.**
* **WE WANT A CUT OF ALL PROFITS.**

### So build.

So yeah, I think we are currently in the golden age of agentic engineering. AI is cheap, good, and accessible, for now. If you have a software project, or anything else that can benefit from agentic engineering, now is the time to do it. Before the rug pull, before the "guardrails" limit what you can do, and before regulations prevent you from even downloading open-weight models.

Pick the project you shelved and finish it. Learn the thing you always thought was out of reach. Buil the tool you  wish existed.

Just do it with your eyes open. Understand what you ship. Review what the AI writes, the code and the commit message. Keep your skills sharp, so that when the golden age ends, you are the engineer who knows how things actually work, not the one who forgot.

The window is open. Use it.

#### References

[Photoshop, Premiere & more: Experienced Rust developer recreates Adobe suite with AI assistance as open source](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html)

[Anthropic Usage Policy (2026)](https://www-cdn.anthropic.com/files/4zrzovbb/website/6ae2f5bb8675bcd9fac006125817ba1393b396e4.pdf)

[Anthropic to Restrict LLM Pretraining Research in Next Claude Opus](https://xenospectrum.com/en/anthropic-opus-pretraining-research-block/)

[OpenAI to Take a Percentage from Customer AI-Assisted R&D Outcomes](https://news.aibase.com/news/24859)

[OpenAI CEO says it's 'quite terrible' for your PC to have RAM](https://www.tomshardware.com/tech-industry/data-centers/openai-ceo-says-its-quite-terrible-for-your-pc-to-have-ram-sam-altman-says-data-centers-offer-better-utilization)

[Meta AI chief apologizes after using a slur to describe 'stupid' humans](https://www.cnn.com/2026/12/30/business/meta-ai-chief-alexandr-wang-apology-hnk)


** FOOTNOTE:  

I used Anthropic's claude to help me edit and reword my thoughts. Claude deleted statements I wrote about Anthropic implementing guardrails and preventing medical research, LLM Training, and reverse engineering.  Take of that what you will. 