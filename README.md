# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

* Ruby version

* System dependencies

* Configuration

* Database creation

* Database initialization

* How to run the test suite

* Services (job queues, cache servers, search engines, etc.)

* Deployment instructions

* ..

sudo apt update
sudo apt upgrade -y

// For normal connection to server

  config.force_ssl = false
  sudo ./bin/rails s -b 0.0.0.0  -p 80

// For secure connection over the server

mkcert computationalfinance.edu localhost 127.0.0.1 ::1


docker build -t my-rails8-app:latest .
docker run -e "SECRET_KEY_BASE=" -p 3000:3000 -it my-rails8-app:latest


