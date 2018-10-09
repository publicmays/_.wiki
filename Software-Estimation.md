McConnell, Steve. Software Estimation: Demystifying the Black Art. Microsoft Press, 2006.

### Chapter 1
* Distinguish between estimates, targets, & commitments
* When you're asked to provide an estimate, determine whether you're supposed to be estimating or figuring out how to hit a target
* When you see a single-point "estimate", ask whether the number is an estimate or whether it's really a target
* When you see a single-point estimate, that number's probability is not 100%. Ask what the probability of that number is

### Chapter 2
* Don't provide "percentage confident" estimates (esp 90% confident) unless you have a quantitatively derived basis for doing so
* Avoid using artificially narrow ranges. Be sure the ranges you use in your estimates don't misrepresent your confidence in your estimates
* If you are feeling pressure to make your ranges narrower, verify that the pressure is actually coming from an external source and not from yourself

### Chapter 3
* Don't intentionally underestimate. The penalty for underestimation is more severe than the penalty for overestimation. Address concerns about overestimation through planning and control, not by biasing your estimates
* Recognize a mismatch between a project's business target and a project's estimate for what it is: valuable risk information that the project might not be successful. Take corrective action early, when it can do some good
* Many businesses value predictability more than development time, cost, or flexibility. Be sure you understand what your business values the most

### Chapter 4
* Consider the effect of the Cone of Uncertainty on the accuracy of your estimate. Your estimate cannot have more accuracy than is possible at your project's current position within the Cone
* Don't assume that the Cone of Uncertainty will narrow itself. You must force the Cone to narrow by removing sources of variability from your project
* Account for the Cone of Uncertainty by using predefined uncertainty rangers in your estimates
* Account for the Cone of Uncertainty by having one person create the "how much" part of the estimate and a different person create the "how uncertain" part of the estimate
* Don't expect better estimation practices alone to provide more accurate estimates for chaotic projects. You can't accurately estimate an out-of-control process
* To deal with unstable requirements, consider project control strategies instead of or in addition to estimation strategies
* Include time in your estimates for stated requirements, implied requirements, and nonfunctional requirements--that is, _all_ requirements. Nothing can be built for free, and your estimates shouldn't imply that it can
* Include all necessary software-development activities in your estimates, not just coding and testing
* On projects that last longer than a few weeks, include allowances for overhead activities such as vacations, sick days, training days, and company meetings
* Don't reduce developer estimates--they're probably too optimistic already
* Avoid having "control knobs" on your estimates. While control knobs might give you a feeling of better accuracy, they usually introduce subjectivity and degrade actual accuracy
* Don't give off-the-cuff estimates (without preparation). Even a 15-minute estimate will be more accurate 
* Match the number of significant digits in your estimate (its precision) to your estimate's accuracy

### Chapter 5
* Invest an appropriate amount of effort assessing the size of the software that will be built. The size of the software is the single most significant contributor to project effort and schedule
* Don't assume that effort scales up linearly as project size does. Effort scales up exponentially
* Use software estimation tools to compute the impact of diseconomies (an economic disadvantage) of scale
* If you've completed previous projects that are about the same size as the project you're estimating--defined as being within a factor of 3 from the largest to smallest--you can safely use a ratio-based estimating approach, such as lines of code per staff month, to estimate your new project
* Factor the kind of software you develop into your estimate. The kind of software you're developing is the second-most significant contributor to project effort and schedule

### Chapter 6
* When choosing estimation techniques, consider what you want to estimate, the size of the project, the development stage, the project's development style, and what accuracy you need

### Chapter 7
* _Count_ if all possible. _Compute_ when you can't count. Use _judgement_ alone only as a last resort
* Look for something you can count that is a meaningful measure of the scope of work in your environment
* Collect historical data that allows you to compute an estimate from a count
* Don't discount the power of simple, coarse estimation models such as average effort per defect, average effort per Web page, average effort per story, and average effort per use case
* Avoid using expert judgment to tweak an estimate that has been derived through computation. Such "expert judgment" usually degrades the estimate's accuracy

### Chapter 8
* Use historical data as the basis for your productivity assumptions. Unlike mutual fund disclosures, your organization's past performance really is your best indicator of future performance
* Use historical data to help avoid politically charged estimation discussions arising from assumptions like "My team is below average"
* In collecting historical data to use for estimation, start small, be sure you understand what you're collecting, and collect the data consistently
* Collect a project's historical data _as soon as possible_ after the end of the project
* As a project is underway, collect historical data on a periodic basis so that you can build data-based profile of how your projects run
* Use data from your current project (project data) to create highly accurate estimates for the remainder of the project
* If you don't currently have historical data, being collecting it as soon as possible

### Chapter 9
* To create the task-level estimates, have the people who will actually do the work create the estimates
* Create both Best Case and Worst Case estimates to stimulate thinking about the full range of possible outcomes
* Use an estimation checklist to improve your individual estimates. Develop and maintain your own personal checklist to improve your estimation accuracy
* Compare actual performance to estimated performance so that you can improve your individual estimates over time

### Chapter 10
* Decompose large estimates into small pieces so that you can take advantage of the Law of Large Numbers: the errors on the high side and the errors on the low side cancel each other out to some degree
* Use generic software-project work breakdown structure (WBS) to avoid omitting common activities
* Use simple standard deviation formula to compute meaningful aggregate Best Case and Worst Case estimates for estimates containing 10 tasks or fewer
* Use complex standard deviation formula to compute meaningful aggregate Best Case and Worst Case estimates when you have about 10 tasks or more
* Don't divide the range from best case to worst case by 6 to obtain standard deviations for individual task estimates. Choose a divisor based on the accuracy of your estimation ranges
* Focus on making your Expected Case estimates accurate. If the individual estimates are accurate, aggregation will not create problems. If the individual estimates are not accurate, aggregation will be problematic until you find a way to make them accurate

### Chapter 11
* Estimate new projects by comparing them to similar past projects, preferably decomposing the estimate into at least five pieces
* Do not address estimation uncertainty by biasing the estimate. Address uncertainty by expressing the estimate in uncertain terms

### Chapter 12
* Use [fuzzy logic](#fuzzy-logic) to estimate program size in lines of code
* Consider using standard components as a low effort-technique to estimate size in a project's early stages
* Use story points to obtain an early estimate of an iterative project's effort and schedule that is based on data from the same project
* Exercise caution when calculating estimates that use numeric ratings scales. Be sure that the numeric categories in the scale actually work like numbers, not like verbal categories such as small, medium, and large
* Use t-shirt sizing to help nontechnical stakeholders rule features in or out while the project is in the wide part of the Cone of Uncertainty
* Use proxy-based techniques to estimate test cases, defects, pages of user documentation, and other quantities that are difficult to estimate directly
* Count whatever is easiest to count and provides the most accuracy in your environment, collect calibration data on that, and then use that data to create estimates that are well-suited to your environment

### Chapter 13
* Use group reviews to improve estimation accuracy
* Use Wideband Delphi for early-in-the-project estimates, for unfamiliar systems, and when several diverse disciplines will be involved in the project itself

### Chapter 14
* Use an estimation software tool to sanity-check estimates created by manual methods. Larger projects should rely more heavily on commercial estimation software
* Don't treat the output of a software estimation tool as a divine revelation. Sanity-check estimation tool outputs just as you would other estimates

### Chapter 15
* Use multiple estimation techniques, and look for convergence or spread among the results
* If different estimation techniques produce different results, try to find the factors that are making the results different. Continue reestimating until the different techniques produce results that converge to within about 5%
* If multiple estimates agree and the business target disagrees, trust the estimates

### Chapter 16
* Don't debate the output of an estimate. Take the output as a given. Change the output only by changing the inputs and recomputing
* Focus on estimating size first. Then compute effort, schedule, cost, and features from the size estimate
* Reestimate
* Change from less accurate to more accurate estimation approaches as you work your way through a project
* When you are ready to hand out specific development task assignments, switch to bottom-up estimation
* When you reestimate in response to a missed deadline, base the new estimate on the project's actual progress, not on the project's planned progress
* Present your estimates in a way that allows you to tighten up your estimates as you move further into the project
* Communicate your plan to reestimate to other project stakeholders _in advance_

### Chapter 17
* Develop a Standardized Estimation Procedure at the organizational level; use it at the project level
* Coordinate your Standard Estimation Procedure with your SDLC
* Review your projects' estimates and estimation process so that you can improve the accurac of your estimates and minimize the effort required to create them

### Chapter 18
* Use lines of code to estimate size, but remember both the general limitations of simple measures and the specific hazards of the LOC measure in
* Count function points to obtain an accurate early-in-the-project size estimate
* Use the Dutch Method of counting function points to attain a low-cost ballpark estimate early in the project
* Use GUI elements to obtain a low-effort ballpark estimate in the wide part of the Cone of Uncertainty
* With better estimation methods, the size estimate becomes the foundation of all other estimates. The size of the system you're building is the single largest cost driver. Use multiple size-estimation techniques to make your size estimate accurate

### Chapter 19
* Use software tools based on the science of estimation to most accurately compute effort estimates from your size estimates
* Use industry-average effort graphs to obtain rough effort estimates in the wide part of the Cone of Uncertainty. For larger projects, remember that more powerful estimation techniques are easily cost-justified
* Use the International Software Benchmarking Standards Group (ISBSG) method to compute a rough estimate. Combine it with other methods, and look for convergence or spread among the different estimates
* Not all estimation methods are equal. When looking for convergence or spread among estimates, give more weight to the techniques that tend to produce the most accurate results

### Chapter 20
* Use the Basic Schedule Equation to estimate schedule early in medium-to-large projects
* Use the Informal Comparison to Past Projects formula to estimate schedule early in a small-to-large project
* Use Jones' First-Order Estimation Practice to produce a low-accuracy (but very low-effort) schedule estimate early in a project
* Do not shorten a schedule estimate without increasing the effort estimate
* Do not shorten a nominal schedule more than 25%. In other words, keep your estimates out of the Impossible Zone
* Reduce costs by lengthening the schedule and conducting the project with a smaller team
* For medium-sized business-systems projects (35,000 to 100,000 lines of code) avoid increasing the team size beyond 7 people
* Use schedule estimation to ensure your plans are plausible. Use detailed planning to produce the final schedule
* Remove the results of overly generic estimation techniques from your data set before you look for convergence or spread among your estimates

### Chapter 21
* When allocating project effort across different activities, consider project size, project type, and the kinds of effort contained in the calibration data used to create your initial rolled-up estimate
* Consider your project's size, type, and development approach in allocating schedule to different activities
* Use industry-average data or your historical data to estimate the number of defects your project will produce
* Use defect-removal-rate data to estimate the number of defects that your quality assurance practices will remove from your software before it is released
* Use your project's total Risk Exposure (RE) as the starting point for buffer planning. Review the details of your project's specific risks to understand whether you ultimately plan for a buffer that's larger or smaller than the total RE
* Planning and estimation are related, and planning is a much bigger topic than can be addressed in one chapter in a book that focuses on software estimation. Read the literature on planning

### Chapter 22
* Document and communicate the assumptions embedded in your estimate
* Be sure you understand whether you're presenting uncertainty in an estimate or uncertainty that affects your ability to meet a commitment
* Don't present project outcomes to other project stakeholders that are only remotely possible
* Consider graphic presentation of your estimate as an alternative to text presentation
* Use an estimate presentation style that reinforces the message you want to communicate about your estimate's accuracy
* Don't try to express a commitment as a range. A commitment needs to be specific

### Chapter 23
* Understand that executives are assertive by nature and by job description, and plan your estimation discussions accordingly
* Be aware of external influences on the target. Communicate that you understand the business requirements and their importance
* You can negotiate the commitment, but don't negotiate the estimate
* Educate nontechnical stakeholders about effective software estimation practices
* Treat estimation discussions as problem solving, not negotiation. Recognize that all project stakeholders are on the same side of the table. Everyone wins, or everyone loses
* Attack the problem, not the people
* Generate as many planning options as you can to support your organization's goals
* As you foster an atmosphere of collaborative problem solving, don't make any commitments based on the off-the-cuff estimates
* Resolve discussion deadlocks by returning to the question of, "What will be best for our organization?"


###### Fuzzy Logic
* Fuzzy logic includes 0 and 1 as extreme cases of truth (or "the state of matters" or "fact") but also includes the various states of truth in between so that, for example, the result of a comparison between two things could be not "tall" or "short" but ".38 of tallness."