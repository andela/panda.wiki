We use Pivotal Tracker as our project management tool. Our workflow for Pivotal Tracker is as follows.

## Story Creation
The facilitator is responsible for the direction of the project and hence creation of most stories on Pivotal Tracker. Team members are encouraged to create their own stories to solve issues when they arise and are not present among current stories. It is crucial to fill all details of the story, but most importantly specify the tasks under the story.   

All stories should follow the **INVEST** model:   
  

***
**I**ndependent   - Can be released without dependencies.   
**N**egotiable   - Dev team can discuss and adapt it based on its value to the user.  
**V**aluable   - Adds value to the user.   
**E**stimatable   - Dev team can estimate its complexity both in resource and time.   
**S**mall   - small in size but still adds value to the user.   
**T**estable  - Contains acceptance criteria which is the basis for testing.   


### Feature Story
Feature stories should include the following

**Title**: The title should be short, descriptive, and include the specific user/persona. For example, the user/persona should either be the specific type of user (e.g., editor) or the persona name (e.g., Jill) rather than just “user.” This also works for users that are not people but systems (e.g., “Purchasing API”).

**Business case**: Who wants the functionality, why, and to what end? This is incorporated so that everyone on the team understands why the feature is being added. This is most likely from the product owner.

**Acceptance criteria**: This defines what you will walk through to make sure that the story is completed. Developers working on the story should also walk through the acceptance criteria before delivering.
The syntax is as follows: GIVEN [necessary context] WHEN [action] THEN [reaction].
Notes: Include additional information needed for the story, such as design notes (which might point out changes to mocks) or developer notes (which might provide insight that could help developers deliver the story).

**Resources**: Add mocks, wireframes, user flows, links, and other assets to help deliver the feature story.

**Labels**: This includes epics (larger overarching features), build #s, users, etc. These are used most effectively to help group the stories together.

Template for a feature story
![feature] (https://www.pivotaltracker.com/marketing_assets/blog/2016/03/feature-story-template-75436c1fb4923c3ab158a4e1d3c2268e13bd8b163fc4fd9fb7b5b36a46f453f3.jpg)


### Bug Story
Bugs will not be used to detail new features and functionality (e.g., “Price should be non-negative” or “Login button doesn’t work”). This is because bugs don't add any value to the user.
The other reason they do not have points is that bugs can be impossible to estimate and could take 30 seconds or 30 days to resolve.

Bugs should include the following

**Title**: This should be short and descriptive.   
**Description**: What is currently happening? What should be happening?   
**Instructions**: Outline the steps to reproduce it.   
**Resources**: Include screenshots and other assets to help explain/show the bug.   

Template for a feature story
![bug](https://www.pivotaltracker.com/marketing_assets/blog/2016/03/bug-template-c7c4521ac1671003dc3e2667304936d07e718e700b167f576240c4db6bde233a.jpg)

### Chore Story
Just like bugs stories chores are not estimated (i.e., pointed), as they do not contribute user value directly.
Chores should include the following

**Title**: This should be short and descriptive.   
**Description**: Why is it needed? Does it help the team go faster or is it a dependency that could cause        problems in the codebase if it’s not done?   
**Resources**: Including instructions, additional context, or other assets that help execute the chore. 

Template for a chore story
![chore](https://www.pivotaltracker.com/marketing_assets/blog/2016/03/0-OOjUazGYzekiGi6E-639237baa77fbddd3188fcfd09289c4bd0f37bf0edba33a69701e48c8d8a3c30.png)
 
***

## Story Ownership
The trainer is partially responsible for the assignment of stories on Pivotal Tracker. Team members are to take ownership of stories present in the backlog and icebox. 

## Steps
1. On the start of a story, navigate to the story and click the Start button.
1. Create a local feature branch using the naming scheme `feature/name-of-branch` and continue all work as pertains to the story here.
1. On committing changes, navigate to the current story you are working on, on Pivotal Tracker, copy the story id and commit using this scheme `[Fixes/Finishes/Delivers #story-id] commit message`.
1. As you progress through a story, check off tasks within the story that you complete.
1. Push your changes to GitHub.  
1. Finish/deliver the story on Pivotal Tracker.
1. Peer program with the trainer on the project before accepting the story. 
> > 