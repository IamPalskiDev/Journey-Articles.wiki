![alt](https://iampalski.com/images/articles/coding-agents-human-ownership.png)


# AI Coding Agents Are Normal Now. Ownership Still Belongs to Us

![Multiple agent work streams converging on a single controlled review gate before deployment.](../assets/articles/coding-agents-human-ownership.png)

AI coding agents have crossed an important line. They are no longer an interesting autocomplete feature or something you try for an afternoon. They can inspect a repository, plan changes, edit multiple files, run tests, respond to failures and open a pull request while you work on something else.

That is useful. It is also a change to the operating model of software development.

GitHub reported in March 2026 that Copilot code review had processed more than 60 million reviews, with usage growing tenfold in less than a year. More than one in five code reviews on GitHub involved an agent. Those figures are from GitHub and relate to its own product, so they are not a neutral measure of the whole industry. They still show the direction of travel: agent-created and agent-reviewed changes are becoming ordinary platform activity.

The discussion has to move on from whether AI can write code. It can. The question is whether we can maintain responsibility, quality and operational understanding when code production becomes much cheaper.

My answer is yes, but only if we stop treating review as the ceremonial last step.

## The bottleneck has moved

For years, the expensive part of a change was often producing the code. A developer had to understand the problem, find the right part of the system, make the change, write tests and prepare it for review.

An agent can compress a lot of that mechanical work. One person can start several tasks in parallel and receive multiple proposed changes later. The amount of code arriving at the review stage can increase far faster than the number of experienced people available to understand it.

The bottleneck moves from typing to judgement.

That sounds obvious, but it changes team behaviour. If generating another pull request costs very little, teams can create more work than they can safely absorb. A clean diff and a green test run create a feeling of completion. Review becomes something to get through rather than the point where intent, architecture and risk are checked.

GitHub's own May 2026 guidance warned about this. It cited research suggesting agent-generated code can introduce more redundancy and technical debt while still making reviewers feel comfortable approving it. The dangerous failure mode is not necessarily ugly or obviously broken code. It is code that looks complete, passes the visible checks and quietly makes the system harder to operate.

## Passing tests is evidence, not proof

I like automated tests. They are one of the best tools we have. But a test suite proves only that the tested behaviour matched the assertions under the tested conditions.

An agent can write the implementation and the tests from the same interpretation of the requirement. If that interpretation is wrong, both may agree perfectly.

The missing checks are often outside the code:

- Does this match what the user actually needs?
- Does it fit the existing architecture?
- Will support teams understand the failure mode?
- Does it create a new operational dependency?
- Is logging useful without exposing sensitive data?
- Does the permission model still make sense?
- Can we roll it back safely?
- Who owns it after release?

Those questions depend on context. Some of that context is in documentation. Much of it lives in incident history, service relationships and the experience of people who have supported the system at 2 a.m.

An agent can help gather that evidence. It cannot be assumed to possess it.

## I treat an agent change like work from a very fast new starter

This is the mental model I find useful.

Imagine a technically capable person who has just joined the team. They can read quickly, produce a lot of code and follow written instructions. They do not yet know why a strange-looking workaround exists, which customer relies on an undocumented behaviour, or which tidy refactor caused an outage three years ago.

You would not reject all their work. You would give them clear boundaries, point them to the right documentation, ask for small changes and review carefully until they built context.

I would do the same with an agent.

The comparison is not perfect. A person learns responsibility and can challenge a bad objective in ways a model may not. The point is about review posture: speed and confidence are not substitutes for local knowledge.

## Small pull requests become more valuable, not less

Agents are capable of large changes, which makes it tempting to ask for an entire feature in one go. That can produce an impressive result and a terrible review experience.

A pull request should be small enough that a reviewer can build an accurate mental model of it. With agent-generated work, I would be even stricter:

1. One clear objective
2. A bounded set of files or components where possible
3. No unrelated formatting or refactoring
4. Tests separated from behavioural assumptions
5. A written explanation of trade-offs and unresolved questions
6. Evidence showing what was run and what was not

If the diff is too large to review properly, the fact that an agent produced it quickly does not make it safer. It only means we reached the review problem faster.

## The human author should review the agent first

When an agent opens a pull request on my behalf, I am still the author in the organisational sense.

I should inspect the diff before asking another person to review it. I should remove irrelevant changes, check the description, reproduce important tests and make sure the proposed solution reflects the request. Sending raw agent output straight to a colleague is just outsourcing my own quality check.

GitHub makes a similar point in its review guidance: the person opening the agent-generated pull request should review it before requesting review from others.

That matters for trust. A reviewer needs to know that a named person has looked at the work and is prepared to discuss it. "The agent did it" is not an ownership model.

## Review should be risk-based

Not every change deserves the same process.

A typo in internal documentation is different from a database migration. A test helper is different from authentication code. Teams will waste time if every agent change requires a committee, and they will create incidents if every green build is allowed to merge automatically.

I would classify proposed work by impact:

### Low risk

- Documentation corrections
- Isolated test improvements
- Mechanical changes with strong verification
- Non-production examples

These can move quickly with automated checks and a light human review.

### Medium risk

- Normal application logic
- Dependency updates
- User-facing changes
- New integrations using existing permissions

These need an accountable reviewer, relevant tests and a clear rollback path.

### High risk

- Authentication and authorisation
- Secrets and identity
- Infrastructure and network policy
- Data migrations
- Billing or financial logic
- Safety-critical behaviour
- Changes that widen agent permissions

These should require specialist review, stronger evidence, staged rollout and explicit approval. An agent may do much of the implementation, but it should not lower the control level.

## Agents should improve the evidence, not just the output

One of the best uses of a coding agent is not writing more code. It is preparing better evidence around a change.

I want an agent to tell me:

- Which files and services it inspected
- What assumptions it made
- What alternatives it considered
- Which tests it ran and their results
- Which tests it could not run
- What security-sensitive paths changed
- What operational metrics or logs are affected
- How to roll back the change
- What remains uncertain

That turns a pull request from a pile of code into a reviewable engineering proposal.

The agent can also help inspect adjacent code, search for similar patterns, identify duplicated logic and draft test cases. Used properly, it makes the reviewer better informed. Used poorly, it simply increases the queue.

## Documentation becomes part of the control system

Agents work best when the repository explains itself.

If build steps, architecture decisions, support constraints and security requirements live only in somebody's head, the agent will miss them. So will new people. Agent adoption exposes documentation gaps that already existed.

I would keep a small set of current instructions close to the code:

- How to build and test the project
- Which commands are safe to run
- Areas that require approval
- Coding and dependency standards
- Architecture boundaries
- Data handling rules
- Deployment and rollback procedures
- Known traps and historical decisions

The aim is not to write a novel for the model. It is to make important constraints explicit enough that both people and tools can find them.

## More output is not the same as more value

Teams need to be careful with metrics once agents enter the workflow.

Lines of code, number of pull requests and task completion counts can all rise while maintainability gets worse. A good agent may delete code, consolidate a workflow or prove that the requested feature is unnecessary. That can be more valuable than producing another component.

I would measure outcomes closer to the service:

- Lead time from idea to safe release
- Defect and rollback rates
- Review time and queue length
- Repeated incident types
- Time spent on maintenance
- User or operational impact
- How quickly another person can understand the change

If output rises but incidents, review pressure and duplicated code rise with it, the system is not more productive. It is only busier.

## My practical agent workflow

For a normal piece of work, I would use this loop:

1. **Define the outcome.** Explain what must change, what must stay the same and how success will be checked.
2. **Ask for investigation first.** Let the agent map the relevant code and propose a plan before editing.
3. **Set boundaries.** Limit permissions, network access, files and commands to what the task needs.
4. **Keep the change small.** Split the work if the plan crosses multiple concerns.
5. **Require evidence.** Tests, commands, assumptions, risks and remaining uncertainty belong in the hand-off.
6. **Review it myself.** Read the diff and reproduce the important checks.
7. **Use a second review where risk justifies it.** Human or automated, but independent of the original generation path.
8. **Deploy gradually.** Use feature flags, staging or limited rollout for meaningful changes.
9. **Watch production.** A merged pull request is the start of operational responsibility, not the end.

This is ordinary engineering discipline. Agents make it more important because they increase the amount of work a person can initiate.

## My takeaway

I am positive about coding agents. They remove repetitive work, make unfamiliar codebases easier to explore and give individuals the ability to attempt projects that would otherwise sit on a list.

But the useful unit is not code generated. It is a change understood, verified, released and supported.

AI can help write the change. It can help review the change. It can help document and test the change. The responsibility still needs a person who understands why the change exists and is prepared to own the result.

That is not a temporary limitation we will remove with a better model. It is how accountable systems should work.
