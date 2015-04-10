# Overview
# Architecture

# Repositories
## Core
This repository contains plugin engine and API. It implements scheduling logic and ssh connections to the managed servers. 

When it is ran without any plugin, it is just a server repository. When it is ran with plugins, it is a plugin repository too and use them to find informations about servers and archiving difference since the last execution.

### Running
Kheo-core uses MongoDB to store servers so, at first, you need to run a mongo server on which kheo-core will connect to.
Then you can create a configuration file where you want. Sample configuration files can be found in kheo-core/config.
If you want to build the application by yourself, you need maven to build it by running 'mvn package' in a terminal, inside the directory containing pom.xml file (kheo-core/kheo-api). Then, you will have the archive file kheo-api.jar in target directory (kheo-core/kheo-api/target).
Finally, you can run application with java -jar kheo-api.jar server <your_config_file.yml>

### Testing
For now, there are only functional tests that run against kheo-core. They are written in cucumber (ruby) and test the software in a "black box" way.
To run them, you need ruby 1.9 on your machine (rbenv will help you!) and Bundler (gem install bundler). Then you run 'bundle install' in kheo-core/kheo-tests directory and you can test with 'cucumber' command.
Note that some tests check ssh connection to a server, thus you need a sshd listening at localhost:22222.

## Plugins
This repository contains some plugins to detect network configurations, operating system informations or processes execution informations. They are just samples that you can use or not.

Implementing a plugin consists to:
- Write one or more class that extends ServerProperty, it is a POJO that describe some properties about a server.
- Write a class that implements KheoPlugin<MyServerProperty>, it is your plugin implementation that provide your components.
- Write a class that extends AbstractEventGenerator<MyServerProperty>, you have to override generateSpecificEvents method. This method receives two arguments provided by kheo-core : the first is a list of precedents states of the ServerProperty your plugin work with (MyServerProperty), the second is a list of discovered states of the ServerProperty your plugin work with (MyServerProperty). When you implement this method, you have to provide the business logic that detects changes between the two lists and generate your own events (if you want). 
- Write a class that extends AbstractSshCommand<List<MyServerProperty>>, which implements concerns about command to execute on remote servers and result parsing logic.

And that's it, you provide a plugin, a set of properties the plugin can work with, an SSH command that will detect state of properties, and an event generator that build events tracing the lifetime of the properties. Kheo-core will persist them to its database and expose them through its REST API.

## Web
Kheo-web is an Angular web application that consumes kheo-core API. 

The following parts are available in servers section of the application:
- Server list: In this section, you can see global informations about the servers (those you submit when you create the server plus connectivity and state).
- Server details: In this section, the application first lists available plugins then retrieve server details about the available plugins. The detailed view is dynamically built function of available plugins. The same rules apply for creation / edition view.

## Deployments
This repository contains some deployments scenarii of Kheo on Vagrant machines or Docker containers. 

In the section vagrant, there are two sample scenarii, provisioned with Ansible (playbooks are provided):
- All in one: it is an all in one installation with database, core and web applications on the same machine.
- Simple: It is a simple installation with database, core and web application each on a different machine.
You can run theses example executing 'vagrant up' in the sample directory (where you can find a Vagrantfile).

In the section docker, there is only one scenario, which is very similar to the 'simple' sample in vagrant section, but running components in docker containers. Fig is used as a Docker orchestrator and builds everything you need to have a running Kheo. Just run 'fig up' in the docker directory.
Note that you need docker and fig to run it.
