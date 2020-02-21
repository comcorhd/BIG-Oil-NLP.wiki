# Como trabalhar no repositório

## Como começar a editar o corpus com Windows 10

Como instalar o Ubuntu dentro do sistema Windows:

- [Ubuntu - Microsoft Store](https://www.microsoft.com/pt-br/p/ubuntu/9nblggh4msv6)

- [Ativando o WSL](https://docs.microsoft.com/pt-br/windows/wsl/install-win10)

Depois da instalação, atualize o Ubuntu com os seguintes comandos:

    $ sudo apt update

    $ sudo apt upgrade

Para executar programas do Linux depois de instalado o Ubuntu no Windows, instale o Xming:

- [Xming](https://sourceforge.net/projects/xming/)


## Integração com a ET

Para editar o corpus via ET, é necessário utilizar um sistema baseado em Ubuntu e baixar o repositório de dependências [ACDC-UD](https://github.com/alvelvis/ACDC-UD) e a [ET: uma Estação de Trabalho para revisão, edição e avaliação de corpora anotados](http://comcorhd.letras.puc-rio.br/ET) na mesma pasta onde está este repositório (BIG-Oil-NLP).

Para baixar este repositório e as dependências do ACDC-UD, utilize os comandos:

    $ git clone https://github.com/comcorhd/BIG-Oil-NLP.git

    $ git clone https://github.com/alvelvis/ACDC-UD.git
    
Para baixar a ET, veja os comandos em:

1. https://github.com/alvelvis/Interrogat-rio

2. https://github.com/alvelvis/Julgamento
