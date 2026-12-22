# December 21 — Journal and English Review

## 1. Original version

The text below is preserved as written, including spelling, punctuation, and numbering.

```text


1. I don't want to write a diary everyday, becaseu I will spend some time with family and my boddies.
I will wirite it if I have a free time on the weeken.

2. somethis I want to startup my own business, but I don't know and find a industry to try it.
if we don't know the future, we just keep running and moving. keep improving ourself. we may comme corss a luck things.

3. I learn some new phase with ai when I drving my car , I just have a good conversation with ai .
suck as:
go on 
go ahead
interrupt resume
circle back
loop back
continue to do something and continue doing something
it 's very useful in our daily conversation.

3. My daughter had a severe cold. no fever but heavy in sneeze and nose stuffy and runny nose。
1.runny nose
2.stuffy nose
3.sometimes will sneeze

and I take her to hospital to check again.

4. I buy some new clothes. it's inner clothes. I can take off the outer clothes in the office with hot air condition。

I should talk about more topic about my job or work in english intead of my daily life.
that is where I should focus more.

today my project update in stand-up.


1.The compliance check already passed in Product, Allowance Tempate , Tenant Seperation Util in sirius system.
I have already double check it before our meeting started. So I move the task into for review stage.
I am going to upgrade the UCL Serve which I did it before  stucked by pipeline. now the pipeline already fixed。so I will continue to do it.( in this situation
 should I use ‘continue’)?

that's all from my side.


next: I will share how to fix security issue to meet the compliance check.


 our some backend service will regular scan our third party dependency of java spring-boot service.

if the pakcage includes some vulnerable issue our service will flag it as [security issue] with some score base on the severity of vulnerable.

we can review and assess scanning report in svm system.

each item of scaning report has due date. we must finised our assessment before due date. if we don't the sirius system will mark the compliance as not compliance.

in previous, we don't konw how the SVM system work

in my understand.

The scaning report already tell us some key point:
1. which package include vulnerable issue.
2. what kind of vulnerable issue package facing with unique identification.
3. which version already fixed it.
4. due date that we should finised our assement. if we cannot finiseed before due date. the sirius will mark our application as not compliance.

those actions may will can take base on my understanding.

1.upgrade the package which declare explicit version in pom instead of managed by parent pom into greater or euqal that version which already fixed the vulnerable issue. 

from my understand, it's only way we can do to fix it ,
becase we cannot directly fix vulnerable codes in third party. that is not recomend way to handle this kind of issue or it's not our ownership. what we can to is report it.

2.if no fixed version available we should mark it as won't fixed in svm system with remark: waiting for a fixed version to upgrade in next time.


```

## 2. Corrected and polished version

### Personal journal

1. I don't want to keep a diary every day because I also want to spend time with my family and friends. I'll write when I have some free time on the weekend.

2. Sometimes I want to start my own business, but I haven't figured out which industry to enter. Even if we don't know what the future holds, we can keep moving forward and improving ourselves. We may come across a good opportunity along the way.

3. I had a good conversation with AI while driving and learned some useful phrases and expressions, such as “go on,” “go ahead,” “circle back,” and “loop back.” I also learned how to use “interrupt” and “resume,” as well as the difference between “continue to do something” and “continue doing something.” These expressions are useful in everyday conversations.

4. My daughter had a bad cold. She didn't have a fever, but she had a stuffy, runny nose and was sneezing a lot. I took her back to the hospital for another checkup.

5. I bought some new clothes to wear under my outer layers. That way, I can take off my jacket when the office gets too warm because of the heating.

I should talk more about work-related topics in English instead of focusing only on my daily life. That's an area I should spend more time on.

### Today's stand-up update

Product, Allowance Template, and Tenant Separation Util have all passed the compliance checks in Sirius. I double-checked the results before the meeting and moved the task to the “For Review” stage.

I'm going to resume the UCL service upgrade. I started it earlier, but a pipeline issue blocked my progress. The issue has now been fixed, so I can continue with the upgrade.

That's all from me.

### Explaining security issues and compliance checks

Next, I'd like to explain how we address security issues to meet our compliance requirements.

Some of our backend services regularly scan the third-party dependencies used by our Java Spring Boot services. If a scan detects a vulnerability in a package, it flags the finding as a security issue and assigns it a score based on the vulnerability's severity.

We can review and assess the scan findings in SVM. Each finding has a due date, and we must complete our assessment by that date. If we miss the deadline, Sirius marks our application as non-compliant.

Previously, we didn't fully understand how SVM worked. As I understand it, the scan report provides the following information:

1. Which package contains a vulnerability.
2. What the vulnerability is and its unique identifier.
3. Which version contains a fix, if a fixed version is available.
4. The deadline for completing the assessment. If we miss that deadline, Sirius marks our application as non-compliant.

Based on my understanding, we can consider the following actions:

1. If the dependency's version is explicitly declared in our `pom.xml`, rather than managed by the parent POM, upgrade it to a compatible version that fixes the vulnerability. If the version is managed by the parent POM, we need to update the relevant dependency management configuration or parent version, as appropriate.

   Upgrading to a fixed version is usually the most straightforward approach. We generally don't maintain the source code of third-party dependencies, so directly patching that code is not our usual approach. We can also report the issue to the maintainers.

2. If no fixed version is available, document that in SVM and follow our team's process for unresolved vulnerabilities. If our policy requires the “Won't Fix” status for this situation, include a note such as: “No fixed version is currently available. We will reassess the issue and upgrade once a suitable fix is released.”

## 3. Natural version

This version is more conversational and suitable for speaking practice.

### Personal journal

I don't feel like writing in my journal every day. I want to make time for my family and friends, too, so I'll write on weekends when I have some free time.

Sometimes I think about starting my own business, but I'm not sure which industry I'd like to go into. I guess we don't need to have everything figured out. We just need to keep moving forward and getting better. A good opportunity might come along.

I had a nice chat with AI while driving and picked up some useful expressions, like “go on,” “go ahead,” and “circle back.” We also talked about “interrupt,” “resume,” and the two ways to use “continue.” They're all useful in everyday conversations.

My daughter had a pretty bad cold. She didn't have a fever, but her nose was stuffy and runny, and she was sneezing a lot. I took her back to the hospital to get her checked again.

I bought some new clothes for layering. The office gets pretty warm with the heating on, so I want something comfortable to wear when I take my jacket off.

I also want to practice talking about work in English, not just everyday life. That's what I'd like to focus on more.

### Stand-up update — ready to say aloud

Product, Allowance Template, and Tenant Separation Util have all passed the compliance checks in Sirius. I double-checked the results before this meeting and moved the task to “For Review.”

Next, I'll pick up the UCL service upgrade where I left off. It was blocked by a pipeline issue, but that's been fixed, so I can move forward with it now.

That's all from me.

### Explaining the security process — ready to say aloud

Let me walk you through how we handle security findings for compliance.

Our backend services regularly scan the third-party dependencies in our Java Spring Boot applications. If a scan finds a vulnerable package, it flags the issue and gives it a severity score.

We review the findings in SVM. Each finding has a deadline, and we need to finish the assessment on time. Otherwise, Sirius marks the application as non-compliant.

We didn't fully understand the process before, but here's my understanding now. The report tells us which package is affected, what the vulnerability is, its identifier, which version fixes it if a fix is available, and when the assessment is due.

If a fixed version is available, we should upgrade to a compatible version that resolves the issue. If we set the version directly in our `pom.xml`, we can update it there. If it's managed by the parent POM, we need to make the change at the appropriate dependency management level.

We usually fix these issues by upgrading the dependency rather than patching third-party code ourselves. We can also report the issue to the maintainers.

If there's no fix yet, we should document that in SVM and follow our team's policy. For example, we could write: “No fix is available yet. We'll reassess and upgrade once a suitable fixed version is released.”

## 4. Comments and useful words or phrases

### Overall feedback

Your ideas are clear, especially in the work section: you explain the scan, the deadline, and the possible actions. Practicing real stand-up updates is a good way to build vocabulary you can use immediately. Focus on short sentences, consistent verb tenses, and common word combinations rather than translating each word directly.

### Can you use “continue” in your stand-up update?

**Yes.** “I'll continue with the UCL service upgrade” is correct and natural. Because the work stopped and is now restarting, these alternatives make that meaning even clearer:

- **Resume:** “I'll resume the UCL service upgrade now that the pipeline issue has been fixed.” More formal; explicitly means restarting after a pause.
- **Pick up where I left off:** “I'll pick up the upgrade where I left off.” Natural and conversational.
- **Continue with:** “I'll continue with the upgrade now that the pipeline is working again.” Neutral and useful in a stand-up.
- **Unblocked:** “The pipeline issue has been resolved, so the upgrade is unblocked.” Common workplace language.

“Continue upgrading the service” and “continue to upgrade the service” are both grammatical and often mean the same thing. In this situation, **“continue with the upgrade”** is especially clear because it refers to a specific task. “Resume” is normally followed by a noun or an **-ing** form: “resume the upgrade” or “resume upgrading,” not “resume to upgrade.”

### Conversation expressions

| Expression | How to use it | Example |
| --- | --- | --- |
| **Go on** | Encourage someone to keep speaking. | “Go on—what happened next?” |
| **Go ahead** | Give permission or invite someone to speak or act. | “Go ahead and share your update.” |
| **Interrupt** | Speak while someone else is speaking. | “Sorry to interrupt, but could you clarify that?” |
| **Resume** | Restart something after a pause. | “Let's resume the discussion after lunch.” |
| **Circle back** | Return to a topic later; common in work conversations. | “Let's circle back to that after the stand-up.” |
| **Loop back** | Return to an earlier point or step; can overlap with “circle back.” | “Let's loop back to the dependency issue.” |
| **Loop someone in** | Include someone in a conversation or keep them informed. | “I'll loop in the security team.” |

“Interrupt” and “resume” are separate verbs, not a single phrase. Also, “loop back” does not mean the same thing as “loop someone in.”

### Personal-life vocabulary

- **Keep a diary / keep a journal:** “I don't write in my journal every day.” “Keep a journal” describes the habit; “write in my journal” describes an entry.
- **Make time for:** “I want to make time for my family.” This emphasizes deliberately setting aside time.
- **Start my own business:** More natural here than “startup my own business.” “Start up” is a verb; “startup” is a noun or adjective.
- **Figure out:** “I haven't figured out which industry to go into.” Useful when you haven't made a decision yet.
- **Keep moving forward:** “Even if I'm unsure about the future, I'll keep moving forward.”
- **An opportunity might come along:** A natural way to express your idea about encountering something lucky.
- **Pick up new expressions:** “I picked up a few expressions during our conversation.” Means learning them informally.
- **Have a bad cold:** More conversational than “have a severe cold,” although both are correct.
- **Have a stuffy nose / have a runny nose:** “She has a stuffy, runny nose.” A “blocked nose” is also common, especially in British English.
- **Get someone checked out:** “I took her to the hospital to get her checked out.” Conversational; “for another checkup” is more neutral.
- **Clothes for layering / base layers:** Use these if you mean clothes worn under other clothes. Use “underwear” only if you mean garments such as underpants or bras.
- **The heating is on:** For a warm office, say “The office gets warm with the heating on,” rather than “with hot air condition.”

### Workplace vocabulary

| Your wording | More natural wording |
| --- | --- |
| “today my project update in stand-up” | “Here's my update for today's stand-up.” |
| “the compliance check already passed” | “The application has passed the compliance check.” |
| “move the task into for review stage” | “Move the task to the ‘For Review’ stage.” |
| “stucked by pipeline” | “Blocked by a pipeline issue.” |
| “the pipeline already fixed” | “The pipeline issue has been fixed.” |
| “that's all from my side” | “That's all from me.” Your original is also common in some workplaces. |
| “in my understand” | “As I understand it” / “Based on my understanding.” |
| “vulnerable issue” | “Vulnerability” / “security issue.” |
| “scanning report” | “Scan report.” |
| “each item of scanning report” | “Each finding in the scan report.” |
| “not compliance” | “Non-compliant.” |
| “before due date” | “By the due date.” This means no later than the deadline. |
| “greater or equal that version” | “At least that version” / “that version or later.” |
| “won't fixed” | “‘Won't Fix,’” if that is the exact system status. |

### Technical wording to be careful with

- **Upgrade to a compatible fixed version**, not simply “any version greater than or equal to the fixed version.” Different release branches may have different fixes, and compatibility still needs to be checked.
- **Upgrading is usually the preferred approach, not necessarily the only option.** Depending on the issue and your team's policy, alternatives may include removing or replacing the dependency, applying a mitigation, or obtaining an approved exception.
- **No fix available does not automatically mean “Won't Fix.”** Confirm your team's SVM workflow. That label can suggest a decision not to remediate, whereas your intended meaning is “waiting for an upstream fix.”
- The descriptions of **SVM and Sirius** above reflect your account of your internal process; their behavior and status names have not been independently verified.
- I interpreted “UCL Serve” as **“UCL service.”** If it is an official product name, keep the official spelling. Likewise, preserve official component names and task-status labels when sharing your update.

### Small grammar points worth practicing

- **Every day** means each day: “I write every day.” **Everyday** is an adjective: “These are everyday expressions.”
- Say **“some free time”** or **“free time,”** not “a free time.”
- Use past tense for completed events: **“I bought,” “I took,” “I learned.”**
- Use **“has been fixed”** when a completed fix affects what you can do now.
- **Compliant** is an adjective; **compliance** is a noun: “The application is compliant” / “The application meets the compliance requirements.”
- With “we,” use **“ourselves”**: “We should keep improving ourselves.”
- You can say **“work-related topics”** instead of “topics about my job or work.”

### Reusable stand-up pattern

> **Completed:** I've completed [task] and moved it to [status].  
> **Blocker resolved:** [Task] was blocked by [issue], but that has now been resolved.  
> **Next step:** I'll resume [task] and [next action].  
> **Close:** That's all from me.




I pick up the UCL service upgrade task where. I left off.

