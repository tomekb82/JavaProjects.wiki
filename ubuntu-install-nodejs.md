Install Node.js with Ubuntu Package Manager

To install Node.js, open a terminal and type the following command:
	
sudo apt-get install nodejs

Then install the node package manager, npm:
	
sudo apt-get install npm

Create a symbolic link for node, as many Node.js tools use this name to execute.
	
sudo ln -s /usr/bin/nodejs /usr/bin/node

Now we should have both the node and npm commands working:
	
$ node -v
v0.10.25
$ npm -v
1.3.10