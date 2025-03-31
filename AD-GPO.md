## Lab Summary
****

In this lab, I set up GPO (pretty much)

I went into AD users and Computers to make a Test OU. Then I went into powershell and used powershell commands to add a new OU called Software Deploy under the michael.local domain, move both wks01 computer and a named user into Software Deploy, and deleting Test OU

On mgmt01, I downloaded the current Putty x64-bit windows package off the website and then made a share on mgmt01 in server manager and placed the installer package into it, which should allow any users and computers to access and install it (via GPO)

Next, on Group Policy Management, I made a new GPO in the Software Deploy OU called Deploy SW. I then edited the new GPO by making a new software installation and assigned the Putty installer package to deploy

After, I went on wks01 and ran **gpupdate /force** to force a group policy update and then restarted the workstation. I then logged back into that named user from before and checked to see that the GPO installed Putty for me. I then did all the deliverables
****
|Commands||
|-|-|
|gpupdate /force|forces the new Group Policy settings to go into effect|