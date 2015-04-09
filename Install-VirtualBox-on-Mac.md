#### Install X11 server for Mac
 * Download from https://xquartz.macosforge.org/trac/wiki/X112.7.7
 * Install

#### Download VB from 
https://www.virtualbox.org/wiki/Downloads

#### Import ISO image into VB:
 * Open VB
 * Menu 'File / Import appliance'
 * Provide path to the ISO image

#### Configure VB
 * Open settings
 * Open System
  * Set RAM limit
  * Set number of CPUs
 * Open Shared folders
  * Remove existing shared folders
  * Add your shared folders for data and for code
  * Check in 'Automount'

#### Start VB

#### Connect to VB from terminal
`ssh -p 2222  vagrant@127.0.0.1 -X`
password: vagrant

#### Make symbolic links to your shared folder in your home folder
If Shared folder is called Work on the host (Mac) it will be mounted as /media/sf_Work in the guest. Thus, to make a symbolic link execute:
```
cd
ln -s /media/sf_Work work
```
#### Download and install nansat
```
cd
git clone https://github.com/nansencenter/nansat.git
cd nansat
git checkout develop
python setup.py install
```