Host: www.disclosed.ca   (careful, disclosed.ca points to another IP. redirection?)

Using Capistrano 3

    git push origin master
    bundle exec cap production deploy


Log of commands that were run during the initial deployment setup

```
curl -sSL https://get.rvm.io | bash -s stable
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
curl -sSL https://get.rvm.io | bash -s stable
source /home/deploy/.rvm/scripts/rvm
rvm requirements
rvm install 2.1.2
rvm use 2.1.2 --default
rvm rubygems current
gem install rails --no-ri --no-rdoc -V
gem install bundler --no-ri --no-rdoc -V
ls
rm -rf apps
ls
cd disclosed/
ls
cd shared
ls
cd config
ls
vim database.yml
sudo apt-get install postgresql postgresql-contrib libpq-dev
sudo su - postgres
ls
cd ../../
ls
cd releases/
ls
cd 20150410070924/
bin/rake db:create RAILS_ENV=production
sudo rm /etc/nginx/sites-enabled/default
sudo ln -nfs /home/deploy/disclosed/current/config/nginx.conf
ls
cat nginx.conf
sudo ln -nfs /home/deploy/disclosed/current/config/nginx.conf /etc/nginx/sites-enabled/disclosed
sudo service nginx restart
ls
cd current
cd log
ls
cat production.log
cd ..
ls
cd ../
ls
cd ..
sudo service nginx restart
ps ax
ls
cd current
ls
bundle exec rails s -e production
ls
cd log
ls
cat production.log
cat puma.error.log
cat puma.access.log
bundle exec pumactl -S /home/deploy/disclosed/shared/tmp/sockets/disclosed-puma.sock restart
bundle exec pumactl -S /home/deploy/disclosed/shared/tmp/sockets/disclosed-puma.sock
bundle exec pumactl -S /home/deploy/disclosed/shared/tmp/sockets/disclosed-puma.sock status
ps ax
kill 5051
ps ax
export
cd ~
vim .bash_profile
ls
cd disclosed/
ls
cd current
ls
cat log/puma.access.log
echo $SECRET_KEY_BASE
exit
ls
cd disclosed/
ls
cd current
ls
cd config
ls
cd environments/
ls
vim production.rb
cd ..
ls
vim secrets.yml
cd disclosed/
ls
cd current
ls
cd ..
cd shared
ls
cat puma.rb
cd ..
ls
cd current
ls
cd config
ls
cat puma.rb
ls
cd /var/log/upstart
ls
cat puma-manager.log
ls
cd disclosed/
ls
cd current
bundle exec rails s -e production
exit
cd disclosed/
cd current
ls
bundle exec rails s
bundle exec rails s -e production
ls
cd config
ls
cp secrets.example.yml secrets.yml
cd ..
bundle exec rails s -e production
source ~/.bash_login
bundle exec rails s -e production
ls
vim config/secrets.yml
ls
cd ..
cd current
ls
cd config
ls

```