Vagrant.configure("2") do |config|

  config.vm.box = "generic/debian12"

  config.vm.define "webserver" do |webserver|

    webserver.vm.hostname = "webserver"
    webserver.vm.network "forwarded_port", guest: 80, host: 8081
    webserver.vm.network "private_network", ip: "192.168.56.10"
   # webserver.vm.synced_folder ".", "/ansible-demo"

    webserver.vm.provider "virtualbox" do |vb|
      vb.name = "webserver"
      vb.memory = "1024"
    end
  end

  config.vm.define "control" do |control|

    control.vm.hostname = "control"
    # control.vm.network "forwarded_port", guest: 80, host: 8080
    control.vm.network "private_network", ip: "192.168.56.20"
    control.vm.synced_folder ".", "/home/vagrant/ansible-demo"

    control.vm.provider "virtualbox" do |vb|
      vb.name = "control"
      vb.memory = "1024"
    end
  end
end
