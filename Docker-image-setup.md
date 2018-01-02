If we want to test `daru-view` in isolated linux system, then docker is good option for us.

Let's setup an Ubuntu OS and install `daru-view` and its development dependencies:  

### Dockerfile 

```
FROM ubuntu

# in case need to download something
RUN apt-get update  && apt-get install -y wget && rm -rf /var/lib/apt/lists/*

# to clone from git
RUN apt-get update && apt-get install -y git

# gem
RUN apt-get update && apt-get install -y rubygems

# nokogiri gem install error , fixed via these commands:
RUN apt-get update && apt-get install -y ruby`ruby -e 'puts RUBY_VERSION[/\d+\.\d+/]'`-dev

RUN apt-get install -y build-essential patch ruby-dev zlib1g-dev liblzma-dev

# install bundler
RUN gem install bundler

# install ruby gem daru-view and it's dependencies
RUN gem install daru-view

```
-------------

### create docker image

1. create a image named my-ubuntu : `docker build -t my-ubuntu .`
2. run the image and go into ubuntu os installed daru-view : ` docker run -it my-ubuntu /bin/bash`
3. You can clone the repo using `git clone https://github.com/SciRuby/daru-view` and do development things
e.g. `bundle install`, `bundle exec rspec` , `bundle exec rubocop`.
----------