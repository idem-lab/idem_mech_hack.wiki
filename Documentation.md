Welcome to the idem_mech_hack wiki!

# 2026-06-04
- opened repo
- added team
- added r proj
- added wiki
- such success
- initial scripts for population

Next week:
- resolve branch / merge conflicts that prevent upload of qmd scripts
- make function work sensible and begin simulation adventures.

meeting notes from Tash (special guest appearance as documenter)


GR created a repo (idem_mech_hack) 
John and Yuval added to the IDEM Git  
All IDEM added to repo  
Created a wiki for documentation  
Associate R project to the repo  
August writing random assignment code for driver/documentor roster 
Nick writing wiki page with objectives  
Rest of IDEM and group can edit  
Helpful code tldr touch and it will give a bunch of examples  
Put list in wiki (done) 
Plan of action: 
Focusing on simulation aspect first  
Simulate for individuals e.g. transmission  
Coding to finish 5mins before end of meeting slot 
Final 5mins for planning next sessions activities  
Every instance of AI use to be recorded in Github issue (whether it work/how well it worked etc) 


# 2026-06-18

Chitra driving screenshare, August documentation

- resolved pull/push/merge issue with `rebase = TRUE`
- review the infection function 
- renamed function argument `index` to `individual_index` for clarification
- no second-generation infection within one discrete time-step (assuming that the time-step is small enough that discrete implementation is approximating the continuous process sufficiently)
- write a for loop to iterate the infection function over individuals
- added `previous_infection` state in a for-loop to iterate over all individuals such that the state doesn't get updated per individual, only per time-step
- tested the for-loop with arbitrarily higher infection prob to test behaviour - it works as intended
- build a population state matrix of individual by time-step
- iterate over time and individual in the double for-loop
> Nick's suggestion
```
for (t in 1:n_times) {
  previous_population_states <- population_states
  for(i in individual_index) {
    population_states[i] <- infection_function(i, 0.6, 2, previous_population_states)
  }
}
```
- side discussion about pre-initialising contact pattern at each time-step, as opposed to taking random draws of contact inside the function. Aim to implement this as an individual by individual contact matrix
- informally tested the loop implementation and found it sensible
- task for future: how to check if the simulation outcomes are physically consistent with the dynamical system
- begin to build formal tests
> Sara's suggestion
```
test_that("Infection function returns TRUE for infected individual", {
  index <- 1
  p_infection <- 0.1
  n_contacts <- 2
  population_states <- c(TRUE, rep(FALSE, 9))
  test_infected <- infection_function(
    index,
    p_infection,
    n_contacts,
    population_states
  )
  expect_true(test_infected)
})
```
round of applause for Chitra's expert driving skills!

# 2026-07-02

Driver: Kate 
Documenter: Yuval

- Made variables not be hard coded in the function line (line 77, infection_variables)
- Renamed population_states -> infection_status, and population_over_time -> infection_status_over_time (closing issue #2)
- Want to resolve the contacts being asymmetric at the moment - discussed different options for creating contact networks and how to use them
- Currently creating a list of contacts and second contacts based on desired number of total connections (edges) and discard any self-loops (i.e. contacts contacting themselves) - so currently maximum number of total edges (connections) in the whole network is <= n_contact_events. We use a logical vector (keep) to do this.
- Note that currently we are assuming there can be multiple contacts at the same timestep between two individuals (e.g. i can meet j twice, which would impact the probability of transmission between them). We want to adjust this later.
- Working on updating the infection_function to read the individual's contacts during the timestep and use this to update the infection status, but first we list each individual's contacts using a for loop over each individual_indices. Then we list the infectious_contacts of the individual's total contacts
 

Assumptions made / things to fix:
- Multiple contacts by the same two people per day are excluded currently, but note this means that we have an upper bound of n_contact_events and it is likely to be lower - we may want to fix this so that we get exactly n_contact_events per timesetep
- Potentially introduce a different kind of contact network
- Recreate the contact pairs at every timestep

Next time: first thing is to check that infection_function() works as intended.

Well done Kate!!

# 2026-07-16

Driver: August 
Documenter: Kate

- Discussion as to why we are working inside one giant quarto document; suggest we eventually move functions into own scripts etc
- checked that last week works; yes it does but it uses the same contact pairs object for each timestep and we want it to be recreated each timestep instead
- made function (simulate contact pairs) to do that and for loop over this for each time step. Note that this produces a ragged array (different number of contact pairs) so is currently stored in a list. This is now working. 
- made parameter list at the top of the document to be called in each function; went through and changed parameter calls throughout script and moved several things to the top (e.g. n_time_steps, probability of infection) so that its all nice and accessible
- deleted old method of generating contact pairs
- ongoing discussion on how to test (i.e. see if the simulation is doing what we think it is); noting that there is no analytical solution so its difficult to make a test for a vibe check
- Nick prompted Claude to look at the code we have so far and write some mathematical notation of what we have done. Nick pushed on a separate branch. Turns out Nick didn't pull and used the old code; attempt 2 with updated code; consensus is that it has done a pretty good job with the notation however in the infection_function it appears to have the notation indexing on individual and not contact event (should be based on contact event as there can be multiple contacts between individuals per time step); Nick prompted Claude to update the notation; turns out Claude was right and on L118 we exclude these multiple events but also on L120 the indexing removes the multiple events so there is some redundancy; removed unique call on L118 in favour of keeping L120 and not updating the maths. Wow Claude really showed us. 
- Current status of model: SI with somewhat dodgy contact matrices

Next steps: 
- add third compartment(s) for recovered/dead (and associated probabilities)
- add more detail to transmission dynamics (i.e to take advantage of the agent based model). Could add some kind of waning immunity or fixed period for infection (i.e. something that is specific to an agent based model, so not just leaving rates for compartments etc). Individual immunity dynamics or symptom thresholds. Option for within-host infection level model to represent this.
- asymptomaticness? Presymptomatic infectivity? 

Nice driving August!

# 2026-07-30
Driving seat: N Golding I
Documentation seat: G. Edward Ryan Snr.

Musical documentation chairs: G becomes D, D becomes N, N becomes G.

Plan for day:
Discussion?
Infection status: add 3rd compartment - recovery or death? Recovery. Or back to susceptible?
Plan: make susceptible again first, then consider recovery.

Begin: Per-timestep probability of leaving infection status.
 - Implies exponential distribution.
 - Can only recover if infected.
 - `recovery_function` written to take in index, prob of recovery, and vector of infection statuses and return the infection status of indexed individual
- discussion of order of of infection, recovery operations.
- implemented SIS model. 
- Note: timestep duration undefined while prob of recovery and infection depend on timestep size. To address this, timestep defined as `dt`, while units defined on contacts, infection, and recovery rates. Need to edit into functions rate-based approach applied to discrete timestep model.

Plan for next time: Dynamic process governing recovery / infection model or whatever we like!


Great driving N!


# 2026-08-13

* Driving this review session is August Hao, after Kate narrowly averted a desertion.
* Documentation seat is David H Duncan

Plan for the day: 30 mins of review and recap

- Since YB had missed two sessions AH started by reviewing our last two sessions worth of commits.
- Last session we introduced a Recovery state, or perhaps it could be called a process to get back to S, since there is nothing stopping a person becoming reinfected immediately.
- The further development of recovering state R will necessitate more restructuring ([#3](https://github.com/idem-lab/idem_mech_hack/issues/3)), and to take advantage of the agent-based model framework, we can allow for individual level variation, historical infections, etc that may influence transitions into and out of states (([#4](https://github.com/idem-lab/idem_mech_hack/issues/4)).
- Today we will review where we are up to and make some new issues in gh (weaving these in above and below as necessary). 
- Since August is driving that in lieu of coding that you might wonder what the point of me documenting the session is.
- We noted points of convergence and divergence between ABM and population SIR type models as a function of the amount of detail we include (as in, our current model would produce results the same as SIS), and once we add detail, under certain parameterisations, over long enough time runs, the results from an ABM should approximate those of an SIR equivalently specified wrt population level details.
- Noting the evolution of the code, adding an issue ([#5](https://github.com/idem-lab/idem_mech_hack/issues/5)) to reorganise the code, perhaps with a script subfolder, possibly separating functions into scripts.  

Thanks August for volunteering to lead the review sesh.


# 2026-08-27

* Driving this review session is John Ohiolei.
* Documentation seat is August Hao

Plan for the day: go through issues by order of issue # (last week we only made new issues but no changes to documentation otherwise)

- we picked issue #3 to do, which is to refactor the state storage matrix into another structure that can accommodate more than two states
- turn the state logical matrix into a duo of objects below - this we discussed extensively
- split the object that tracks individual through time and the only-current-state individual summary to simulate the next step - this is cross-documented in issue #3
- we review John's vector IBM code for inspiration
- listed logger functions to log specific outputs at each sim-time?
- we pivot to thinking about info-storage efficiency in John's model (meta-pop, life death processes and potentially inf pop), to scope what is transferrable to our ABM (no life death, no meta-pop)
- we want dataframe with column of infectious status and rows as individuals
- for a pop-level logger: log number of new infections, fraction of contacts that result in infections (realised infection rates)
- we implement these data storage changes first before adding another compartment as requested in issue #3
- John to have a first pass at the code changes
- infection and recovery functions need not be changed
- add a logger to the existing dynamics loop
- create logger data frame before initiating the loop
- quickly tested that the new structure iterates with existing dynamics loop and the logger spits out prevalence logs
- prevalence logger works but missing initial prevalence
- fixed the above

# 2026-09-10

* Driving this review session is Yuval Berman.
* Documentation seat is Nick Golding

Plan for the day: working on issue #3: refactor to include more than two compartments

- Planned architecture:
  - Discussed ways of encoding the state with multiple logical vectors (infected, susceptibility, etc.)
  - Decided to instead use a categorical state variable, initially "S" and "I" for susceptible and infected
- Infection process edits
  - Discussed different control flow approaches in the infection process, and decided on minimal changes and interpretability over brevity.
  - Wrote an ad-hoc inline test to confirm behaviour  
- Recovery process edits
  - Refactored code to match the pattern in the infection function
  - Wrote an ad-hoc inline test to confirm behaviour
- Added issue #7 to create a formal test suite in the future
- Discussed how much to put in each commit
  - settled on the switch from logical to character vector in one, leaving the architecture for additional states to later ones
  - added a second commit to rename the state object to 'compartment for future clarity'
- Closed issue #3 (via a commit message keyword)
- Added issue #8 to add a recovered compartment to the model
- Decided to tackle issue #8 next to reach a (still markovian, compartmental) SIR model, before making it truly agent based (#4)

# 2026-09-24

* Driving this review session is Saras Windecker.
* Documentation seat is Kate Senior (taking over from Yuval as he has to leave midway through the meeting)

Apologies: John, Gerry, Dave. Absent without apology: Nick. Oh wait he appeared 15 minutes into the meeting  

- Started by throwing Saras into the deep end and orientating her in the codebase and exercise etc
- Exercise for the day is to add a recovered compartment (just recovered for now, will add deaths in later, baby steps)
  - Discussion around how to record individuals in the recovered compartment; decided to add this as an additional column in the logger (recovered = proportion of individuals in recovered compartment at each time step)
  - Discussion around why we have to calculate currently_infected to get prevalence; because it all happens in parallel (e.g. we take status of current compartment at start of timestep, then run infection and recovery functions in parallel) and then we have to reconcile it with this step. Needed to implement the same thing for currently_recovered in order to get recovered proportion in the logger. This will depend on the model we choose (i.e. SIR vs SIRS). 
  - Implemented an SIR model to test the implementation of the recovered compartment
  - Nick flagged that there is some fragility in our current code on lines 234-237 (calculation of which compartment an individual is in); it is technically possible for a single individual to be recorded as being in two states and the code doesn't flag it and won't error; however because of the logical statements above this shouldn't occur. We can get it working and then change the code format later so this isn't possible
  - Discussion around recovery function and how the infected_after_recoveries object works. The logic hurts our brains. We were returning S from the recovery function and then converting it later (a logical on whether they emerge recovered or not from this process); decided to change wording in recovery function so we are directly returning the state, which includes R. This should currently work but has some redundancies; we can fix later. 
  - Oh no, they are leaving the recovered compartment. We have a bug. We think we are reinfecting R people by accident; not explicit that only I can be infected. Changed if else on line 69-94. 
  - Yay it works

- next week: Continue working on issue #8. Implement an SIRS model for flexibility and in order to ensure we don't return to these logical statements again. Need to add recovered-susceptible probability (waning immunity) and downstream model changes

## 2026-10-15

* Driving this review session is Gerry Ryan.
* Documentation seat is Saras Windecker

Apologies: Nick, Dave, John.

- Add documentation to `simulate_contact_pairs()`:
    - to make column meaning in `contact_pairs_over_time` more clear
    - to add notes about acceptable bugs that may be reconsidered in the future
- Add recovered-susceptible pathway, terming it "reversion". new function called `reversion_function()` which at the moment matches the `recovery_function()` except for names. Keeping them as two separate functions despite the similarity is useful to allow for additional specialisation in the future. 
- ensure someone can't be reinfected if they are newly reverted -- write `previously_susceptible`, `newly_susceptible`, and `currently_susceptible` to ensure order happens in acceptable way 
- add logger for susceptible state so we can review it
- we finished edits and have a plot for review
- we have not robustly investigated the internals or interrogated the output. 

- start next time by interrogating the output of "susceptible". then close issue 8.


## 2026-10-29

* Driving: Dave
* Documentation: John

Nick suggested we think about what to do moving forward:
His suggestions: 
- focus on design decisions and architecture 
- Have a think about playing with Ai: for coding, review, inference, etc.

Other suggestions
- Nick suggested an integration or perturbation test and also suggested we play with it using Ai
- August made a suggestion regarding the logger and an issue was created by Yuval. See issue #10 

Activities:
- Nick revised/updated the roster for the next 8 weeks
- Reviewed Gerry's plot: to ensure that what we see aligns with our expectation e.g. that the number of individuals in the compartments do not change after transition, etc.
- created in line units checks with error messages to ensure that newly_infected ≤ previousy_susceptible, newly_recovered ≤ previously_infected, and newly_susceptible ≤ previously_recovered
- created and tracked recovered_after_recoveries 
- Closed issue 8
- updated the logger with "inf_inc"
- Played with some parameters (number of individuals, timestep, etc.,) to check the outcome


Next meeting
- Play around with Ai


# 20261105

This page is too long, see [Documentation Nouveaux](https://github.com/idem-lab/idem_mech_hack/wiki/Documentation-Nouveaux)
