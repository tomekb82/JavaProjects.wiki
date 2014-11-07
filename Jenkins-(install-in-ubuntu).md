https://www.digitalocean.com/community/tutorials/how-to-install-and-use-jenkins-on-ubuntu-12-04

## Installing Jenkins

Before we can install Jenkins, we have to add the key and source list to apt. This is done in 2 steps, first we'll add the key.

    wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | apt-key add -

Secondly, we'll create a sources list for Jenkins.

    echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list

Now, we only have to update apt's cache before we can install Jenkins.

    apt-get update

    apt-get install jenkins


## Configuring Jenkins

Run jenkins: http://localhost:8080/

Currently, the installation is insecure and everyone can access it. Lets fix that! First, go to Manage Jenkins (in the left menu) then click Setup Security on the page loaded:

Then enable the security by checking:

Set it to use Jenkins's own user database and disable sign ups:

Next, go for the Matrix-based security:

Make sure Anonymous only has the Read right under the View group (Jenkins crashes when it doesn't have that set):

Click save at the bottom of the page. After the page load, you'll see a login form, ignore that, go to ci.company.net:8080 again instead. You'll see this sign up form:

Sign up with the username hudson (or any other name to your liking, since Jenkins is assuming a lower case username I strongly suggest you choose as such to avoid confusion) and you'll be administrator of this fresh Jenkins install.


## Adding Your First Job
Now that everything is up and running, it's time to create our first job. Click the New Job link:

Create a freestyle project named uptime:

Press Ok and on the next page, add a Execute shell build step:

For the Command field, fill in uptime:

Click the save button at the bottom of the screen. Once the next page is finished, loading click the Build Now button.

Very shortly after click, you'll see the build show up in the build history block:

Click the blue sphere for the console output:
Schedule Your Job

Jenkins can run your job on-demand or at a specific time. Now that we've set up the basic build, it's time to configure a build schedule. First, click the back to project link to return to the job overview:

Once you're back on the overview, click the Configure button:

This leads you to the configuration page as shown when you first set up the job. Now look for Build Triggers and check Build periodically:

Now this input field accepts the Crontab syntax, so setting it to @hourly runs it every hour and * * * * * runs it every minute. If you want to do old school nightly builds like Firefox or WebKit, set it to @midnight to start it between midnight and 2:59 AM. We'll set it to 0 */6 * * *, starting it every 6 hours providing you a fresh build 4 times per day. When the job is saved, the scheduler will start the job at its designated times.

There are a few special extras that come with Jenkins's scheduler. Check the blue question mark at the right of the input field to find out what exactly.


