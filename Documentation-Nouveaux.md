# 20261105

Goldie driving

Gezza doccing

Also present: Katie, Sazza, Gus, Bermo.

## New era of Agentic programming.

- Goldie splits the difference to have claude code and RStudio working literally and figuratively side by side.
- Saras wonders why her mac is a sonofabitch

- Will work on issue #4 on new branch. Agent given instructions to do so.
- Agent wants to add per person function and then make recovery function read value for each person, and pass this through loop. Also suggests monitoring how long someone is infected for.
- Agreed for it to proceed

- Discussion about attribution of work done by AI agents.
- discussion of git commit 'squashing' to simplify multiple overwriting commits into smaller series of intelligible commits that can be used to review batches of agent work


- Agent proposes to close #4
- Agent to add new issue around individual level stuff and only code in fix for #4
- Code changes reviewed in github pull request
- seems legit
- code run in rstudio and found issue
- agent then fixed issue
- ordered agent to flag future issue around assigning time since infection in individuals infected in t0
- Final manual review or pr, merge

## Next week
- Continue working on issue #11 next week. And carve a "little bit of time" for discussion about using agentic coding in collaborative group projects. See yas then bozos


# 20261119

Driving: August
Documenting: DHD
Present: NS, SW, YB, NG

We attempt to regroup amidst Gerry's mic drop, and noting that although the notes above suggest we continue working on issue #11. The agents have been instructed to prioritise issue #13 uber alle.

What value of the Readme in this agentic era? Well, humans still exist too, but NG suggests that the AGENTS and CLAUDE be explicitly instructed to pay attention to its content.  I.e., AGENTS read Readme,  and you, Claude, read the instructions to the AGENTS.

TIP: In terminal, if you navigate to the folder of interest and type in /rc it will launch a claude code session in that folder

We ask CC to set the instruction for agents to consult the Readme. It did that thing, picking up a minor typo in a file name but deferring to user until advised otherwise.

[Why am I even documenting? Seems ironic if not an anachronism - surely old mate could summarise the key developments and priorities for the next session if it were allowed to eavesdrop?  Its also hard to document when the discussion is about unfamiliar ideas, as opposed to people developing code, which can be parsed by 3/4 brain left over from documenting activity]

Agents will be instructed to always execute changes via a commit to a new branch and a PR.  It's doing that, pushed and created the PR for our review.

We are now going to look at the Readme and -- gasp -- edit it ourselves. With August's hands.  Discussion and exploration ensues about where to best work on the Readme, oh, based on the idea that we would like to read and comment on the version in the PR to have CC address those comments, rather than make the edits ourselves. Expel that air we gasped in earlier, we will continue to have agents doing the work.

We are using the review mode to add comments and guidance. Allows in-line comments that can be tied to conditional acceptance, etc. However, if CC commits and creates a PR in your name, then YOU can't be the person to review the PR (possibly depending on repo level settings).   NG has gone in and made the change request from his account, and then that appears in the `conversation` tab of the PR. 

CC can then read those instructions and offered to be turned on so that it could read and react to changes requested to PR by reviewers. The range of actions it can run on juan's behalf are [here](https://code.claude.com/docs/en/github-actions) 

We now add a comment to the PR review suggesting that it should always keep the Readme up-to-date with proposed changes to code base. If changes are warranted then they should be included in the PR for review.

When we tackle issue #13 we should test that agent complies with the rule on L19 of Readme.md.   August will make this a comment in the review too.

T-5 minutes - August let's CC loose on the new comments on the PR to make the Readme the single source of instruction for agents and CC.  

Merging

## Next time
Complete discussion about reviewing code that Claude / an agent writes. Today we were editing rules and text, but sometimes eyeballing the text or code is not enough so what about when you need to see the outputs that the changed code generates before accepting the PR.  So what might be sensible options for different types / scales of change.


# 20261203

Driving: Kate
Documenting: Yuval
Present: AH, SW, NG, DD

Reviewed last time's work: peer-reviewing edited code on GitHub (by the AI). Discussion mostly continued about how to approach and best practices for developing code with AI agents.

Is it worth code-reviewing on GitHub or locally and then doing a new push? There are different approaches within the team. Nick only wants to check at the very end (i.e. at the PR) rather than at every commit. Also discussed the right amounts of documentation.

Addressing issue #13 (moving away from qmd). Initially asked Claude to plan how it would move away from qmd. Team read through plan and agreed it looks good enough, had some minor comments (different colour palette, admin folder for roster assignment, and keep the qmd as a short archived report), in one pull request. We reviewed it's actions on the first step and then let it go ahead and implement the other 6. 

Useful tips: /rc to remote control the session from the Claude app or phone, /btw to ask side question while Claude is working.

Claude made some nice changes so we asked it to draft a PR, which Kate quickly skimmed before committing and pushing the PR (https://github.com/idem-lab/idem_mech_hack/pull/15). 

Saras then opened the PR so we can review it together. Nick pulled the code to make sure it can run - it ran and all tests passed. Same for Kate.

Saras created a new issue to set up continuous integration (issue #16). Adjusted roster to allow for John's paternity leave.

## Next time
Review the PR together to make sure we're happy with it and can merge it. When we get towards the end of this 8-week block (end of Feb) we can review and decide what we want to do in the next block.
