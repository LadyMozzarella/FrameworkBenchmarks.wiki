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

# Project Overview 

The full benchmark requires at least three computers:

* `app server`: The computer that your framework will be launched on.
* `load server`: The computer that will generate client load. Also known as the `client machine`.
* `database server`: The computer that runs all the databases. Also known as the `DB server`.

This codebase (`TechEmpower/FrameworkBenchmarks` aka `TFB`) must be run on 
the `app server`. The codebase contains a number of `framework directories`, each 
of which contains one or more `framework test implementations`. While our current setup has 
many directories, we are working to consolidate related code into fewer directories  
with more tests per directory. 

When run, `TFB` will: 
* select which framework tests are to be run based on command-line arguments you provide
* install the necessary software (both on the `app server` and other servers)
* launch the framework
* access the urls listed in [the requirements](http://www.techempower.com/benchmarks/#section=code) and verify the responses
* launch the load generation software on the `load server`
* gather the results
* halt the framework

## Configuration File Usage

TFB takes a large number of command-line arguments, and it can become tedious to 
specify them repeatedly. We recommend you create a `benchmark.cfg` file by 
copying the example `benchmark.cfg.example` file and modifying as needed. 
See `toolset/run-tests.py --help` for a description of each flag. 

For running in *verify* mode, you can set the various hosts to `localhost`. 
For running in *benchmark* mode, you will need all of the servers' IP addresses.

Note: environment variables can also be used for a number of the arguments.

## Installation Basics

In order for SSH to work appropriately, the user on **each machine** will need to be 
set up to have passwordless sudo access.

**Setting up the `user`**

```bash
sudo vim /etc/sudoers
```

You will need to change the line that reads `%sudo   ALL=(ALL:ALL) ALL` to 
`%sudo   ALL=(ALL:ALL) NOPASSWD: ALL`. You should be able to exit your shell, ssh 
back in and perform `sudo ls` without being prompted for a password.

**NOTE** Again, you will have to do this on every machine: server, database, client.

**Setting up SSH**

You will need to also be able to SSH onto each of the 3 machines from any of the
3 machines and not be prompted for a password. We use an identity file and authorized_keys
file to accomplish this.

```bash
ssh-keygen -t rsa
```

This will prompt you for various inputs; leave them all blank and just hit 'enter'.
Next, you will want to allow connections identified via that key signature, so add
it to your authorized keys.

```bash
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Next, you will need these exact same files to exist on the other 2 machines.
If you properly set up your user account on all 3 machines, then this will not prompt
you for a password (if it does, go back to "Setting up the `user`" and fix it).

```bash
# Export some variables so you can copy/paste the rest.
export TFB_SERVER_USER=[your server user]
export TFB_SERVER_HOST=[your server ip]
export TFB_DATABASE_USER=[your database user]
export TFB_DATABASE_HOST=[database ip]
export TFB_CLIENT_USER=[your client user]
export TFB_CLIENT_HOST=[client ip]
# Set up the database machine for SSH
cat ~/.ssh/id_rsa.pub | ssh $TFB_DATABASE_USER@$TFB_DATABASE_HOST 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
scp ~/.ssh/id_rsa $TFB_DATABASE_USER@$TFB_DATABASE_HOST:~/.ssh/id_rsa
scp ~/.ssh/id_rsa.pub $TFB_DATABASE_USER@$TFB_DATABASE_HOST:~/.ssh/id_rsa.pub
# Set up the client machine for SSH
cat ~/.ssh/id_rsa.pub | ssh $TFB_CLIENT_USER@$TFB_CLIENT_HOST 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
scp ~/.ssh/id_rsa $TFB_CLIENT_USER@$TFB_CLIENT_HOST:~/.ssh/id_rsa
scp ~/.ssh/id_rsa.pub $TFB_CLIENT_USER@$TFB_CLIENT_HOST:~/.ssh/id_rsa.pub
```

Now, test it all out, you should be able to execute all of the following without
being prompted for a password. **NOTE** The first time you SSH to these machines
(read: in this step) you will be prompted to accept the signature - do it.

```bash
# Test your database SSH setup
ssh $TFB_DATABASE_HOST
# Accept the signature
# You are connected to the database machine!
sudo ls
# This should NOT prompt for a password and list the directory's contents
# If this is not true, go back to "Setting up the `user`" and fix it
exit
# Test your client SSH setup
ssh $TFB_CLIENT_HOST
# Accept the signature
# You are connected to the client machine!
sudo ls
# We also need to test that we can SSH back to the server machine
ssh [enter your server ip again]
# Accept the signature
# You are connected to the server machine!
sudo ls
# If this works, you are golden!
exit
# Back on client
exit
# Back on initial ssh connection to server machine
```

Last, the benchmarks require that every framework test be run under a different
user than the one who executes the `run-tests.py` script. Creating a `runner_user` named "testrunner" is simple:

```bash
# Change this value to whatever username you want
export RUNNER=testrunner
# Get your primary user
export ME=$(id -u -n)
# Create the new testrunner user
sudo useradd $RUNNER
# Give him a home dir
sudo mkdir /home/$RUNNER
# Make testrunner the owner of his home dir
sudo chown $RUNNER:$RUNNER /home/$RUNNER
# Add the testrunner user to every group that the travis user is in
sudo sed -i 's|:'"$ME"'|:'"$ME"','"$RUNNER"'|g' /etc/group
# Add the testrunner user to the travis group specifically
sudo sed -i 's|'"$ME"':x:\(.*\):|'"$ME"':x:\1:'"$RUNNER"'|g' /etc/group
# Add the travis user to the testrunner group
sudo sed -i 's|'"$RUNNER"':x:\(.*\):|'"$RUNNER"':x:\1:'"$ME"'|g' /etc/group
# Add testrunner to the sudoers group
echo "$RUNNER ALL=(ALL:ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers
# Set the default shell for testrunner to /bin/bash
sudo sed -i 's|/home/'"$RUNNER"':.*|/home/'"$RUNNER"':/bin/bash|g' /etc/passwd
```

**Setting up prerequisites**

The suite requires that a few libraries and applications are installed in order to run.
First, clone our repository.

```bash
git clone https://github.com/TechEmpower/FrameworkBenchmarks.git
cd FrameworkBenchmarks
source toolset/setup/linux/prerequisites.sh
sudo apt-get install -y python-pip
sudo pip install -r config/python_requirements.txt
```

To install TFB components onto the various servers, you must provide
basic login details for each server (e.g. usernames, IP addresses, 
private key files). While these details can all be passed 
using command line flags, it's easier to use a configuration 
file and avoid having huge flag lists in your commands. 

```bash
cp benchmark.cfg.example benchmark.cfg
vim benchmark.cfg
```

You will need to change, at a minimum, the following:

* `client_host` Set this to the IP address of your client machine
* `client_identity_file` Set to `/home/[username]/.ssh/id_rsa`
* `client_user` Set to your username
* `runner_user` Set to your runner's username
* `database_host` Set this to the IP address of your database machine
* `database_identity_file` Set to `/home/[username]/.ssh/id_rsa`
* `database_user` Set to your username
* `server_host` Set this to the IP address of your server machine

At this point, you should be ready to install the suite.

We use the `--install-only` flag in our examples to 
prevent launching tests at this stage. All of these commands 
should be run from the `app server` - it will SSH into other
hosts as needed. For more information on how TFB installation 
works, see [here](deployment). 

**Setting up the `load server`**

```bash
toolset/run-tests.py --install client --install-only
```

**Setting up the `database server`**

```bash
toolset/run-tests.py --install database --install-only
```

**Setting up the `app server`**

At this point, you should be able to run a benchmark of the entire
suite or selectively run individual benchmarks. Additionally, you
can test your setup by running a verification on one of the stable
frameworks. Since we wrote it, we tend to test with `gemini`:

```bash
toolset/run-tests.py --mode verify --test gemini
```

You can find the results for this verification step under the directory:
`results/ec2/latest/logs/gemini`. There should be an `err` and an `out`
file.

You can choose to selectively install components by using the 
`--test` and `--exclude` flags. 

```bash
# Install just the software for beego (as an example)
toolset/run-tests.py --install server --test beego --verbose --install-only

# Install all php software but php-fuel (as another example)
toolset/run-tests.py --install server --test php* --exclude php-fuel --verbose install-only

# Install *all* framework software. Expect this to take hours!
# If running on a remote server, use `screen` or `tmux` or `nohup` to 
# prevent the installation from being terminated if you are disconnected
$ toolset/run-tests.py --install server --verbose --install-only
```

## Listing Tests

You can easily list all available tests

```bash
$ toolset/run-tests.py --list-tests
activeweb
activeweb-raw
aspnet
aspnet-jsonnet
aspnet-mongodb-raw
aspnet-mono
aspnet-mono-jsonnet
aspnet-mono-mongodb-raw
<snip>
```

## Running Tests

There are a number of options that can be specified: 

```bash
# Run a verification for test beego
$ toolset/run-tests.py --test beego --mode verify

# Run the default benchmark for the beego test
$ toolset/run-tests.py --test beego

# Specify which test types are run during benchmark
$ toolset/run-tests.py --test beego --type json
$ toolset/run-tests.py --test beego --type db
$ toolset/run-tests.py --test beego --type fortune

# Specify a number of options for how the load is generated
$ toolset/run-tests.py --test beego --max-concurrency 24 --max-threads 24 --duration 20 --max-queries 200

# Run a tiny benchmark
$ toolset/run-tests.py --test beego --max-threads 2 --max-concurrency 2 
```

## Finding output logs

Logs file locations use the format `results/ec2/latest/logs/wt/err.txt`. 
The general structure is `results/<run name>/<timestamp>/logs/<test name>/<file>`
You can use the `--name` flag to change the `<run name>`
If you re-run the same test multiple times, you will get a different folder
for each `<timestamp>`, although the `latest` folder will be kept up to date. 
The `<test name>` is simply the name of the test type you ran, and `<file>` is either `out.txt`
or `err.txt` (these are the `logout` and `logerr` arguments passed into each 
`setup.py` file. 


Note: If you're looking for logs from our official benchmark rounds, see 
[Round 9](https://github.com/TechEmpower/TFB-Round-9) and 
[Round 8](https://github.com/TechEmpower/TFB-Round-8)


# Contribution Guidelines

The community has consistently helped in making these tests better, and we welcome any 
and all changes. These guidelines prevent us from having to give repeated feedback on 
the same topics: 

* **Use specific versions**: If you're updating any software or dependency, please be 
specific with the version number. Also, update the appropriate `README` to reflect 
that change. Don't rely on the package manager to deliver a specific version, apt 
consistently returns different versions on Ubuntu 12.04 vs 14.04.
* **Rope in experts**: If you're making a performance tweak, our team may not be 
able to verify your code--we are not experts in every language. It's always helpful 
to ping expert users and provide a basic introduction on their credentials. If you 
are an expert that is willing to be pinged occasionally, please add yourself to 
the appropriate test README files. 
* **Use a personal Travis-CI account**: This one is mainly for your own sanity. Our 
[main Travis-CI](https://travis-ci.org/TechEmpower/FrameworkBenchmarks) can occasionally
become clogged with so many pull requests that it takes a day to finish all the 
builds. If you create a fork and enable Travis-CI.org, you will get your own 
build queue. This means 1) only your commits/branches are being verified, so there is 
no delay waiting for an unrelated pull request, and 2) you can cancel unneeded items. 
This does not affect our own Travis-CI setup at all - any commits added to a pull 
request will be verifed as normal. 
* **Read the README**: We know that's cliche. However, our toolset drags in a lot of 
different concepts and frameworks, and it can really help to read the README's, such 
as this one, the one inside the `toolset/` directory, and the ones inside specific 
framework directories
* **Use the Development Virtual Machine**: Our Vagrant scripts can setup a VM for you
that looks nearly identical to our test environment. This is even better than relying
on the Travis-CI verification, and you are strongly encouraged to use this. See 
the [deployment directory](deployment) for specifics

---

# Adding Frameworks or Tests

When adding a new framework or new test to an existing 
framework, please follow these steps:

* Update/add a [benchmark_config](#the-benchmark_config-file)
* Update/add a [setup file](#setup-files)
* Update/add an [install.sh file](#install-file)
* (Optional) Update/add a [bash_profile.sh file](#bash-environment-file)
* When creating a database test, use the table/collection `hello_world`. 
  Our database setup scripts are stored inside the `config/` folder if 
  you need to see the database schema

### Testing on both Windows and Linux

If your framework and platform can execute on both Windows and Linux, we 
encourage you to specify tests for both operating systems.  This increases the 
amount of testing you should do before submitting your pull-request, however, 
so we understand if you start with just one of the two. Travis-CI cannot 
automatically verify Windows-based tests, and therefore you should verify 
your code manually. 

The steps involved are:

* Assuming you have implemented the Linux test already, add a new test 
permutation to your `benchmark_config` file for the Windows test.  When 
the benchmark script runs on Linux, it skips tests where `os` in `Windows`
and vice versa. 
* Add the necessary tweaks to your [setup file](#setup-files) to start and 
stop on the new operating system.  See, for example, 
[the script for Go](frameworks/Go/go/setup.py).
* Test on Windows and Linux to make sure everything works as expected.
