# Cato: The AI assistant I built around my working day

*Case 15 · Updated 7 December 2026*

A colleague wanted to mark a sales opportunity as a duplicate. My assistant asked the team to vote on it.

It took Cato **5 minutes and 14 seconds** to turn the message into a mockup and a poll. I cancelled the poll.

The team already had a way to record why an opportunity was closed. One answer was missing. I wanted Cato to recognise that gap and investigate it.

## One assistant, different jobs

I’m a commercial director. In the morning I want to know what needs a decision. During the day a colleague might need an answer about an app. Later I want to know if the change we discussed actually reached the people who asked for it.

I built Cato around those moments. WhatsApp is where much of the conversation happens. The work also runs through my calendar, inboxes, project documents, code and release checks.

| Where I use Cato | What I built it to do |
|---|---|
| Morning brief | Bring today’s calendar, incoming mail and work waiting for a decision into a short briefing. Link back to the underlying work. |
| Voice and dashboard | Check progress, see which work sessions are waiting and pick up a question away from my desk. |
| AI development groups | In selected groups, follow the discussion and answer automatically without waiting for a mention. Look up project material, investigate code questions and stay quiet when there is nothing useful to add. |
| App feedback | Take a message or screenshot, investigate a problem, or show a proposed change and ask the group to vote. Keep follow-up messages with the original request. |
| Software changes | For eligible reports, prepare a fix in an isolated copy of the project, run checks and open a pull request. A separate process decides which changes qualify for automatic merging. |
| After release | Check deployment results and bring a French and Dutch summary of released changes back to the app feedback group. |

These are capabilities I built. They have different permissions and schedules. Automatic WhatsApp replies and release announcements are paused as of 7 December 2026.

## What happened on 26 November 2026

Two reports came into the app feedback group that day. One concerned the default language for a new contact. The other was the missing duplicate option.

| Report | Time to mockup and poll |
|---|---:|
| Default language | 6 min 48 sec |
| Duplicate option | 5 min 14 sec |

I withdrew both polls and sent the reports through as corrections. An automated check failed on the first fix. The second job never started. I took over and got both changes merged that afternoon.

That afternoon the group got pictures of both changes. The release note followed that evening in French and Dutch. There was another mistake in the handoff. We had told the group they would get to confirm the result before it went live. When I took over, that step got missed.

I changed the instructions Cato uses to separate a gap in an existing function from a request for something new. I still need to see that work on a fresh report from start to finish. And a confirmation promised to a colleague needs to survive a change of hands.

## What happens in the development groups

In a development group, someone can ask how a feature works without addressing Cato by name. Cato can consult the documents and code I’ve made available to that group. A deeper investigation runs separately, so I can pick up the findings on my phone and continue the work.

The app feedback group has a different job. A colleague can send a screenshot and describe what went wrong. If the team needs to choose between options, a preview and a vote make sense. If an existing feature is incomplete, I want Cato to investigate the gap first. That was the distinction it missed in November.

## What Cato can decide

A question about how an app works can get an automatic answer in an approved group. A proposed change can get a preview. Permission to investigate a problem does not automatically give permission to ship a fix.

Code checks the chat and sender before a fix can start. The responder also checks for sensitive information before sending a reply. I can pause outgoing replies without changing the model’s instructions.

Sender identity matters too. On day one, a message signed “Cato” went out from my own WhatsApp number. Today the responder uses Cato’s own connection, and it recognises its own messages even in groups where replies have no signature.

The responder passed 491 unit tests on 6 December using simulated conversations. The two November reports tell me something the tests cannot. I can measure how quickly a colleague got a preview. I cannot yet claim that Cato took either issue all the way to release on its own.

## What I would measure next

- How often did Cato choose the right next step on the first try?
- How often did I have to step in, and where?
- Did the person who reported the issue confirm that the fix worked?

## Related cases

[Release decisions](02-autonomous-multi-pr-pipelines.md) and [how I check whether people use what I ship](14-shipped-is-not-used.md).
