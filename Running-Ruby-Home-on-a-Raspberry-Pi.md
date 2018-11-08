Running Ruby Home on a Raspberry Pi is straightforward. These instructions have been tested on a Raspberry Pi B+ with Raspbian.

### Update apt-get
```sh
sudo apt-get update
```

### Install dependencies
```sh
sudo apt-get install bison build-essential git libavahi-compat-libdnssd-dev libreadline6 libreadline6-dev libsodium-devlibssl-dev libyaml-dev zlib1g zlib1g-dev
```

### Install rbenv
```sh
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
```

```sh
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
```

```sh
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
```

### Install latest ruby version ruby
```sh
rbenv install $(rbenv install -l | grep -v - | tail -1)
rbenv global $(rbenv install -l | grep -v - | tail -1)
rbenv rehash
```

### Install Ruby Home 

```sh
gem install ruby_home
```