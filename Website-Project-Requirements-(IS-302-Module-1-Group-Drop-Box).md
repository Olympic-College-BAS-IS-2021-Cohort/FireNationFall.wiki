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
For our CMS we will use WordPress. WordPress is not only easy to learn, but also highly flexible towards beginners and experienced users alike. The public plugin repository has an estimated 40,000+ free plugins available for download, while the public WordPress theme database has over 2,100+ styles to choose from.

Since WordPress is one of the most popular free CMS sites, they provide robust services that include redundancy, 99.9% uptime, backups, security, and more. WP even provides extra plugins to track uptime and enhance the security of your site by forcing complex passwords, verifying code integrity as you make changes, site hardening, etc. The website https://www.wpbeginner.com/ is a great place to begin and gain a lot of knowledge on how to build a great WP website and ensure that it is secure, easy to navigate, crash resistant, and work on multiple browsers.

Since we are learning SQL and we have access to SQL Server 2019 Developer via the Azure for Education website, it only make sense that we would use SQL as our database. There are quite a few websites out there to help us learn SQL and create a database, including https://www.codecademy.com/learn/learn-sql https://www.khanacademy.org/computing/computer-programming/sql and https://www.w3schools.com/sql/ 

**Additional Requirements (Determined collaboratively by the group)**
* Ability for Cohort Members to manage data from web interface
* Easy to navigate design
* Cohort Contact information/links to our individual sites
* 99% Uptime
* Able to handle an expected amount of traffic to our site without delays or crashing.
* Crash resistant
  * If a crash does occur our site must be able to recover quickly to restore service.
* Securely storing user information (passwords/usernames)
  * Hashing passwords
  * Hashing Usernames
* Site and database secured from basic website attacks and exploits
* Compatibility with different web browsers (Chrome, IE, Edge, Firefox)
  * Compatible with mobile browsers