Installing Yeoman (Grunt, Bower and Yo) on Ubuntu

Yeo­man is a catch-all phrase (at this time) for Grunt (automa­tion), Bower (pack­age man­ager) and Yo (scaffolder).

In this par­tic­u­lar arti­cle, we’ll go through how to set up Grunt, Bower and Yo. The instal­la­tion itself is very easy. You need to run the com­mand npm install -g yo, which uses NodeJS to install Yo glob­ally. Yo has Bower and Grunt as depen­den­cies, so at that point it’s all done.

The trick is, of course, the depen­den­cies. You need to have installed Git, and (assum­ing you’re inter­ested in my work­flow) Sass with Com­pass. The third impor­tant thing you need to install is NodeJS.
Prepa­ra­tions

If you did not install Sass, you prob­a­bly want to update and install the pre-requisites:

sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential openssl libssl-dev curl

Install NVM

Just as with Ruby, it’s occa­sion­ally a very good idea to ensure that one can use dif­fer­ent ver­sions. I use Node Ver­sion Man­ager by Tim Caswell and see no rea­son to change.

Tak­ing a leaf from Ruby and RVM, the project will be cloned into a hid­den folder named .nvm under your home folder:

git clone git://github.com/creationix/nvm.git ~/.nvm

You will need to make sure that NVM is loaded when you open a ter­mi­nal, through the fol­low­ing line:

echo '[[ -s "$HOME/.nvm/nvm.sh" ]] && source "$HOME/.nvm/nvm.sh"' >> ~/.bash_profile

To be able to use NVM directly, run . ~/.nvm/nvm.sh, which will load it into the cur­rent shell session.
Install NodeJS

First, find which ver­sion of NodeJS is the cur­rent one, most eas­ily accom­plished by surf­ing to NodeJS home­page. At the time of the writ­ing, it is v0.10.20.

It might take a bit to install NodeJS, so be patient…

nvm install v0.10.20 #or whatever is the latest stable at your reading
nvm alias default 0.10.20 #sets the default assumption of any project to that

Installing NPM

NPM is the pack­age man­ager for NodeJS (what a shocker, eh?), with the home­page (and index of pack­ages) at NPMJS. It occa­sion­ally feels some­what meta that we will install a pack­age man­ager (NPM) so that we can install another pack­age man­ager (Bower), but that is an arti­cle for another day.

Oh, look, another cURL script being fetched and then piped through sh!

curl https://npmjs.org/install.sh | sh

How to use NPM

As noted above, the com­mand to install Yo and it’s depen­den­cies Grunt and Bower is npm install -g yo. More often than not, you will want to keep the Node pack­ages local to whichever project you’re in, but if you use the -g switch, it will install that par­tic­u­lar pack­age glob­ally, IE acces­si­ble to all projects.

Another use­ful com­mand is npm list which lists all the pack­ages installed in that project or, with the -g switch, globally.

Con­grat­u­la­tions, you are now all done and have Grunt, Bower and Yo prop­erly installed!


-----------------------------------------------

sudo apt-get update

sudo apt-get upgrade

sudo apt-get install build-essential openssl libssl-dev curl

sudo apt-get install nodejs

sudo ln -s /usr/bin/nodejs /usr/bin/node

curl https://npmjs.org/install.sh | sudo sh

echo prefix = ~/.node >> ~/.npmrc

echo 'export PATH=$HOME/.node/bin:$PATH' >> ~/.bashrc

. ~/.bashrc

npm install -g yo

yo