# Chosen OS

* CentOS 6.8 x86_64
 * minimal installation
 * with EPEL
 * without SCL (becauseof a conflict on nodejs)

# Chosen versions

* Ruby 2.3.1
* Rails 5.0.0.1

# Steps
## for root

    # yum install gcc openssl-devel readline-devel zlib-devel
    # yum install sqlite-devel
    # yum install nodejs
    # yum install gcc ImageMagick-devel

## for each users

    $ git clone https://github.com/rbenv/rbenv.git ~/.rbenv
    $ git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
    $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/_enable_rbenv
    $ echo 'eval "$(rbenv init -)"' >> ~/_enable_rbenv
    $ source ~/_enable_rbenv
    $ rbenv install 2.3.1
    $ rbenv global 2.3.1
    $ gem update --system
    $ gem install rails --no-rdoc --no-ri

## to check

    $ rails new helloworld
    $ cd helloworld
    $ rails server -b 0.0.0.0

# Memo

* sqlite-devel is required on 'bundle install' in 'gem install rails'
* nodejs is required on 'rails server'
* other devel rpms are required on 'rbenv install'
* no error occurs around ffi without libffi-devel
* ImageMagick-devel may be used in later stage of this project

# to create user

operate by root

## template

    # groupadd -g 1001 <username>
    # useradd -u 1001 -g <username> -m <username>
    # passwd <username>

## sample for linda 

    # groupadd -g 1001 linda
    # useradd -u 1001 -g linda -m linda
    # passwd linda
