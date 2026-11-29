---
layout: post
title: "Will Superintelligence Take Our Jobs? A Security Person's View"
date: 2026-11-29
tags: [AI, superintelligence, workforce, identity, AI agents, future of work]
summary: "Everyone is asking whether AI will replace us. Here is what history says, what the 2026 evidence actually shows, and why I think the real question is who holds the keys."
---

Hardly a week goes by now without someone asking me about AI.

A client wants to know if they still need a full operations team next year. A junior engineer asks if it is still worth learning Active Directory properly when a chatbot can explain it in seconds. A friend asks, half joking, whether their kids should bother studying computing at all.

Underneath all of these is the same worry. If superintelligence really is coming, is there still a place for us?

I don't have a crystal ball. What I do have is fourteen years of looking at systems and asking three questions. What can this thing actually do? Where does it break? And who holds the keys? I think those questions are just as useful here as they are in a PAM design review.

## First, what are we even talking about?

The terms get thrown around loosely, so here is how I use them.

Most of what we have today is **generative AI**: models that write text and code and make images when you ask. On top of that we now have **AI agents**, which don't just answer but go and do things, using tools and accounts and APIs. **AGI** usually means a system that can handle most of the thinking work a skilled person can. **Superintelligence** goes further: something clearly better than the best humans at nearly everything that takes brainpower.

We have the first two. We don't have the last two. The whole debate is really about how quickly, or whether, we get from here to there.

## We have been scared of this before

Every big wave of automation has come with the same fear, and it's worth remembering how those stories actually ended.

In the 1810s the Luddites smashed the new weaving machines in the north of England. We remember them as people who hated progress, but that isn't quite fair. They were skilled workers watching their income vanish with no say in it and nothing to catch them. They were right that their craft would lose its value. What they couldn't see was that cheap cloth would create so much demand that the textile industry would end up employing far more people than before. Just not them, and not on the same terms.

Then there's the ATM, which I find the most interesting example. When cash machines spread in the 1970s and 80s, everyone assumed bank tellers were finished. Each branch did need fewer tellers. But that made branches cheaper to run, so banks opened more of them, and for decades the total number of tellers in the US barely moved. The economist James Bessen has written a lot about this. The job didn't disappear. It turned from counting cash into selling and helping customers.

The spreadsheet did something similar. VisiCalc in 1979, and later Excel, let one person do in an afternoon what used to take a room of clerks a week. A lot of those clerk jobs did go. But once analysis became cheap, companies wanted much more of it, and the number of analysts and accountants grew.

And of course there were the moments that felt like the end of human thinking. Deep Blue beat Kasparov at chess in 1997. AlphaGo beat Lee Sedol at Go in 2016. People said the game was over, literally. Today more people play chess than ever, and the best players use engines as sparring partners.

So the pattern is fairly clear. Machines take over tasks first, jobs get reshaped around them, and overall there tends to be more work, not less. But I don't want to make that sound comfortable. The people who lose out in these shifts are very often not the people who benefit. Some never earn what they used to. "It worked out on average" means very little if you are the one it didn't work out for.

## What's actually happening right now

The current wave really goes back to a 2017 paper from Google, "Attention Is All You Need", which introduced the transformer architecture behind today's language models. Most people didn't notice until ChatGPT arrived in November 2022. Since then things have moved fast. Models write decent code, work through long problems, use tools, and increasingly act on their own.

So have the jobs gone? Not in the way the headlines suggest. But not "nothing to see here" either.

Research from the Stanford Digital Economy Lab and the OECD finds no sign yet of AI wiping out jobs across the economy. Where it gets uncomfortable is with young people. Stanford's work on payroll data shows that 22 to 25 year olds in the most AI-exposed jobs are doing noticeably worse than you would expect. The drop is sharpest where companies use AI to automate the work outright. Where AI is used to help people do their jobs, employment is holding up or even rising.

That fits what I see. The tasks AI is good at today are exactly the ones we used to hand to juniors: first drafts, summaries, basic analysis, simple scripts. Those are also the tasks people learned on.

Looking ahead, the World Economic Forum's Future of Jobs Report 2025 expects around 92 million roles to be displaced by 2030 and about 170 million new ones to appear. On paper that's a healthy net gain. In real life it's tens of millions of people having to change what they do.

On superintelligence itself, opinions are all over the place. Some heads of the big AI labs talk about extremely capable systems arriving before 2030. Plenty of researchers think it will take much longer, and surveys of AI researchers have put even odds on "better than humans at everything" decades away. Lab predictions have slipped before, too, and the people making them have obvious reasons to sound optimistic. My own view is to plan for fast change without betting the business on any particular date.

## Why I see this as an identity problem

This is the part that people outside security tend to miss.

AI doesn't just change who does the work. It changes who, or what, has access.

An AI agent that reads your email, raises tickets and changes cloud settings needs credentials to do any of that. That makes it an identity, and often a very powerful one. CyberArk's research last year found machine identities already outnumber human ones by more than 80 to 1. Yet most organisations I speak to still only think of people as "privileged".

When I wrote about the Uber breach, the turning point was an admin password sitting in a PowerShell script on a file share. Now imagine the same mistake with an AI agent. It has a long-lived API key with broad rights. Nobody quite remembers who set it up. It runs all night. And unlike a script, it can be talked into things. A poisoned document or a web page with hidden instructions (prompt injection) can turn a helpful agent into the attacker's hands, working at machine speed before anyone is awake to notice.

Attackers get these tools as well. Phishing emails are better written. Cloning someone's voice for a fake helpdesk call is cheap. The kind of social engineering that got the Uber contractor to approve that MFA prompt becomes something you can run at scale.

None of this needs brand new thinking. It needs us to apply what we already know, properly, to a new kind of user:

| What to do | What it looks like for AI agents |
|---|---|
| Know what you have | Keep a register of every agent, who owns it, what it is for and what it can touch |
| Least privilege | Give it the rights it needs for its job and nothing extra |
| Just-in-time access | Grant elevated rights for the task, then take them away |
| No secrets lying around | No keys in prompts, code or config. Pull them from a vault when needed |
| A human in the loop | Someone approves anything high impact, like deleting data or moving money |
| Watch the sessions | Log every action and alert when behaviour looks off |
| A kill switch | Be able to shut an agent down and revoke its credentials in minutes |
| Breakglass that doesn't need AI | Your emergency access should never depend on an AI system working |

## So, will it replace us?

My honest answer: it will take over a lot of tasks, change almost every job, and get rid of some jobs completely. What it won't remove, at least not soon, is the need for people who can weigh things up, make the call and own the consequences.

Take three roles I know well.

**The SOC analyst.** A lot of tier-one work is triaging alerts, closing false positives and writing up tickets. AI already handles plenty of that, and the classic tier-one job is going to shrink. But someone still has to decide whether to pull a production server off the network at 3am. Someone has to stand in front of the board and explain what happened. I expect analysts to move up into investigation, threat hunting and supervising the agents that do the grunt work.

**The PAM engineer.** Onboarding accounts, writing connectors and building reports can mostly be automated. Deciding how a breakglass process should work, who should be a custodian, or how much risk to accept during a merger is a different kind of work. That's about trust and context, and it will stay with people for a long time.

**The graduate.** This is the one that keeps me up at night. If AI does all the junior work, how does anyone become a senior? Companies that stop hiring juniors will save money this year and have no experts in ten years. I think this is one of the biggest leadership problems we are going to face, and very few people are talking about it.

## Where this could go

Nobody knows which way this will break, so I find it more useful to think in a few rough scenarios.

**It keeps improving at roughly today's pace.** Agents become normal workplace tools. Most jobs change, some shrink, and new ones appear in AI operations, governance and assurance. This is the ATM story again, just faster.

**It takes off.** Systems reach expert level in many fields within a few years. Knowledge work gets disrupted quickly and at scale, and governments come under real pressure to rethink safety nets. In this world, keeping AI systems under control stops being a technical detail and becomes the main risk.

**It stalls.** Cost, data or reliability limits slow things down. AI ends up a bit like the spreadsheet: everywhere, genuinely useful, but with a person still owning the result.

Whichever way it goes, a few things look true to me. Whoever controls the identities and permissions of AI systems controls what those systems can do. Trust, accountability and judgement keep their value. And the people who learn to work alongside AI will do better than those who ignore it or are frightened of it.

## What I'd do now

If you lead a security team, start treating every AI agent as a privileged identity today, not after the first incident. Bring agents into your PAM and identity governance programmes. Write down what data and systems they are allowed to touch. Test them against prompt injection the same way you would pen test anything else. And please keep hiring juniors. Give them roles where they learn by supervising AI rather than being replaced by it.

If you're early in your career, go deep on the fundamentals. AI makes shallow knowledge cheap and deep knowledge rare. Use these tools every day so you learn where they fall over. And build skills that sit close to decisions: risk, architecture, leading an incident, explaining things clearly to people who aren't technical.

If you run a business, judge AI by what it improves, not just by how many roles it removes. Plan the reskilling before you plan the cuts. And ask your security team one question: if one of our AI agents went rogue tonight, how quickly could we stop it?

If they can't answer, that's where I would start.

The machines are getting smarter. Our job is to make sure the keys stay in the right hands.

*Sources include the Stanford Digital Economy Lab, the OECD, the World Economic Forum's Future of Jobs Report 2025, CyberArk's identity security research and public statements by AI lab leaders. Forecasts are forecasts, not facts. The views are my own.*
