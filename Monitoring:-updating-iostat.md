As part of monitoring the test environment we'd like to use `iostat` and be able to capture the output in a format that's easy to parse and process. The current codebase of the opensource project has an option to specify the output format. For us JSON seems most suitable at the moment since it neatly structures the various types of information and we know how to parse JSON generally.

Here's a command-line snippet that can be used to checkout, prepare, build and install `iostat`. You may need to revise this especially if you're reading this months or even years later than I wrote this.

```
# If necessary, install git
sudo yum install -y git

# Clone the package containing iostat from it's home on github

cd
git clone https://github.com/sysstat/sysstat.git
cd sysstat
```
The following are needed on older distros. 
```
sudo rpm --import http://linuxsoft.cern.ch/cern/slc6X/x86_64/RPM-GPG-KEY-cern
sudo wget -O /etc/yum.repos.d/slc6-devtoolset.repo http://linuxsoft.cern.ch/cern/devtoolset/slc6-devtoolset.repo
```

```
sudo yum install devtoolset-2 -y && scl enable devtoolset-2 bash
````
or on newer linux distributions e.g. Amazon Linux 2
```
sudo yum install gcc
```

Then we can build, install and test the new version is installed OK
```
./configure
make 
sudo make install

# Check it works
iostat -t -o JSON

```

Note: you may need to disconnect and reconnect to the instance for `iostat` to be updated for your terminal (ssh) session.

Thank you to the following gist that enabled me to install a newer gcc than the default package on Centos 6.9 https://gist.github.com/stephenturner/e3bc5cfacc2dc67eca8b