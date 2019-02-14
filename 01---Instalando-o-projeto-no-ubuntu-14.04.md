## Notas da instalação do projeto no Ubuntu 14.04

## Comandos ...

### Atualizando o sistema operacional
```
sudo apt-get update
```

### Instalando o git

```
sudo apt-get install git -y
```
### Instalando o python virtual-venv. 

Está etapa apresentou problemas nas tentativas anteriores e motivou a escrita desse wi-ki.

```
sudo apt-get install python3.4-venv
```
### Resolvendo problema da instalação do Pillow

Foram várias tentativas de comandos, conforme o history abaixo. 

```
   31  sudo apt-get install gcc python-dev
   32  pip install pillow==5.3.0
   33  sudo apt-get install gcc python3.4-dev
   34  pip install pillow==5.3.0
   35  pip install pillow
   36  sudo apt-get install libjpeg-dev
   37  pip install pillow==5.3.0
   38  sudo apt-get install build-essential autoconf libtool pkg-config python-opengl python-imaging python-pyrex python-pyside.qtopengl idle-python2.7 qt4-dev-tools qt4-designer libqtgui4 libqtcore4 libqt4-xml libqt4-test libqt4-script libqt4-network libqt4-dbus python-qt4 python-qt4-gl libgle3 python-dev libssl-dev
   39  pip install pillow==5.3.0
```
### Acredito que foi resolvido na ultima instalação
link: https://stackoverflow.com/questions/26053982/setup-script-exited-with-error-command-x86-64-linux-gnu-gcc-failed-with-exit


```
sudo apt-get install build-essential autoconf libtool pkg-config python-opengl python-imaging python-pyrex python-pyside.qtopengl idle-python2.7 qt4-dev-tools qt4-designer libqtgui4 libqtcore4 libqt4-xml libqt4-test libqt4-script libqt4-network libqt4-dbus python-qt4 python-qt4-gl libgle3 python-dev libssl-dev
```
