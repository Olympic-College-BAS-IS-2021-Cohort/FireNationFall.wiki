**Overall Goals/Features**
Creating a database-driven website as a group that features our group's portfolio.

**Web Hosting-Olympic College CIS Server Using Apache(Kyle)**

Our group has determined that we will use Olympic College's server hardware to publish our website to the internet. This decision was made due to the timetable we must complete our project on and a delay caused by learning how to utilize Amazon Web Services could cause our project to fail. Our server will be running Apache on a Ubuntu Server virtual machine that is provided by Olympic College. Using both the free resources and a free web server(Apache) we will be able to avoid fees to maintain our group portfolio site. With our group's experience with Apache last quarter we know it will provide reliable hosting with minimal effort needed to complete the setup while also allowing our group's familiarity with the software to aid in troubleshooting as the entire cohort can work jointly to solve issues that might arise.

***

**Server-Side (Tai)**

We will use Node as the runtime environment to run our server and Express framework to build our web server. Apache can proxy the request to our Node application. This may have implications, but we will explore this and discuss the pros and cons. Since we are not using PHP, we can leverage other libraries to render dynamic pages on the server-side such as EJS and Pug. However, we will discuss whether we will use server-side rendering (SSR) or client-side rendering (CSR).

**Client-Side (Tai)**

On the client-side, we will use Javascript. We may utilize jQuery if we decide on SSR. If we decide on CSR, we may utilize React.

**Content Management/Database - (John)**

**Additional Requirements (Determined collaboratively by the group)**
* Ability for Cohort Members to manage data from web interface
* Easy to navigate design
* Cohort Contact information/links to our individual sites
* 99% Uptime
* Able to handle an expected amount of traffic to our site without delay's or crashing.
* Crash resistant
  * If a crash does occur our site must be able to recover quickly to restore service.
* Securely storing user information (passwords/usernames)
  * Hashing passwords
  * Hashing Usernames
* Site and database secured from basic website attacks and exploits
* Compatibility with different web browsers (Chrome, IE, Edge, Firefox)
  * Compatible with mobile browsers