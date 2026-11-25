# PRODUCT BACKLOG AND PRODUCT ROADMAP
## 1. The product backlog
The **product backlog** is an ordered list of everything that needs to be done to build and improve the product. The item at the top has the highest priority and will be built first. The item at the bottom has the lowest priority and might never be built. Important things to note are:
- it is the only source of requirements for the team, functional and non functional. if something is not in the backlog, the team does not work on it. 
- it is transparent. everybody who is interested can read it, and it is kept tidy.
- it is never finished. it grows and changes as long as the product lives, because users, the market and the team learn all the time. 

### What is in a backlog?
The items in a backlog are called **product backlog items** (**PBIs**). A PBI is anything that has to be done for the product. The most common form is the user story, but a backlog can also contain:
1) **User stories** - a short description of something a user wants, with the reason.

2) **Features** - a larger capability of the product, such as "search by course"

3) **Technical tasks** - work that users never see but the product needs, such as setting up the database or hosting

4) **Knowledge gathering** - a short, time limited investigation to learn something before deciding, for example trying a map service

5) **Design improvement** - a change of the interface or the structure that makes the product easier to use or to maintain 

6) **Change** - a change to something that was built earlier, because the users or the market asked for it

7) **Defect** - a bug, the product does not behave the way it should

### A good backlog: DEEP
A backlog is not a dump for ideas. The letters **DEEP** descrive a backlog that is easy to work with.

**D (detailed appropriately)** - the top items are small and clear, the lower items might be large and vague. 

**E (estimated)** - items have a size estimate, the top items are estimated carefully, the lower ones roughly

**E (emergent)** - the backlog changes, new items appear, old ones are changed or removed

**P (prioritised)** - the order shows what matters the most, the backlog is not a list with equal items. 

### Who owns the backlog
The **product owner** does. He diecides which items are in it and in which order, and answers for its content. This is the most important tool of the role. But the product owner does not work alone (there are stakeholders involved, and the whole dev team). So the whole team contributes but only one person decides. 

## 2. User stories
Most common backlog item. Describes something the system should do from a user POV in one or 2 sentences. A story is not a full spec. It is a reminder and a starting point for a convo between the product owner and the team. It says **who** wants something, **what** they want and **why**. 

`As a student who sells books, I want to mark it as reserved so that nobody else asks me for it.`

### Card, conversation and confirmation
A story is made of 3 parts, aka the 3 Cs. 

**Card** - the short text, deliberately small so that it can be written on a card and moved around the board.

**Conversation** - the product owner and the team talk about the story: what shoudl happen, in which cases and what is out of the question. this is more important than the text, which is why stories are not detailed in advance. 

**Confirmation** - the acceptance criteria. the conditions that tell everybody that the story is done and works as intended. 

### Acceptance criteria
Answers one question: how do we know that this story works? Written together with the product owner, short, and each one can be checked with yes or no. 

Examples:
- a seller cna mark one of their own listings as served
- the seller can cancel the reservation at any time

### A story needs a picture sometimes
Words are not enough. For a story about a screen, a simple **wireframe** helps. It can even be hand drawn. Or a sketch. It is there just to make sure everyone is on the same page. 

### Invest: is it a good story?
A good story has 6 properties, remembered as INVEST. When the teams works iwth the backlog, a story that fails one of them is usually changed or split. 

I (independent) - can it be built and delivered without waiting another story. 

N (negotiable) - is it a starting point for a talk, not a fixed contract. 

V (valuable) - does a user or the business gain something from it. 

E (estimate) - does the team know enough to estimate it. 

S (small) - can it be finished in one spring with others. 

T (testable) - are there criteria that show how it works. 

### Non functional requirements
Describes how well the product must work: how fast, how available, how safe, how easy to use. Here are some of the metrics:

**Performance and response time** - how fast the system answers and undre which load 

**Scalability** - whether it can serve many more users by using more servres or stronger ones

**Availability and reliability** - how much of time it works and how rarely it fails

**Usability and accesibility** - how easy it is for use and for ppl w disabilities also

**Compatibility and portability** - which devices, browsers and systems work w it

**Maintainability** - how easy it is to change it and repair

**Constraints** - limits such as memory, bandwidth, budget or the law

### Themes, epics and stories