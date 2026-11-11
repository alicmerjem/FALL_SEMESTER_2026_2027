# PROJECT MANAGEMENT TOOLS
## Intro
When does each piece in a SPM start? Which pieces must wait for other? When do we show something to the client? 

PM tools help asnwer these questions. A tool is only  way to keep the plan visible and up to date. It does not manage the project for you. 

**Github projects** is a tool for example. 

## What tools do
A project needs 4 things that tools can support. Many products do several of them, but it helps to ask what job needs to be done first. 

1) **Planning** - what needs to be done, in which order and by whom, the result is a schedule
2) **Tracking** - seeing what is done, progress and late submissions, the result is a board of a progress chart
3) **Collaboration** - sharing files and conversations so the team can be on the same page 
4) **Reporting** - telling clients and sponsors where the project stands, in a short regular form

Do NOT start using a tool becuase it looks good. First write down what you need and figure out the logistics b4 assigning a complicated tool that nobody will use. 

## Planning
A schedule adds 3 things:
1) a start and a target date
2) the order in which pieces need to happen
3) a few milestones

### Dates and duration
The estimates show how many hours of work a package needs. 

Schedule needs duration. 

THESE ARE NOT THE SAME THINGS.

 A 20-hour package done by a person who works five hours per week for this course takes four weeks. 

### Dependencies
Work packages are not independent. A dependency means one piece cannot start until the other is done. The most common kind is **finish to start**. 

### Milestones
A milestone is a date with a visible result and no work of its own. 

### The gannt chart
Draws the schedule as horizontal bars on a time axis. The lenght of a bar is the duration. Left end is start, right end is end. Diamond is the milestone. 

### Critical path and slack
Critical path is the longest chain of dependent work packages from start to finish. If any piece is late, the whole project is late. 

Pieces that are not on the critical path ahve slack, which means they can slip by some time without moving the end. 

## Tracking and reporting
Simplest tracking tool is a board (todo, in progress, done). everyone can see it. 

Some useful rules include:
1) **Keep it current** - a board that is a week old is worse than not having a board at all, because people trust it.  
2) **Limit work in progress** - if everything is in progress, nothing is finished. start fewer things at once.  
3) **Report briefly** - one page for the client every week. what was done, what is next, what is at risk, what is needed. keep it simple. KISS.

## Choosing a tool 
There are many tools to pick from. Memories the method, not the product. List the needs of the project, score each candidate against them and look at the total. Be honest about what the team alr knows. 

## Github projects
Sits on top of the issues of your repos. Three ideas are enough to use it well. 

### Issues and fields
An issue is a short record of one piece of work. 

The board adds fields to every issue, such as WBS code, start, target, depends on. 

The issue always says what and who, the fields say when and in which order. 

### Writing dependencies
In the field depends on you write the numbers of the issues that must be finished first.

The rule is simple, the start date of an issue must not be before the target date of any issue it depends on. 

## Using tools well
- Move the card when the work changes, not later
- Limit the number of cards in progress
- Use the owners real hours per week
- Link only real dependencies
- Change the plan on the board and tell the team
- List needs first, chooose tools second

### When something is late
If something on a critical path changes, the end date moves unless you do something about it. Move work to toher people, remove part of a scope, accept a later date. 

If a peice with slack is late, check how much slack remains. In both cases change the dates on the board teh same day, so the plan stays true. 

