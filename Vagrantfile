# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|

  config.vm.define "web" do |web|
    web.vm.hostname = "web-vm"
    web.vm.box = "bento/ubuntu-24.04"
    web.vm.box_version = "202510.26.0"

    web.vm.provider "virtualbox" do |vb|
      vb.gui = true
      vb.memory = 2048
      vb.cpus = 3
    end

    web.vm.network "private_network", ip: "192.168.56.10"
    web.vm.network "forwarded_port", guest: 3000, host: 3000
    web.vm.network "forwarded_port", guest: 3443, host: 3443
    web.vm.synced_folder ".", "/vagrant", type: "virtualbox"

    
    web.vm.provision "shell", inline: <<-SHELL
  
    SHELL
  end

  # config.vm.define "db" do |db|
  #   db.vm.hostname = "db-vm"
  #   db.vm.box = "bento/ubuntu-24.04"
  #   db.vm.box_version = "202510.26.0"

  #   db.vm.provider "virtualbox" do |vb|
  #     vb.gui = true
  #     vb.memory = 1024
  #     vb.cpus = 2
  #   end

  #   db.vm.network "private_network", ip: "192.168.56.11"
  #   db.vm.network "forwarded_port", guest: 3306, host: 3306
  #   db.vm.provision "shell", inline: <<-SHELL
     
  #   SHELL
  # end
end
