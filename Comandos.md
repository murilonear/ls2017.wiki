Comandos para realizar as seguintes tarefas:


a) Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.

R:cat arq.txt -n

b) Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.

R: find -type f | wc -l *.java | sort -nr

c) Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.

R: find /home/aluno -name *Test.java | wc -l

d)Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.

R: grep -ls main *.java

i) Qual a função do comando history?

O comando history nos permite visualizar os últimos comandos executados pelo bash. 

ii) Qual o utilitário empregado para exibir a documentação de determinado comando?

O comando man, ele é muito útil quando não se sabe o que um comando faz, ou quando se pretende aprender mais sobre a sua utilização.

iii) Qual a função do utilitário ou comando rsync? 

Rsync, como o nome sugere, é um programa que sincroniza remotamente os dados entre duas máquinas, podendo ser usado para transferência de arquivos.

iv) Qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?

O comando tail, que é um dos comandos clássicos usados para monitorar alterações em arquivos no sistema, o que inclui arquivos de log.

