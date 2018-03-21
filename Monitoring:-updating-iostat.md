As part of monitoring the test environment we'd like to use `iostat` and be able to capture the output in a format that's easy to parse and process. The current codebase of the opensource project has an option to specify the output format. For us JSON seems most suitable at the moment since it neatly structures the various types of information and we know how to parse JSON generally.

Here's a command-line snippet that can be used to checkout, prepare, build and install `iostat`. You may need to revise this especially if you're reading this months or even years later than I wrote this.

```
# Installing the current iostat

cd
git clone https://github.com/sysstat/sysstat.git
cd sysstat
sudo rpm --import http://linuxsoft.cern.ch/cern/slc6X/x86_64/RPM-GPG-KEY-cern
sudo wget -O /etc/yum.repos.d/slc6-devtoolset.repo http://linuxsoft.cern.ch/cern/devtoolset/slc6-devtoolset.repo

sudo yum install devtoolset-2 -y && scl enable devtoolset-2 bash

./configure
make 
sudo make install

# Check it works
iostat -t -o JSON

```