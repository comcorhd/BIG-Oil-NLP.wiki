## Adicionando novos arquivos ao repositório

### Anotando-os com o UDPipe

Anotar com o UDPipe e redirecionar o output para a pasta do experimento. Exemplo:

    udpipe$ ./udpipe-1.2.0 --tokenize --tag --parse modelo.udpipe ../5TEM/raw/* > ../5TEM/udpipe/5TEM.conllu

Ajeitar o `sent_id` das frases anotadas. Exemplo:

    BIG-Oil-NLP$ python3 scripts/fix_sent_id.py 5TEM/udpipe/5TEM.conllu > 5TEM/udpipe/5TEM_sent_id.conllu


### Anotando-os com o jPTDP

Baixe o modelo pré-treinado no Bosque-UD 2.5 workbench e adicione à pasta `jPTDP`:

    BIG-Oil-NLP$ cd jPTDP
    $ wget https://www.dropbox.com/s/fn0r48xhn67inpt/outputs.tar.gz
    $ tar -xvzf outputs.tar.gz

Execute o algoritmo no arquivo já anotado anteriormente pelo UDPipe (ver dependências em [README](https://github.com/comcorhd/BIG-Oil-NLP/tree/master/jPTDP)). Exemplo:

    BIG-Oil-NLP$ cd jPTDP/src
    $ python jPTDP.py --predict --model ../outputs/jPTDP_pt_ud.model --params ../outputs/jPTDP_pt_ud.params --test ../../5TEM/udpipe/5TEM_sent_id.conllu --outdir ../../5TEM/jptdp --output 5TEM.conllu


### Para adicionar arquivos anotados à pasta `documents`

Criar a pasta `documents` a partir dessas frases. Exemplo:

    $ cd 5TEM/ju/
    $ python3 ../../../ACDC-UD/split_conllu.py 5TEM.conllu

Copiar os arquivos da pasta `documents` desse experimento para a pasta `documents` raíz, ou seja, para o golden do repositório. Exemplo:

    $ cp 5TEM/ju/documents/* documents

### Para treinar um modelo no UDPipe

    BIG-Oil-NLP$ python3 scripts/tirar_xpos.py arquivo.conllu > arquivo2.conllu
    udpipe$ ./udpipe-1.2.0 --train --tokenizer --tagger --parser modelo.udpipe arquivos.conllu

### Para treinar um modelo no jPTDP

    BIG-Oil-NLP$ cd jPTDP/src

    $ python jPTDP.py --dynet-seed 123456789 --dynet-mem 2000 --epochs 5 --lstmdims 256 --lstmlayers 2 --hidden 512 --wembedding 600 --cembedding 150 --pembedding 100 --prevectors glove/glove_s600.txt --model modelo.model --params modelo.params --outdir . --train arquivo.conllu