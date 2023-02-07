# Commands to run for installing Ruby on Rails on Ubuntu
_NOTE: any commands in parentheses are optional_

`sudo apt -y install git nodejs wget gpg`  # install supporting packages

`\curl -sSL https://get.rvm.io | bash`     # download RVM

`source ~/.rvm/scripts/rvm`                # register RVM within your environment

(`rvm -v`)                                 # check RVM was installed correctly

`rvm install ruby`                         # install Ruby

(`ruby -v`)                                # check Ruby was installed correctly

`sudo apt -y install rubygems`             # install Rubygems (package manager)

(`gem -v`)                                 # check gem cmd was installed correctly

`gem update`                               # have gem update everything to latest version

`sudo apt -y install ruby-dev zlib1g-dev liblzma-dev build-essential patch`  # install more supporting packages

(`rvm gemset list`)                        # check gemsets were installed correctly

`gem install rails`                        # install Rails

(`rails -v`)                               # check rails was installed correctly

(`rails about`)

# Additional resources

[http://railsapps.github.io/installrubyonrails-ubuntu.html](http://railsapps.github.io/installrubyonrails-ubuntu.html)

[https://stackoverflow.com/a/44557636/6554056](https://stackoverflow.com/a/44557636/6554056)

[https://guides.rubyonrails.org/command_line.html#creating-a-rails-app](https://guides.rubyonrails.org/command_line.html#creating-a-rails-app)