# Blue Team Junior Analyst - Security Team Blue / Centri
---

## Digital Forensics Course Capstone - Final Challenge

### Briefing

>The SOC has received an anonymous report that a user is potentially exfiltrating data from the company. An image of the user’s hard drive has been taken, and you are responsible for analyzing the contents of a perfect copy to find any evidence of malicious activity. Using your newly developed skills, search through the folders and files using techniques to uncover 4 pieces of hidden information (each piece of evidence will contain the string {1 of 4} or similar). You will be tested on your ability to discover this information using all of the techniques taught in this course; Linux CLI navigation, identifying incorrect file extensions, identifying hidden files/folders, steganography, and password cracking.

>You have been told that the most recent file on the hard-drive was an email file with an attachment in the “Saved Emails” directory. It is suggested you start there. 

## Tools used

- GNU/Linux CLI common commands such as `file` or `strings`
- `steghide`
- `fcrackzip`
- `unzip`

### Files Reconnaissance and Directory Structure

The directory structure contains the following

- 41 files 
- 16 directories.

![tree](images/dirtree.png)

At first glance, there is only one hidden file in root directory named `.test`. 

It is an ASCII text type containing the following message: 

 `this is a test`
 
![test-file](images/test-file.png)

### /Saved Emails/ directory

According to the information provided in the briefing, the most recently file on the hard drive is an email located in the `/Saved Emails/` directory. Therefore I start my investigation there.

I found two files:

- **`Form1.jpg`**
- **`Website Update Report 01_10_2019.eml`**

`Form1.jpg`appears to be the attached file. However, after running the `file` command I discovered that it is actually a PNG file. 

I the used the `strings` command to inspect the file and found an ASCII text embedded in it. 

The message was hidden intentonally and seems to be a communication to someone named Simon. The employee claims to have obtained VPN usernames and passwords and encourages to use the `steghide` tool with the password `password`to extract hidden data forma a JPEG file.

![Form1](images/Form1.jpg-hiddentext.png)

The directory also contains and `.eml` which I confirmed that it is an email message in MIME format.

The email header contains the following information: 

- **Date:**  Tue 01 October 2019 17:17:18 +1000. 
- **Subject:** 'Website Update Report 01/10/2019'
- **From:** Price T <price.t@dicksonunited.com>
- **To:** otnacask18491@outlook.com

![email](images/websitereport-email.png)

### /Images/ directory
Following the briefing instructions, my next step was to investigate the `/Images/` directory.

There are eight files in this directory, including several PNG and JPEG files and one MP3 file. The MP3 file seemed suspicious to me so I decided to run the `file` command to identify the actual format.

![images](images/images-dirtree.png)

![mp3](images/file-mp3.png)

First, I renamed the file from `desk stock img.mp3` to `desk stock img.mp3.jpg`. I then tried to extract hidden data using the `steghide` tool using the password `password` but the attempt was unsuccesful. 

![steghide-mp3](images/steghide-mp3file.png)

I decided to try steghide on every JPEG file in the directory. I found that the `laptop.jpg` file contained a hidden file with a list of passwords.

I used the `password` password to succesfully extract the hidden file. 

The extracted file is an ASCII plain-text file containing 293 lines. It appears to be a list of passwords.

**I found the flag {2-4} in the fist line**

![pwds](images/passwords-file.png)

![flag2-4](images/flag2-4.png)

### Payslips/ directory

There is only one file in this directory named `readme`. 

According to the output of the `file` command it is an ASCII text-plain file.

I used `cat` to display its contents:

> 'Note to self, stop leaving payslips on my work PC. Just email them to personal address and print off at home'

### WebDev/ work directory

This directory contains 9 directories and 27 files, apparently related to an ongoing website development. 

Lets have a look on it.

![webwork](images/webwork-dirtree.png)

- **Links.txt**: An ASCII text file containing Dropal URLs related to the website hosting.

![linksfile](images/link.txt-file.png)

- **scan.xml** : A `Nmap` scan file used to perfom a scan to the 10.10.10.35 host. According to the file, the scan was approved by G.Burner and conducted by Price T. on Friday, June 14, 2019 at 10:05:15. 

![scan](images/scan.xml-file.png)

- **to do list**: An ASCII plain-text file containing a list of pending tasks.

![todolist](images/todolist-file.png)

- **WAF on OS Detection Nmap Scan.txt**: An ASCII plain-text file containing the results of the Nmap scan.

The `/finished webpages/` directory is empty.

The `/unfished webpages/` directory contains a website teamplate stored in a ZIP archive named `Power Free Website Template - Free-CSS.com.zip`.

The archive contents were extracted into the directory.

![website1](images/website-template.png)

There is another subdirectory named `/to-do/` containing a hidden ZIP archive named `.a0415ns.zip`. It looks suspicious so I decided to investigate it further.

First I used the `file` command to confirm that it is a ZIP archive. The file was last modified on October 22, 2019 at 18:50:26.

![zipfile](images/a0415ns-zipfile.png)

I tried to extract the archive but it was password protected. Judging by its content and name it appeared to contain an employee data dump.

I needed to recover the password using either a  brute force or a dictionary attack. Since I had no information about the lenght of char sets I decided to use a dictionary attack with the `rockyou` wordlist.

![protectzip](images/protectedzip.png)

Success! Password found.

![success](images/passcracked.png)

After extracting the archive, I inspected its contents and confirmed that it contained an employee data dump.


**I found the {1-4} Flag.**

![zipcontents](images/zipcontents.png)

### Weekly Meeting Notes/ directory

This directory contains two directories: 

- **`/Week 10/`** 
- **`/Week 9/`**

I did not found any hidden files.

I looked in the `/Week 9/` directory which contains an ASCII plain-text file named `Friday`. This file contains notes about the employee working day:

![friday](images/Friday-file.png)

Next I moved on to the `/Week 10/` which contains two files:

- **tue**: An ASCII text file containing notes about the work. The employee looks upset about the job.
- **posidon.xml**: The `file` command revealed that this file is actually a PNG image rather than an XML document.

I renamed the file with a PNG extension and opened it using an image viewer. wed the image. 

**The image contains the {3/4} flag and a list of the company office locations.**

![offices](images/offices.png)

### /css/ subdirectory, the 'unfinished' webpages.

Finally I found the final flag {4-4}.

It was located in the `WebDev work/unfinished webpages/templatemo_508_power/css/` directory.

A file named `bootstrap.min.abc` caught my attention. It was located inside a directory named `/css/`, and its filename suggested that it might be related to a Bootstrap stylesheet.

I opened the file with a image viewer and discovered that it contained personal information about another employee named Colin Adrews.

The information found suggests that the employee intended to expose Colin Andrews by selling company credentials and carrying out phising attacks and malware distribution in case the insider activities were discovered.

![bootstrap](images/bootstrap-file.png)


## Challenge questions

- [Evidence 1/4] What is the name of the file where the evidence was found?

>a0415ns.zip

- [Evidence 1/4] What is the name of the directory your in where this evidence was found?

>/to-do/ 

- [Evidence 1/4] What piece of evidence have you found?

>Employee information

- [Evidence 2/4] What is the name of the file where the evidence was found?

>laptop.jpg

- [Evidence 2/4] What is the name of the directory your in where this evidence was found?

>/images/

- [Evidence 2/4] What piece of evidence have you found?

>List of employee passwords

- [Evidence 3/4] What is the name of the file where the evidence was found?

>posidon.xml

- [Evidence 3/4] What is the name of the directory your in where this evidence was found?

>/Week 10/

- [Evidence 3/4] What piece of evidence have you found?

>Office locations

- [Evidence 4/4] What is the name of the file where the evidence was found? 

>bootstrap.min.abc

- [Evidence 4/4] What is the name of the directory your in where this evidence was found?

>/css/

- [Evidence 4/4] What piece of evidence have you found?

>Colin information







