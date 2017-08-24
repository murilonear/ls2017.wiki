Comandos para realizar as seguintes tarefas:


a) Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.

R:cat arq.txt -n

b) Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.

R: ls -lSrh *.java

c) Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.

R: find /home/aluno -name *Test.java | wc -l

d)Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.

R: grep main *.java
