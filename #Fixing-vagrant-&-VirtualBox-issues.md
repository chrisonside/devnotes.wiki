If you have an error message along these lines when spinning up a new vagrant box: 

	VBoxManage: error: Could not rename the directory

This is because when you've run `vagrant destroy` on an old VM it hasn't worked properly - and when you've then run `vagrant up`, VirtualBox throws an error because we’re trying to create a new VM that's clashing with one already created in the `~/VirtualBox\ VMs/` folder.

##Solution

Clear out the unwanted VMs in the `~/VirtualBox\ VMs/` folder.

	cd ~/VirtualBox\ VMs/

And then remove (rm) the unwanted VMs.

	e.g. rm -rf vagrant-vbox_chrisbox_web_p1_12345

Then when you run `vagrant up chrisbox_web_p1` again, it should work. 
 

####Additional issues
 
When cleaning up the `~/VirtualBox\ VMs/` folder, I also removed the `chrisbox-web-p1` VM, as well as the longer named VMs (e.g. `vagrant-vbox_chrisbox_web_p1_12345`). 

I now got a new error when I tried to vagrant up chrisbox_web_p1:
	
	Your VM has become "inaccessible." Unfortunately, this is a critical error with VirtualBox that Vagrant can not cleanly recover from. Please open VirtualBox and clear out your inaccessible virtual machines or find a way to fix them.

This error was because my `/.vagrant folder (within /vagrant-vbox)` was referencing the chrisbox-web-p1 VM which I'd just deleted. I resolved this by:

	cd puppet4/vagrant-vbox
	open .
	Then dragged /.vagrant to trash
	vagrant up chrisbox_web_p1
	// This generated a new /.vagrant folder that matched the new VM it created in ~/VirtualBox\ VMs/
	
#####Once it's working...

If you check the ~/VirtualBox\ VMs/ folder (after successfully ssh'ing into your new chrisbox_web_p1 VM), the only file listed will be `chrisbox-web-p1`