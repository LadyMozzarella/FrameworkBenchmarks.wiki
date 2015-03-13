[Setup a development environment](https://github.com/LadyMozzarella/FrameworkBenchmarks/wiki/Development-Environment), typically by using a remote server dedicated to this project or by using a virtual machine. 

Here's a short example: 
    
```bash
# Clone the project, then move into the right directory 
$ cd ~/FrameworkBenchmarks/deployment/vagrant-development
# Turn on the VM. Takes at least 20 minutes
$ vagrant up
# Enter the VM, then run a test
$ vagrant ssh
vagrant@TFB-all:~$ cd ~/FrameworkBenchmarks
vagrant@TFB-all:~/FrameworkBenchmarks$ toolset/run-tests.py --install server --mode verify --test beego
```

Then enable [Travis-CI](https://travis-ci.org) on your project fork, so that any commits you send to Github are automatically verified for correctness (e.g. meeting all [benchmark requirements](https://github.com/LadyMozzarella/FrameworkBenchmarks/wiki/Framework-Tests#requirements)). 
This is as simple as going to travis-ci.org, using the `Log in with Github` button, and enabling Travis-CI for your fork. When your development is done and your changes pass the Travis-CI verification, submit a pull request with confidence that it can be merged quickly. 

When adding a new framework or new test to an existing framework, please follow these steps:

* Update/add a [benchmark_config](https://github.com/LadyMozzarella/FrameworkBenchmarks/wiki/Framework-Benchmark-Config-File)
* Update/add a [setup file](https://github.com/LadyMozzarella/FrameworkBenchmarks/wiki/Framework-Setup-File)
* Update/add an [install.sh file](https://github.com/LadyMozzarella/FrameworkBenchmarks/wiki/Framework-Install-File)
* When creating a database test, use the table/collection `hello_world`. Our database setup scripts are stored inside the `config/` folder if you need to see the database schema

### Testing on both Windows and Linux

If your framework and platform can execute on both Windows and Linux, we encourage you to specify tests for both operating systems.  This increases the amount of testing you should do before submitting your pull-request, however, so we understand if you start with just one of the two. Travis-CI cannot automatically verify Windows-based tests, and therefore you should verify your code manually. 

The steps involved are:

* Assuming you have implemented the Linux test already, add a new test permutation to your `benchmark_config` file for the Windows test.  When the benchmark script runs on Linux, it skips tests where `os` in `Windows` and vice versa. 
* Add the necessary tweaks to your [setup file](#setup-files) to start and stop on the new operating system.  See, for example, [the script for Go](frameworks/Go/go/setup.py).
* Test on Windows and Linux to make sure everything works as expected.