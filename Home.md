__TechEmpower Framework Benchmarks__ is a performance comparison of many web application frameworks executing fundamental tasks such as JSON serialization, database access, and server-side template composition. Each framework is operating in a realistic production configuration. Results are captured on Amazon EC2 and on physical hardware. The project is still evolving, and as it does so, the [GitHub repository](https://github.com/TechEmpower/FrameworkBenchmarks) for the project is turning into a showcase of sorts for each framework's best-practices.

_Note: We're using the word "framework" loosely to refer to platforms, micro-frameworks, and full-stack frameworks._

In a [March 2013 blog entry](https://www.techempower.com/blog/2013/03/28/frameworks-round-1/), we published the results of comparing the performance of several web application frameworks executing simple but representative tasks: serializing JSON objects and querying databases. Since then, community input has been tremendous. We—speaking now for all contributors to the project—have been regularly updating the test implementations, expanding coverage, and capturing results in semi-regular updates that we call "rounds."

[Read more and see the latest results of our tests on Amazon EC2 and physical hardware](http://www.techempower.com/benchmarks/). 

Join in the conversation at our 
[Google Group](https://groups.google.com/forum/?fromgroups=#!forum/framework-benchmarks), 
or chat with us on [Freenode](https://freenode.net/faq.shtml#whatwhy) at `#techempower-fwbm`. 

# How do I contribute updates or new frameworks?

[Setup a development environment](deployment), typically by using a 
remote server dedicated to this project or by using a virtual machine. 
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

Then enable Travis-CI on your project fork, so that any commits you send
to Github are automatically verified for correctness (e.g. meeting all 
[benchmark requirements](http://www.techempower.com/benchmarks/#section=code)). 
This is as simple as going to travis-ci.org, using the 
`Log in with Github` button, and enabling Travis-CI for your fork.
When your development is done and your changes pass the Travis-CI verification,
submit a pull request with confidence that it can be merged quickly. 

# How do I run the benchmark myself? 

If you plan to run the benchmark and compare results, you need to run in *benchmark* 
mode. We recommend having a minimum of three distinct computers with a fast network 
connection in between, all of which you should be comfortable installing a large amount
of additional software on. One of these computers (the `app server`) must have passwordless
SSH access to the other two ([search Google for help](https://www.google.com/#hl=en&q=passwordless%20SSH%20access), yielding references such as these: [article 1](http://hortonworks.com/kb/generating-ssh-keys-for-passwordless-login/) [article 2](http://superuser.com/questions/336226/how-to-ssh-to-localhost-without-password) [article 3](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)), and on every computer 
you will need to have passwordless sudo access ([Google for help](https://www.google.com/#hl=en&q=passwordless%20sudo)).
Once you have cloned our repository, run `toolset/run-tests.py --help` for detailed help
on running in *benchmark* mode. 

If you wish to benchmark on Amazon EC2, see [our scripts](deployment/vagrant-production) for 
launching a benchmark-ready Amazon environment. 

If you are not an expert, please ensure your setup can run in *verify* mode before 
attempting to run in *benchmark* mode. 

