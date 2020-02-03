# Portfolio Website Design Specifications

## **Overview of Website Design**
Being a portfolio website means that the look, function, and layout of everything on the site needs to be professional as well as appealing to look at because the website itself as well as the content of the site is being presented to interested parties (future employers, current employers considering a promotion, etc). The design choices and how the website is functions to meet these needs will vary from group to group as members of the 2022 cohort of Olympic College's Bachelor of Applied Science Information Systems will each determine the best way to represent their skills, knowledge, and abilities using the Portfolio website. Each member will also have an individual section of the website that will allow them to show off their own personal skills to interested parties rather than displaying what can be accomplished as a group.

***

## **Website Flow and Wireframe Diagrams**
Upon entering our site any visitors will be placed onto the home page of our portfolio website where those visiting the site will be able to see a simple overview of what the site is and what work is being represented by the site itself. At the top of the page will be a navigation pane that will allow you to navigate the main pages of our site: Homepage, Portfolios, FAQ Section, and a Blog created and managed by the team members of the site. Also on the navigation bar is a search field that will allow users to search for specific keywords anywhere in the site, this would allow interested parties to look for specific keywords relating to their interests on the site. Primarily this could be used by an employer to see if the site contains keywords relating to specific skills and technologies. For our site, we have chosen to obscure the login feature for members by removing it from the navigation bar and instead of supplying a specific link to administrators where they can access the login page. This URL will also be named something non-standard to prevent the risk of users guessing the link address (ie /Login or /SignIn). Contact information for each member of the site will be available through the Portfolios on each team member.
### **Wireframes:**
![](https://github.com/Olympic-College-BAS-IS-2021-Cohort/FireNationFall/blob/master/misc/1Home.png)
![](https://github.com/Olympic-College-BAS-IS-2021-Cohort/FireNationFall/blob/master/misc/2Portfolios.png)
![](https://github.com/Olympic-College-BAS-IS-2021-Cohort/FireNationFall/blob/master/misc/3FAQ.png)
![](https://github.com/Olympic-College-BAS-IS-2021-Cohort/FireNationFall/blob/master/misc/4Blog.png)
***

## **Client-Side Design Considerations**
### **Compatibility**
With the many devices and different browsers people use to access the internet we will ensure that compatibility with these devices is a key design element to ensure our website is properly displayed to any visitor to our site.

Our website is designed with mobile-first approach. All contents will be able to display appropriately on all screen sizes.

To use the latest language features of Javascript (adheres to ECMAScript standard), we will use Babel to transpile all ES6 (and beyond) Javascript code to its ES5 version's equivalents. This will enable support for browsers and their versions while still using the latest syntax. Most modern browsers have built-in support for ES6 syntax, but older ones and some versions of mobile browsers still use ES5.

To enable support for CSS properties that require vendor prefix (e.g.: -webkit-[property]), we utilize Autoprefixer to parse CSS and add the required prefix automatically.

In summary, our website will have the following compatibility supports:
* Mobile-ready.
* ES5.
* Vendor prefix.

### **Security**
As Information Technology professionals security is a key element of our knowledge and as such the site will be secured using a variety of methods to secure the site both on the client and server side:
* Escaped input/output.
* Input size restrictions
* Form field validation (remove escape characters on client input to reduce/prevent injection attacks)
* Secured login to edit site content
* Obscured Login page to prevent the risk of attackers being able to use rainbow table or brute force attacks to gain access to the site.
* Keep sensitive or revealing information regarding security from being placed in comments of HTML Code

### **Usability and Accessibility**
We will strive to ensure that our website is as usable and accessible as possible. We will follow guidelines under ISO 9241-11 to ensure we meet usability and accessibility standards to the best of our abilities. We will use the MEELS criteria (Memorability, Efficiency, Errors, Learnability, and Satisfaction) for usability and the Revised 508 standards for Accessibility. 

[usability.gov](https://www.usability.gov/) is a great place to get guidelines, templates, methods and more on usability. It provides guidance for content strategy, project management, visual design, and basics of user experience.

There are quite a few websites available to test accessibility:
* [WAVE Web Accessibility Evaluation Tool](https://wave.webaim.org/)
* [GSA Government-wide IT Accessibility Program](https://www.section508.gov/test)
* [Web Accessibility by LEVEL access](https://www.webaccessibility.com/)
-->Note that Web Accessibility by LEVEL access has the ability to embed best practices into your website software development lifecycle via JavaScript and will continuously check your website against accessibility standards<--

INCLUSION is quickly becoming a common standard to include in websites on top of usability and accessibility.
* **Inclusion**: is about diversity, and ensuring involvement of everyone to the greatest extent possible. In some regions this is also referred to as universal design and design for all. It addresses a broad range of issues including:
  * accessibility for people with disabilities;
  * access to and quality of hardware, software, and Internet connectivity;
  * computer literacy and skills;
  * economic situation;
  * education;
  * geographic location;
  * culture;
  * age, including older and younger people;
  * and language.

[Inclusive Design: Making Websites Accessible to Everyone](https://medium.com/nyc-design/inclusive-design-making-websites-accessible-to-everyone-e358a6d9b8b7) is a great place to learn more about making your website inclusive friendly.

Finally, here is a list of 8 websites that can make adding usability, accessibility, and inclusiveness more interesting and relatable to the developer: [8 Accessibility Testing Tools to Make Your Website More Accessible](https://themeisle.com/blog/accessibility-testing-tools/)
* One of the sites simultates browsing with a disability, so you can see how your website performs under a different lense.
* Another one ensures that your color palette is visually appealing, even for those with visual impairments.
* Yet another tests how your website functions on screen readers.


***
## **Server-Side Design Considerations**

### **Database Structure**
**Tables**

**Users** (Usernames/Passwords):
* Username
* Password
* RealName
* Email
* PersonalWebsite

**Articles**(Individual Pages, FAQ page, other pages as needed):
* Title
* Author/User (a foreign key, to link to a specific User)
* DateUpdated
* Body/Content
* ShortDescription(pending)

### **Server and Hosting**
The portfolio website will be hosted on Olympic College's servers meaning we will need to gain access to a Linux virtual machine from the College IT department. On this Linux VM we will install the required software to host and secure our website which includes Apache2 Web Server, MySQL, and Node/React. Using a recent version of Ubuntu Server we will ensure that the version meets compatibility with all required software before ensuring that software functions together. Once all programs are installed as well as tested for compatibility we will begin with our implementation and configuration.

By using Olympic College's server infrastructure we will be able to focus on the software as the hardware is being managed, maintained, and replaced by the College IT department. While this lack of accountability means our server is not reliant upon us to maintain we will still maintain a Virtual Machine of our own that we can use for redundancy as well as a second Virtual Machine to test any updates or changes so that our live site is not impacted by software changes.
### **Server Security**
Apache server is being used as a reverse proxy server and firewall to secure and control traffic before it is handed off to Node. To secure Apache we will use the following methods:
* Hide Apache Version and OS Identity during Error messages
* Disable Directory Listing
* Regularly apply updates and patches to ensure security issues are fixed
* Disable all non-essential modules
* Run Apache as separate non-privileged account
* Restrict Access to directories that contain non-public information
* Install additional security modules such as "Mod_Security" and "Mod_Evasive" to further secure Apache
* Reduce risk of Denial of Service attacks by limiting request size in Apache Config files.
* Further secure from DDoS attacks by changing configurations for:
  * Timeout
  * MaxClients
  * KeepAliveTimeout
  * LimitRequestFields
  * LimitRequestFieldSize
* Enable Apache logging to get detail logs of all interactions with Apache server.
### **Network Security**
To help ensure network security the site will use:
* HTTPS to provide encryption for traffic sent between the client and server
### **Server-side Code Security**
To ensure our server-side security we will:
* Filter and sanitize inputs to prevent XSS.
* Use parameterized queries or prepared statements to prevent SQL injection.
* Add CSRF tokens to send to clients and validate on the server to prevent CSRF attacks.
* Limit login attempts to prevent brute-force authorization attacks.
### **Uploaded File Storage**
All data used in the site either uploaded or edited by Administrators using the web interface to update the content of the site will be stored securely in a file server instead of the database. This reduces the need to encode and decode to store and query our files.
***
