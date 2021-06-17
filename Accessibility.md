In this article, I will discuss the general idea of accessibility and its purpose, as well as the standardized guidelines that ensure web & mobile solutions are accessible.

# What is Accessibility?
Accessibility means designing web content so that all users regardless of physical, situational, or socio-economic restrictions can access and use the software successfully. This means the functional layer is working for the specific person. Without accessibility accommodations, individuals with blindness, deafness, or cognitive limitations may find it impossible to access and utilize web content. Accessibility ensures a broader audience and makes it easier to use for these people.

#  Web Content Accessibility Guidelines (WCAG)
Making web content accessible to all users across all user agents. While it is not possible to cover every situation for every person, the concept of accessibility has the goal of trying to maximize the number of users that can successfully interact with web content.
- **Perceivable.** Information and user interface components must be presentable to users in ways they can perceive.
- **Operable.** User interface components and navigation must be operable.
- **Understandable.** Information and the operation of the user interface must be understandable.
- **Robust.** Content must be robust enough that it can be interpreted by a wide variety of user agents, including assistive technologies.
> Four Principles compose the foundation of WCAG. Each individual principle then comprises several guidelines, 13 in all. These guidelines, in turn, are further divided into a total of 78 testable success criteria. Even more, some success criteria have multiple conditions that come into play. Finally, each success criterion is assigned A through AAA — lowest to highest — to identify the level of conformance.

# Lighthouse
Chrome gets more in depth with accessibility conformance with Lighthouse. Under the Categories heading, there is a checkbox for Accessibility that ensures the audit will look for accessibility issues on the currently focused page. Under the Device heading, you can choose between desktop and mobile to make sure the web pages you plan to review conform for both environments. When ready, click the Generate report button. Lighthouse will run through a series of tests to evaluate the accessibility of the page. Once complete, an Accessibility report will be generated.
