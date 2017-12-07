Atualmente:

* Detectar alterações no repositório - saber quem buliu em que classes
* Ownership - atualmente é quem criou a classe (Estratégia: Criação)
* Detecção de competência - Atualmente detecta com o que a classe trabalha (Estratégia: Palavras-chave da Classe)
* Path do arquivo - 1) Capturar do próprio jgit 2) Vide mágica de mariana
* Detectar palavras chave - estratégias textual (Estratégia: Texto)
* Preparar um repositório controlado
* Ownership - incluir o conceito de edição. Inicialmente só o que edita (Estratégia: Edição Pura)
* Listar competências por aluno dono das classe (Ver estratégias de competência e de classe)

Issues:

* Nomes duplicados - Precisa passar um mapeamento de usuários

Exemplo de arquivo (nomes.txt):
nome1,nome2,nome3
nome1,nome2
nome1,nome2,nome3,nome4

O que estiver na mesma linha é mapeado para o mesmo usuário (e o primeiro nome)

TODO:

* Listar competências de cada classe (linha de comando)
* Listar classes por aluno (linha de comando)
* Detectar palavras chave - estratégias de recuperar a AST de Java ( http://javaparser.org/ )
* Fazer uma avaliação inicial (projeto de demonstração)
* Ownership - incluir o conceito de edição. Considerando o que edita (Estratégia: Edição Inteligente)
* Fazer um jar
* Criar uma interface Gráfica para o programa

FUTURO:

* Detecção de Competência - (Estratégia: Palavras-chaves nas alterações)