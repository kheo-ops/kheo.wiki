# Overview
# Architecture

# Repositories
## Core
This repository contains plugin engine and API. It implements scheduling logic and ssh connections to the managed servers. 

When it is ran without any plugin, it is just a server repository. 

When it is ran with plugins, it is a plugin repository too and use them to find informations about servers and archiving difference since the last execution.

## Plugins
This repository contains some plugins to detect network configurations, operating system informations or processes execution informations. They are just samples that you can use or not.

## Web
## Deployments

