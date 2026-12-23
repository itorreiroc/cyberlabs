# Blue Team Junior Analyst - OSINT Challenge

---

## Challenge Objectives

The objective of this challenge is to complete the following three tasks:

- Identify any social media accounts or websites associated with the person of interest.
- Build a profile of the person of interest using publicly available information.
- Identify any evidence of potentially malicious activity.

## Challenge Scenario

>You work for a law enforcement organisation and have been assigned to investigate a person of interest who is suspected of being associated with a hacking group that recently compromised a Managed Service Provider (MSP). The group is allegedly attempting to sell the stolen credentials on both the clear web and the dark web.

>Another team is focusing on the dark web investigation, so you have been tasked with using OSINT sources to build a profile of the individual and identify any evidence linking them to the MSP breach and the sale of compromised account credentials.

>You have been provided with some initial information to support your investigation. You should use any relevant sources and tools covered in this course that you consider appropriate for the task.

>We know that the email address used to register the subject's Twitter account is fake, so it must not be included in your report.*

## Resources

>Your manager has provided the following initial information:

>- Twitter handle used by the subject: `@sp1ritfyre`

>You can also download a list of the information you are expected to collect about the subject. Use this list as a guide throughout the investigation to ensure that you gather all the relevant information required for the final challenge submission.

## Questions

**Investigation:** MSP Data Breach - Clear Web Investigation Team.

### Known Information

- Twitter handle: `@sp1ritfyre`

### Required Information

- [1] First Name: **Sam**
- [2] Last Name: **Wood**
- [3] Age: **23**
- [4] Country: **United Kingdom**
- [5] Interests (minimum of 5): **Security, Programming, Technology, Gaming, Photography, Camping**
- [6] Employer: **PhilmanSecurityInc**
- [7] Position within the company: **Junior Penetration Tester**

### Online Presence

- [8] Self-owned website (domain owned by the subject): **redhunt.net**
- [9] Other websites (domains not owned by the subject, such as blogs):
  - https://www.blogger.com/profile/16540060306570410038
  - https://sp1ritfyrehackerstories.blogspot.com/

### Evidence Collection

- [10] URLs of webpages providing direct evidence linking the individual to the MSP breach:

### Email Addresses Utilised

- [11] Email addresses used by the subject: **d1ved33p@gmail.com**

---

## Investigation Methodology

I started by visiting the subject's X account, which contained the following link:

`cmVkaHVudC5uZXQK.xyz`

![X account](images/tweeter.png)

The link appeared to contain a Base64-encoded string. I therefore attempted to decode it using the following terminal command:

```bash
echo cmVkaHVudC5uZXQK | base64 -d
```

![Base64 decoding](images/base64url.png)

The decoded string revealed a domain name: `redhunt.net`.

I then used a Google search operator to identify indexed pages associated with this domain:

```text
site:redhunt.net
```

The search results included the following page: `redhunt.net/login`.

![Redhunt website](images/redhunt.png)

At the bottom of the website, I found a reference identifying `sp1ritfyre` as its creator. This provided an initial connection between the website and the X account under investigation.

![Website creator identification](images/redhunt-2.png)

I then searched Google for the username `sp1ritfyre` and discovered an associated Blogger profile.

![Blogger profile](images/blogger.png)

Using `curl`, I inspected the publicly accessible page source and retrieved the following email address:

`d1ved33p@gmail.com`

![Email address extraction](images/curl-mail.png)

While examining the Blogger profile, I noticed that the location field contained a hexadecimal-encoded string. I used the `xxd` command-line utility to decode it:

```bash
echo -e "68747470733a2f2f73616d6d6965776f6f647365632e626c6f6773706f742e636f6d\n" | xxd -p -r
```

The decoded string revealed the following URL:

`https://sammiewoodsec.blogspot.com`

I visited the website to investigate its contents.

![Blogger website](images/samwoodsec.png)

The website provided a more complete profile of the individual:

![Subject's profile](images/profile.png)

I was also able to confirm the email address previously identified during the investigation.

![Email address confirmation](images/mailconfirm.png)

Finally, while browsing the website, I found a blog entry dated **Thursday, June 27, 2019**, which provided information about the subject's age and professional background.

![Employment and age information](images/job.png)

---

## Conclusion

This investigation demonstrated how publicly available information can be collected and correlated to build a profile of a person of interest.

Starting with a single X account, I was able to identify the subject's personal website, discover additional online profiles, retrieve an email address and establish connections between several online accounts.

Throughout the investigation, I used different OSINT techniques and command-line tools, including Google search operators, Base64 decoding, hexadecimal decoding, `curl` and `xxd`. These techniques proved useful for uncovering information that was not immediately visible and identifying connections between different online sources.

By correlating the information collected, I was able to identify the subject's name, age, country, interests, employer, professional position and associated online presence.

However, although the investigation successfully established the subject's digital footprint and identified several connections between their online accounts, **I did not find any direct evidence linking the individual to the MSP data breach or the sale of stolen credentials.**

This is an important distinction in OSINT investigations: establishing someone's identity and online presence does not, in itself, prove their involvement in malicious or criminal activity.

Overall, this exercise reinforced the importance of systematic information gathering, data correlation and evidence validation when conducting OSINT investigations.









