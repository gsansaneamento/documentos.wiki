### Primeiros passos para copiar o repositório do GitHub para sua máquina

1. Crie um diretório no seu computador com o nome GSAN (C:\GSAN), por exemplo.
2. Faça uma cópia de todo o conteúdo do GitHub para sua máquina. Selecione no explore o diretório GSAN e com o botão direito do mouse selecione **Git Bash Here**. Na tela que se abre digite:

> git clone https://github.com/gsansaneamento/documentos.git

Isto irá fazer com que tudo que está no GitHub venha para a sua máquina.

### Para adicionar arquivos e comitar um conjunto de dados

1. Selecione o diretório C:\GSAN\documentos e com o botão direito do mouse selecione **Git Bash Here**
2. Crie os diretórios e adicione os arquivos que desejar
3. Adicione os arquivos para comitar com o comando

> git add . 

4. Agora comite os arquivos com o comando: 

> git commit -m "digite aqui o comentário do seu commit"

### Para enviar os arquivos comitados para o GitHub

1. Digite o comando: 

> git push https://github.com/gsansaneamento/documentos.git master

