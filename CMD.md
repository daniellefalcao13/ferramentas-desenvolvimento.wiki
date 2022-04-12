
  
### pwd
* lista o caminho do diretório
/Users/Danielle/Pictures

### ls ou ls .
* lista as pastas/arquivos atual

### ls ..
* lista as pastas/arquivos anterior

### ls/
* é a raiz do hd

### ls -l
* lista as pastas/arquivos especificando se é arquivo ou diretório/data modificação/usuario.

### ls -la
* lista as pastas/arquivos e os arquivos invisíveis

### cd e cd ..
* Acessa as pastas um nível acima ou abaixo

### echo "entraTexto"
* insere texto

### echo "entraTexto" > bemvindo.txt
* cria documento 'bemvindo.txt' e insere o texto "entraTexto" no documento

### echo "entraTextoDois" >> bemvindo.txt
* cria documento 'bemvindo.txt' e concatena o texto "entraTextoDois" no documento

### cat bemvindo.txt
### less bemvindo.txt
* abre o documento bemvindo.txt na prompt de comando

### cat *.txt
* abre todos os arquivos .txt

### head arquivo.txt
* abre todos os arquivos mostrando as 10 primeiras linhas

### tail arquivo.txt
### tail -n 3 arquivo.txt
* abre todos os arquivos mostrando as 10 ultimas linhas

### vi arquivo.txt 
* abre o arquivo para edicao
* i - aparece no item atual
* a - aparece no caractere seguinte
* x - remove um comando
* dd - remover uma linha por completo
* A - aparece no inicio da linha
* G - vai para a ultima linha
* 5G - vai para linha 5
* 0 - inicio da linha
* /textoQueprocura - fz pesquisa   e digite n para navegar



### :q 
* sair

### :w 
* salvar

### :wq 
* salvar e sair

### :q! 
* sair sem salvar

### clear
* limpa a tela

### mkdir nomeDiretorio
* Cria um novo diretório

### rmdir nomeDiretorio
* Remove diretorio

### rm -r nomeDiretorio
* Remove o diretório com os arquivos dentro

### rm bemvindo.txt
* Remove um arquivo

### rm -f nomeDiretorio
* Remove o arquivo sem ser perguntado *MUITO CUIDADO

### rm -Rf nomeDiretorio
* Remove o arquivo sem ser perguntado e todas os arquivos dentro das pasta. *MUITO CUIDADO

### mv bemvindo.txt bemvindoNovoNome.txt
* renomear o arquivo

### mv bemvindo.txt nomeDaPastaQueVaiMover/bemvindo.txt
* move o arquivo bemvindo.txt para a pasta nomeDaPastaQueVaiMover

### cp -r nomepastadiretorio nomePastaqueVaiReceberArquivos
* copia o diretório nomepastadiretorio para nomePastaqueVaiReceberArquivos


### zip -r nomeArquivo.zip pastaDiretorio/
### zip -rq nomeArquivo.zip pastaDiretorio
### tar -czf nomeArquivo.tar.gz pastaDiretorio /
* compacta uma pasta 

### unzip nomeArquivo.zip
### tar -xzf nomeArquivo.tar.gz
* descompacta uma pasta 

### unzip -l nomeArquivo.zip
### tar -vxzf nomeArquivo.tar.gz
* ver os arquivos que estao dentro

### tar -zcvf nomeArquivo.tar.gz nomedapasta/
* cria um arquivo zipado

### touch benvindo.txt 
* é como tocar num arquivo atualizando a sua data




