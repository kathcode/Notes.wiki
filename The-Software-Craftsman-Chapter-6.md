## Working Software

> Companies and developers need to understand that regularly taking the time to sharpen their saw is not a waste of time. In fact, it is the best way to save time and to keep moving fast.

> Good and clean code is not enough to guarantee the success of a project.

> Many organizations see software development as a production line where the workers (developers) are viewed as lesser skilled than their “highly qualified” and well-paid managers. Very rarely will companies like that be able to attract or retain good software developers, leaving their entire business in the hands of mediocre professionals.

> The chapter is about why working software is not enough and the invisible impacts of bad software.

### WORKING SOFTWARE IS NOT ENOUGH
> In the Agile Manifesto, we have working software over comprehensive documentation. There are also two principles that mention working software:
> * Deliver working software frequently, from a couple of weeks to a couple of months, with a preference to the shorter timescale.
> * Working software is the primary measure of progress.
> This is absolutely great and we all agree with these principles. The problem here is that over the years, the idea of working software moved away from high-quality working software, and many Agile projects are producing code that is way below the standards expected from a real Agile project.

The working software all the applications legacy, without testing cases, an applications that is very confused and take more time to add a new feature.

With the news methodologies the software development is losing quality by doing things faster.

### LOOKING AFTER OUR GARDEN
> Code is organic, not mechanical. Like a garden, code needs constant maintenance.

> The garden will always look great but if we neglect it, even for a short period of time, it will require much more effort to make it look good again.

> The longer we neglect it, the harder we will need to work to bring it to a state we can enjoy again.

### THE INVISIBLE THREAT

> When starting a new project, everything is great. Testers are happy because everything they need to test is new, they don’t need to worry about regression tests. Managers can see new features delivered at a fast rate. However, the team is composed of average developers, selected by matching a set of keywords against their CVs. Is structured and treated like a production line. **As time goes by, things become messier**, bugs start to appear (some with no apparent explanation), and features start taking longer and longer to be developed and tested.

> Over time, as more bad code is added to the application, another feature, roughly the same size X, will take much longer to be implemented than it used to take at the beginning of the project.

#### Hostage of Your Own Software
> When the code base gets into the situation where changes or additional features take too long to be implemented and developers are scared to touch the existing code, action must be taken immediately.

> In order to increase business agility and have a good return on investment, keeping code quality high is paramount.

> Sometimes developers expose the problem to project managers, but the request to have some time to refactor the code is often ignored by managers for various reasons, including their lack of understanding of the impacts of bad code, and the developers’ inability to explain it. It is worth noting that when developers get to a point where they need to ask for some formal time to do refactoring, this means that for one reason or another, they neglected the code at some point in the past.

#### Hire Craftsmen, Not Average Developers

> With the amount of literature, tools, techniques, methodologies, and the infinite amount of information available on the web, it is just unacceptable to have a team of developers that can let the code rot.

> Having an empowered team of craftsmen can be the difference between success and failure of any software project.

> Our industry is finally learning that quality code may not guarantee the success of a project, but it can definitely be the main cause of its failure.

### THE WRONG NOTION OF TIME
> Why are Agile projects failing? Why do we still have the same old problems?

> Adding items to a technical debt backlog is a way that developers have to justify the bad code they’ve written without ever feeling guilty about it.

#### We Want to Do the Right Thing
> We don’t write bad code on purpose but we are constantly trying to find ways to justify it.

> We always think we are under pressure. However, even then, we think we always have to rush to deliver the tasks we committed to. We think we never have the time to do things right.

> We feel that meeting a promised deadline with a potentially buggy solution is better than being honest and transparent, and delivering a stable solution a few days later.

#### We Don’t Have Time but Apparently Someone Else Does

> Every bug found is an indication of something that we haven’t done properly. Some bugs are related to bad requirements, but even then we should have done something about that;

> Is important to have debugging skills, we should be unpleasantly surprised whenever we need to resort to that, and when it occurs, we need to immediately address it, writing tests and refactoring our code so we never need to do that again.

#### The Unit Test Task Card
>  I have seen many developers creating a “unit test” task card. The reason was that they wanted to assign formal time to it. No, we should never do that. Ever. First, because unit tests are how we go about writing our code and not a separate task. We cannot say that a coding task is done if it is not tested.

> From a product owner’s perspective, as long as the software works, it doesn’t really matter what developers do to make it work.

> What is easy or clear for one developer may not be so easy or clear for other developers on the team, and as the system grows, everyone will pay the price of these small selfish decisions.

#### Using Time Wisely

> We can always quantify how much time we are spending in repetitive tasks and show our clients how much it is costing them. Before implementing any new feature or task, we should spend some time preparing the system to accept the changes in a nice way, so we can just slide a new feature in, with no friction.

### LEGACY CODE (Código heredado)
> Working on green-field projects is great, mainly with an experienced and disciplined team using TDD from day one. Progress is made quickly and naturally. However, if we are working with code written by people who are long gone, with no tests and with no documentation, we go mental. We notice we are going crazy by the number of WTFs we say during the day. 
> The difference between projects in different companies is normally just the size of the mess they are in.

#### A Change in Attitude

> Moaning, complaining, and cursing won’t make my life easier or better. If we want things to be better, we need to do something about it.

> When looking at legacy code, instead of moaning and getting frustrated, we should try to understand it and make it better.

> if we just focus on small parts of it, one at a time, and start improving them (writing tests, extracting methods and classes, renaming variables, etc.), gradually things become much easier and enjoyable.

> Another interesting thing about legacy code is that it forces us to think in a different way.

> We have two options here. We can either see all the challenges of working with legacy code as a pain in the neck or we can see them as very interesting problems to solve. I personally prefer the latter. 

> It is easy to say that a piece of code is badly written. It is easy to complain or even laugh. **But the question is: are you good enough to make it better?**

#### Personal and Client Satisfaction

> At the end of the day, it does not matter if we are working on a green- or brown-field project. It’s our attitude toward our job that will make it more or less enjoyable.