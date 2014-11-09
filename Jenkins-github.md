http://www.uvd.co.uk/blog/configuring-jenkins-continuous-integration-server-to-work-with-git/

1. Install Jenkins and Git

I provisioned a fresh Ubuntu 12.04 box on AWS, which meant I was able to follow the official Jenkins docs without any problems. If you’re using anything other than Ubuntu/Debian or Redhat you may need to look elsewhere. The installation instructions outline simple Apache or Nginx vhost configurations that can be used to serve the Jenkins administration console. You’ll need to install git on the same box so that Jenkins can eventually pull down, or commit to, your git repositories. To install Git I simply ran sudo apt-get install git, other distributions may differ.
2. Install the git plugin

Once you can access your Jenkins console,  goto `Manage Jenkins -> Manage Plugins` from the home screen.

Open the ‘Available’ tab and find the plugin entitled Git Plugin.There is a filter box but it didn’t work particularly well for me, I ended up using Find in Chrome.
3. Create ssh keypair

Part of the installation process will create the user `jenkins` which will envoke all Jenkins processes, including all git commands. Therefore you’ll need to provision a keypair for this user then add the public key to your git repo. There’s a bit of trick to doing the former which I’ll cover now:

        Login to your box and switch to the Jenkins user. The installation process doesn’t create a password so you’ll need to have root/sudo permissions to do this. Run the command sudo su - jenkins. The ‘-’ specifies a login shell, and will switch you to jenkins’ home directory (for me this was /var/lib/jenkins’).
        Create a .ssh directory in the jenkins home directory.
        Create the public private key pair. There are many tutorials which cover using the ssh-keygen command to do this. The most important thing is not to set a password, otherwise the jenkins user will not be able to connect to the git repo in an automated way.
        Add the public key to your Git repo. We use bitbucket so this was fairly straightforward for me and I imagine anyone reading this will have performed similar actions for all their devs keys in the past.
        Set a git user and email address. This is also mentioned in the git plugin documentation. Run:
        cd /srv/jenkins/jobs/project/workspace
        (as jenkins user)
        mkdir ~/.git
        git config user.email "some@email.com"
        git config user.name "jenkins"

 

    Connect to the Git repo. This is a one time step which will dismiss that ‘Are you sure you want to connect’ ssh message, again jenkins won’t be able to deal with this. Just run ssh git@your_git_server_url info

=================================================================================
Moja konfiguracja:

### Jenkins->Configure system

Git->Git installations	
 	Name: Default	
 	Path to Git executable	: /usr/bin/git

Git plugin
 	Global Config user.name Value		:jenkins				
 	Global Config user.email Value		:some@email.com

### Job - build

Source Code Management: Git 
Repositories->	Repository URL: git@github.com:tomekb82/Jenkins.git

Build->
	Root POM: JavaServerFaces/pom.xml	
 	Goals and options: clean install -Dmaven.test.skip=true

Post Steps: Run only if build succeeds	

uwaga: projekt pobrany w '/var/lib/jenkins/workspace/projectBuild/JavaServerFaces'
