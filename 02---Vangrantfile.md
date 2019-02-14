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

### Mensagem de warining apos a instalação

```
_____________________________________________________________________
WARNING! Your environment specifies an invalid locale.
 This can affect your user experience significantly, including the
 ability to manage packages. You may install the locales by running:

   sudo apt-get install language-pack-pt
     or
   sudo locale-gen pt_BR.UTF-8

To see all available language packs, run:
   apt-cache search "^language-pack-[a-z][a-z]$"
To disable this message for all users, run:
   sudo touch /var/lib/cloud/instance/locale-check.skip
_____________________________________________________________________
```

Resolvido aplicando o comando:
```
sudo apt-get install language-pack-pt
```

