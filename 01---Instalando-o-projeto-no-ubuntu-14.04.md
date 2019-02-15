## Notas da instalação do projeto no Ubuntu 14.04

## Comandos ...

### Atualizando o sistema operacional
```
sudo apt-get update -y && sudo apt-get upgrade -y
```

Atualizar o repositório que possui python3.6

```
sudo add-apt-repository ppa:deadsnakes/ppa
```

Atualizar a lista de aplicativos do novo repositório
```
sudo apt-get update -y
```

Instalar o python 3.6
```
sudo apt-get install python3.6 -y
```

Remove o symbolic link do antigo python3
```
sudo rm /usr/bin/python3
```

Após remoção do symbolic link, recriar apontando para a nova versão do python
```
sudo ln -s /usr/bin/python3.6 /usr/bin/python3
```

Instalar python virtual env versão correta
```
sudo apt-get install python3.6-venv
```

Criar o virtual env
```
python -m venv venv
```