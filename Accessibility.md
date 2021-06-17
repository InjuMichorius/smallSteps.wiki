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

# Screenreaders
I decided to look into the default screenreader on my windows machine. To make the test valid I blindfolded myself and went through the manual. It was hard getting used to a very boring voice that tells me something I could see if I wanted to, but for research I'm prepared to do anything!

![Picture that shows the default screenreader manual. First step](https://github.com/InjuMichorius/NewSight/blob/master/public/img/documentatie/screenreaderManual.JPG)

I was actually suprised at how well the manual went through the explanation. The screenreader has a "screenreader button" which is either _CAPS LK_ or _INS_. Combining one of these keys with another key will give you certain commmands. For example, if you want to turn on the screenreader you can press **Windows** + **CTRL** + **Enter**. Microsoft has a whole page filled with commands like this:
https://dequeuniversity.com/screenreaders/narrator-keyboard-shortcuts#narrator-basics

![Picture that shows the default screenreader manual. Later step that says: "below you'll see one line"](https://github.com/InjuMichorius/NewSight/blob/master/public/img/documentatie/screenreaderManual2.JPG)

One thing that really annoyed me was this sentence (translated): "below you'll **see** one line". What do you mean see? I'm blind!

# Sources
- McCarty, D. (2021, 15 juni). Understanding Accessibility Guidelines for Web and Mobile Applications | Gavant Software. Medium. https://medium.com/gavant-software/understanding-accessibility-guidelines-for-web-and-mobile-applications-715def9bdb86
- Martinez, J. (2021, 15 juni). Listening to my screen read - UX Collective. Medium. https://uxdesign.cc/listening-to-my-screen-read-78e5cfdc4d92
- Pavlovic, P. (2021, 4 juni). Designing an inclusive and accessible product - Bootcamp. Medium. https://bootcamp.uxdesign.cc/designing-an-inclusive-and-accessible-product-67809ad3ff73