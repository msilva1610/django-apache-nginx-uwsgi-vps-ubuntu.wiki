## Vangrantfile utilizado no curso

```vagrantfile
# -*- mode: ruby -*-
# vi: set ft=ruby :

VAGRANTFILE_API_VERSION = '2'.freeze
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  # config.vm.synced_folder "D:/Arquivos/devops/vagrant/djangoserver", "/home/vagrant/share", nfs:true

  config.vm.box = 'ubuntu/trusty64'
  config.vm.define :srvdjango01 do |srvdjango01_config|
    # config.vm.network :forwarded_port, guest: 3308, host: 3308
    srvdjango01_config.vm.hostname = 'srvdjango01'
    srvdjango01_config.vm.network :private_network,
                         ip: '192.168.10.10'
    # config.vm.provision :shell, path: "boot.sh"
  end
end
```