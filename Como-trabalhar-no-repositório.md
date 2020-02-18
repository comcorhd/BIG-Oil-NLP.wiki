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


### Para integrar os componentes da ET com o repositório do BIG Oil, siga os passos a seguir:

**No arquivo `Julgamento/config.py`**

1. Mude o valor da variável `COMCORHD` para `True`

2. Na variável `REPOSITORIES`, adicione a linha a seguir entre aspas, editando seu usuário e senha (ou removendo a parte de usuário e senha, caso não seja colaborador do repositório):

    https://SeuUsername:SuaSenha@github.com/comcorhd/BIG-Oil-NLP.git

3. Na variável `VALIDAR_UD`, mude o valor para a linha abaixo (é necessário ter baixado o repositório ACDC-UD):

    VALIDAR_UD = f"{os.path.abspath(os.path.dirname(\_\_file\_\_)).rsplit('/', 1)\[0]}/ACDC-UD/validar_UD.txt"

**No arquivo `Interrogat-rio/www/cgi-bin/variables.py`**

1. Mude o valor da variável `validar_UD` para `../../ACDC-UD/validar_UD.txt`