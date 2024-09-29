![OSC](https://www.osc.edu/sites/default/themes/contrib/osc/logo.svg)

<br>

Step 1 - Self-Guided Training
============

This documentation is to help new users get onboarded with compute clusters at Ohio Supercomputing Center.
<br/>

**OSC**
* [Introduction to OSC Webinar Recording](https://vimeo.com/502772400) and [Powerpoint](https://github.com/umaine-research/OSC_Training/blob/main/images/Intro_OSC_virtual_072021.pdf)
* [Introduction to OnDemand](https://youtu.be/DfK7CppI-IU)
* [OSC Login Environment](https://www.osc.edu/supercomputing/login-environment-at-osc)


**Linux**
* [Introduction to Linux](https://www.osc.edu/content/batch-tutorial)
* [Command Line Fundamentals](https://www.osc.edu/content/linux-command-line-fundamentals)
* [Linux Shortcuts](https://www.osc.edu/documentation/tutorials/unix-basics/unix-shortcuts)

**Supercomputing**
* [File System Overview](https://www.osc.edu/supercomputing/storage-environment-at-osc/available-file-systems)
* [Job Submission](https://www.osc.edu/supercomputing/batch-processing-at-osc/job-scripts)
* [Supercomputing FAQs](https://www.osc.edu/resources/getting_started/supercomputing_faq)


<br>

Step 2 - Onboarding Quiz
============
Please complete the short quiz covering the introductory materials above. The quiz should only take you about 10 minutes to complete, although there is no time limit and multiple attempts are allowed.

* [Onboarding Quiz](https://forms.gle/bvKvYfsVeSure7w1A) 
<br>
<br>

> If you have any questions about any of the material covered on the quiz, or would like further clarification on any of the content, please reach out to [Laura Jackson](laura.jackson@maine.edu).

<br>

Step 3 - Account/Project Access
============
Get an account and request project access by going to https://my.osc.edu/ and click on the blue 'Sign Up' button to create a new account.

- Complete the New User Registration form with your information, but DO NOT check the box for PI-eligible.

- IF you have been invited to a current project by email, enter the project ID and access number in the box labeled 'Project Access' in the lower right of the registration screen to be added to the given project. Then watch for the account confirmation email and click on the link in that email to confirm your identity.

- Once you have done that, go back to the portal and login again to confirm account setup. (It might take 24 hours for our system to accept the new account. If it doesn’t work the first time, don’t panic!)

<br>

Once your user account is attached to the correct project, you should be able to follow the login guides (see below) to get connected.

<br>

Step 4 - Login
============
The following information explains how to connect to the Owens or Pitzer clusters at OSC. Additional information on how to get connected can be found in the [Getting Connected Documentation](https://www.osc.edu/resources/getting_started/getting_connected).

<br>

**OnDemand portal Access**

OnDemand is the "one stop shop" for access to OSC High Performance Computing resources. With OnDemand, you can upload and download files, create, edit, submit, and monitor jobs, run GUI applications, and connect via SSH, all via a web browser, with no client software to install and configure.

* Click the following link → http://ondemand.osc.edu/

* Enter your username/email

> Currently, the site is confirmed to work with newer versions of Chrome (87+), Firefox (87+), and Internet Explorer (11+). OSC is still working to expand availability to additional clients and are planning on including compatibility for mobile devices (phones and tablets) in the future. 


<br>

**SSH Access**

The ‘ssh’ command is the standard way to connect and interact with HPC clusters. Once you've established an SSH connection, you will be presented with some informational text about the cluster you've connected to followed by a UNIX command prompt. SSH is available within Linux and from the terminal app in the MAC OS. If you are using Windows, you will need an SSH client, such as PuTTY, Bitvise, OpenSSH. Initiate a login session as follows to connect to any available node:


* Connect to Owens cluster: `ssh username@owens.osc.edu`

* Connect to Pitzer cluster: `ssh username@pitzer.osc.edu`

* Connect with X11 Windows support(usually required for applications with graphical user interfaces): `ssh -X username@pitzer.osc.edu`

With an X Windows server you will be able to run graphical applications on our clusters that display on your workstation. To do this, you will need to launch your X Windows server before connecting to our systems. Then, when setting up your SSH connection, you will need to be sure to enable "X11 Forwarding". For users of the command-line ssh client, you can do this by adding the "-X" option.

If you are connecting with PuTTY, the checkbox to enable X11 forwarding can be found in the connections pane under "Connections → SSH → X11".

For other SSH clients, consult their documentation to determine how to enable X11 forwarding.

<br>




