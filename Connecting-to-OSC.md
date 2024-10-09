Account Setup
============

Before connecting to OSC, one must have an account and a project. The following step describes this process. If you already have an OSC account and a project, you can move to the next step, [connecting to OSC](#Connecting-to-OSC). 

If you are unsure if you would like to select OSC for your usage case, you can navigate to the section on OSC hardware and service costs <a href="#">here</a>.

Steps to create an account:

1. Please go to [https://my.osc.edu/](https://my.osc.edu/) and click on the blue 'Sign Up' button to create a new account.

2. Complete the New User Registration form with your information, but DO NOT check the box for PI-eligible.
> IF you have been invited to a current project by email, enter the project ID and access number in the box labeled 'Project Access' in the lower right of the registration screen to be added to the given project.

3. Then watch for the account confirmation email and click on the link in that email to confirm your identity.

4. Once you have done that, go back to the portal and login again to confirm account setup. (It might take 24 hours for our system to accept the new account. If it doesn’t work the first time, don’t panic!)

Connecting to a project:

5. Email ARCSIM at [um.arcsim@umaine.edu](mailto:um.arcsim@umaine.edu) with your account information and he will attach your account to the project allocation.

If you need assistance with HPC account setup, storage allocations, or login access please fill out the Advanced Research Computing [services request form](https://umaine.edu/arcsim/arc-services-request/).

Once your user account is attached to the correct project, you should be able to follow the user guide (see below) for the system you are on. 

## Adding Other Users To Your Project

Once your project is set up, you may want to add other users to it. To do so you will need to navigate to your project in the client portal and select the 'Project Users' tab. A window will open up which will allow you to send an invitation to your project to an individual via email. 

Make sure the individual is using a University of Maine email, and allow up to 24 hours for OSC verification.


![invite](https://github.com/user-attachments/assets/aa234d3b-cf60-4b27-bc48-d4a1086cd833)




Connecting to OSC
============

The ‘ssh’ command is the standard way to connect to the Owens cluster. SSH is available within Linux and from the terminal app in the MAC OS. If you are using Windows, you will need an SSH client, such as [PuTTY](http://www.putty.org/), [Bitvise](http://www.bitvise.com/), [OpenSSH](http://www.openssh.com/). Initiate a login session as follows to connect to any available node on Owens:  

```ssh username@owens.osc.edu```

To connect with X11 support (usually required for applications with graphical user interfaces):  
```ssh -X username@owens.osc.edu```

You will then be prompted to enter your OSC password.

<br />

![ssh_example](https://github.com/user-attachments/assets/cdae999c-6200-4c4e-9f44-5eed4a3b1975)


Once connected, your terminal will look something like this:

![ssh_exampl2](https://github.com/user-attachments/assets/95a67d1d-0a89-479b-8a7c-42cda2f99de3)



Next Steps
============

Once connected to OSC, you can begin to navigate to different directories, upload and download files, and run jobs. For more information on this, move to the next guide; "OSC Basics".


<p><a href="https://github.com/sallers2/public_test/wiki">Home</a></p>
<p><a href="">OSC HPC Usage Basics</a></p>
<p><a href="">Additional Guides and Resource</a></p>

