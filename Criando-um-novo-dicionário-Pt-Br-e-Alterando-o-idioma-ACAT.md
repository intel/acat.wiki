Após configura o texto "ebook_ptbr.txt" o arquivo texto com o nome "ebook_ptbr.txt" cole dentro da pasta` C:\Program Files (x86)\presage\bin `
##3 Instala Text2ngram
Você vai baixar o Text2Ngram [Baixar Text2Ngram site  oficial](http://homepages.inf.ed.ac.uk/lzhang10/ngram.html)
extrair todos os arquivos para um pasta qualquer ao extrair copie todos os
arquivos para a pasta `C:\Program Files (x86)\presage\bin `


###3.1 Iniciando o Text2ngram
O seu arquivo texto com o nome ebook_ptbr.txt cole dentro da pasta `C:\Program Files (x86)\presage\bin`
após voce vai ter que abrir o prompt de comando como administrador (digite "cmd" 
no campo de busca do menu iniciar, em seguida, clique direito em  "Prompt de comando" e selecione "Abrir como Administrador").
ao iniciar tem de digitar sem aspas `"cd C:\Program Files (x86)\presage\bin"` 
***
![gi cmd 1](https://cloud.githubusercontent.com/assets/14029692/15883313/74eb6e7c-2d1d-11e6-97fd-cd85a1d73448.PNG)
***
em seguida digite ` text2ngram.exe` ira iniciar o text2ngram
***
![git 3](https://cloud.githubusercontent.com/assets/14029692/15883315/7504a14e-2d1d-11e6-8b43-f5c97d10cfb4.PNG)
***
###3.2 Gerando Banco de dados
Dentro do cmd "ainda vamos colocar o txt dentro de um banco de dados em 5 partes"
então basta voce digitar os comandos um por um:

    `*'text2ngram -n5 -f sqlite -o C:\Intel\ACAT\Users\ACAT\WordPredictors\Presage\database_ptbr.db ebook_ptbr.txt'`
    `*'text2ngram -n4 -f sqlite -o C:\Intel\ACAT\Users\ACAT\WordPredictors\Presage\database_ptbr.db ebook_ptbr.txt'`
    `*'text2ngram -n3 -f sqlite -o C:\Intel\ACAT\Users\ACAT\WordPredictors\Presage\database_ptbr.db ebook_ptbr.txt'`
    `*'text2ngram -n2 -f sqlite -o C:\Intel\ACAT\Users\ACAT\WordPredictors\Presage\database_ptbr.db ebook_ptbr.txt'`
    `*'text2ngram -n1 -f sqlite -o C:\Intel\ACAT\Users\ACAT\WordPredictors\Presage\database_ptbr.db ebook_ptbr.txt'`
***
![git 4](https://cloud.githubusercontent.com/assets/14029692/15883314/7500f7c4-2d1d-11e6-9868-df28c434b650.PNG)
***
Apos esse processo voce vai ter criado um banco com o nome `database_ptbr.db` na pasta `C:\Intel\ACAT\Users\ACAT\WordPredictors\Presage\` va a pasta para verificar se o arquivo foi criado.

## **4. Configurando o ACAT para o novo Banco**

Para configura o ACAT para usar o novo banco de dados vá ao seguinte diretório `C:\Intel\ACAT\Users\ACAT`e abra o arquivo "PresageWordPredictorSettings.xml" com o Notepad ++
e altere essa linha do arquivo  de `<DatabaseFileName>database.db</DatabaseFileName>`
 para 
`<DatabaseFileName>database_ptbr.db</DatabaseFileName>`
como na imagem 
***
![ptbr](https://cloud.githubusercontent.com/assets/14029692/15883312/74dd312c-2d1d-11e6-8eb5-00ad6b4bb334.PNG)
***