**Purpose**

The Twits Expert™ is build to answer the team member question: can we predict their three of the most famous Estonian and American politician tweets authenticity using ML?
It is a trial or Beta version of the product that interacts with other systems via APIs.
This project app objectives are aligned with the goals of the course of Business Applications of Technologies and aim to provide a demonstration of in-house acquired training as well as to serve as a prototype for further developments and new versions (see [Project charter](https://github.com/valklauri/BUS725/wiki/Project-Charter)).

**References**

Business Application of Technologies IntMBA-2 syllabus [Business Application of Technologies](https://ebs.instructure.com/courses/1696/assignments/syllabus)
[Zhunchen, L. & Xiao, L., 2018. Real-time Scholarly Retweeting Prediction System.](https://pdfs.semanticscholar.org/1f1f/ec6942362a2ce2f0171b7a9531ebe70eb178.pdf)
[Petrovic, S., Osborne, M., Lavrenko, V. 2011. RT to Win! Predicting Message Propagation in Twitter. ](https://pdfs.semanticscholar.org/4c08/27bd2bf4652a615b0838f9ec7965b9b4b2ea.pdf)
[Twitter.com latest 3200 tweets by @IlvesToomas, @realDonaldTrump, @BarackObama	](https://twitter.com/realdonaldtrump?lang=id)

**Product functionalities**
The product must
* Be able to get the information directly from the Twitter and an ML model created with AWS Machine Learning, AWS Lambda systems.  
* Use a cloud platform for hosting
* Commit the code to GitHub during development
* Have a documentation strategy and a Wiki
* Be developed using contemporary and fully featured IDE
* Be a Business Application and at least cover one of the areas covered in the course.
The product should
* Showcase technologies discussed during the course
* Should solve a business problem or meet a business need

**Users characteristics**

The product initially targets the project members as testers of the ML model and Business Applications of Technologies IntMBA-2 course instructor. In a second version, PR agencies from Estonia and the US will be targeted as prospect end-users.

**Operating environment**

Operating environment
Test users-side application requirements
AWS ML and AWS Lambda software must be available to the test-user to use the product. The product interface language is English. It is strongly suggested that the test-user must have a working command of this language.

Regarding the server:
* Webhook hosting should run the LEMP stack and be deployed in a cloud environment.
* Webhook must be provided over HTTPS, therefore a domain name is necessary.

**Functional requirements**
The app must be able to predict accurately at least 85% of tweeter ascertainment of correspondence to the sample twitter accounts of by @IlvesToomas, @realDonaldTrump, @BarackObama. Beta or even a demo-version must be able to answer the following questions
Which tweet was done by @realDonaldTrump?
Which tweet was done by @BarackObama?
Which tweet was done by @IlvesToomas?
**Note: refer to the testing doc for more details (https://github.com/valklauri/BUS725)








