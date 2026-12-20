
# BTJA - OSINT Challenge

## Welcome to the Course Challenge for our Introduction to OSINT course! We hope you have enjoyed the content so far, but now it’s time to put your skills to the test. In this challenge, you will need to complete three objectives:

- Identify any social-media accounts or websites used by the person-of-interest
- Build up a profile of the person-of-interest
- Find any evidence of malicious behaviour

## Challenge Scenario

*You work for a law enforcement organisation, and you have been assigned to track a person-of-interest, that is believed to be associated with a hacking group that recently compromised a Managed Service Provider (MSP) and are trying to sell the stolen credentials on both the clear net and dark web. Another team is focusing on the dark web lead, so you have been tasked with using OSINT sources to build up a profile on the individual and attempt to locate any evidence that links them to the MSP breach and sale of account details. You have been provided with some information to start your investigation. You should use any of the sources or tools taught in this course, that you deem to be applicable and appropriate. We know that the email address used to register the Twitter account is fake, so do not include this in your report.*

## Resources

Your manager has provided you with the following starting information:

    - Twitter handle used by actor: @sp1ritfyre

You can download a list of the information you have been asked to retrieve about the subject (.txt file). You should use this to help you find the right information, ready to hand in during the Challenge Submission in the next lesson. This will help to keep you on track, and not gather information that is not relevant to the current investigation. See the “Tips and Advice” section below before starting.

### Questions

                                                           
Investigation into MSP data breach. Clear web investigation team.

===============================++===============================


Known Info:
=================
Twitter Handle: @sp1ritfyre

Required Info:
=================
[1] First Name: **Sam**
[2] Last Name: **Wood**
[3] Age: **23**
[4] Country: **United Kingdom**
[5] Interests (5 minimum): **Security, Programming, Technology, Gaming, Photography, Camping**
[6] Hacker's employer (company name): **PhilmanSecurityInc**
[7] Hacker's position within company: **Junior Penetration Tester**

Online Presence:
=================================
[8] Self-Owned Website (Hacker owns the domain): **redhunt.net**
[9] Other Websites (Person does not own the domain, such as blogs): **https://www.blogger.com/profile/16540060306570410038** **https://sp1ritfyrehackerstories.blogspot.com/**

Evidence Collection:
=================================
[10] Any URLs of webpages that directly tie individual to MSP breach:

Email Addresses Utilised:
=================================
[11] What email addresses have been used by the hacker? (2)  d1ved33p@gmail.com

===============================++===============================

### Course of investigation

![X](images/tweeter.png)

I visited the X account which contains a link `cmVkaHVudC5uZXQK.xyz` which is coded in base64 according to the Challenge glues so i decoded it using the terminal:


```bash
echo cmVkaHVudC5uZXQK | base64 -d
```

![base64](images/bas64url.png)

It results to be a domain name, redhunt.net so i use google dork mysite:redhunt.net and redhunt.net/login appeared:

![redhunt](images/redhunt.png)


The web is made by sp1ritfyre according to the web.

![google](images/redhunt-2.png)

I searched "sp1ritfyre" using google dork too and I found a blogger profile.

![blogger](images/blogger.png)

Using `curl` I retrieved the mail: `d1ved33p@gmail.com`

![correo](images/curl-mail.png)

The blogger site includes an ubication that seems to be Hex coded so I decoded it in the terminal using `xxd`:

```bash
echo -e "68747470733a2f2f73616d6d6965776f6f647365632e626c6f6773706f742e636f6d\n" | xxd -p -r
```

It results to be a URL:https://sammiewoodsec.blogspot.com

Lets visit it

![blogspot](images/samwoodsec.png)

I can see the complete profile:

![profile](images/profile.png)

An we can confirm the mail that we saw before.

![mailconfirmed](images/mailconfirm.png)

Browsing the site we can see the Thursday, June 27, 2019 entry that point the age and job:

![job and age](images/job.png)









