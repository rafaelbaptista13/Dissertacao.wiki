## Reunião 04/10/2022
Participantes: Professor António Guilherme, Professor Ilídio Oliveira, Aluna Ana Carolina
- Foi definido que irá ser utilizado User Centered Design para desenvolver a aplicação, sendo que a minha cliente vai ser a Aluna Ana Carolina.
- Foi definido que a ferramenta de prototipagem vai ser Figma.
- Foram discutidas ideias sobre algumas funcionalidades essenciais e add-on(consideradas extra) para a aplicação.

## Reunião 11/10/2022
Participantes: Professor António Guilherme, Aluna Ana Carolina
- Apresentação sobre Educação Somática dada pela Aluna Ana Carolina.
- Brainstorm de ideias sobre funcionalidades/requisitos da aplicação.
- Foi definido que a aplicação vai ter um perfil de Aluno e um de Professor.

## Reunião 18/10/2022
Participantes: Professor António Guilherme, Professor Ilídio Oliveira, Aluna Ana Carolina
- Brainstorm de ideias sobre funcionalidades/requisitos da aplicação.
- A forma de evidenciar que os exercicios foram feitos pelos alunos é através da submissão de fotos/vídeos.
- Discutida que a aplicação deveria ter uma noção de rotina que os alunos iriam seguir. Ou seja, semanalmente, os alunos iriam seguir os conteúdos da semana sequencialmente, sendo que estes conteúdos vão seguir uma rotina. 
- Tarefas: Construir um protótipo da aplicação com algumas funcionalidades.

## Reunião 08/11/2022
Participantes: Professor António Guilherme, Professor Ilídio Oliveira, Aluna Ana Carolina
- Demonstração do protótipo desenvolvido, receber feedback.
- A aplicação ter uma funcionalidade de perguntas para serem realizadas em sala de aula. (Tipo Kahoot)
- A aplicação ter o jogo "A Cor do Som" que vai estar presente em todas as semanas para os alunos jogarem e a dificuldade do jogo vai aumentando: O aluno escolhe um conjunto de cores e depois cada cor tem uma nota músical associada. De seguida o aluno tem que tocar uma sequencia das cores. À medida que a dificuldade aumenta, o número de cores(e notas) aumenta. E talvez a velocidade.
- Tarefas: Aperfeiçoar o protótipo face ao feedback.
* Notas:
    * Alterar o protótipo para criar/editar conteudos, desafios.
    * Alterar a forma como validar um exercicio de aprovado/reprovado para uma forma menos direta/objetiva

## Reunião 15/11/2022
Participantes: Professor António Guilherme, Professor Ilídio Oliveira, Professora Clarissa, Aluna Ana Carolina
- Demonstração do protótipo desenvolvido com as novas funcionalidades, receber feedback.
- Ficou pendente uma reunião com o professor André Zúquete para entender o contrato assinado referente à proteção dos dados da aplicação.
- Aspeto importante que deve estar presente na aplicação: Individualidade -> professor-aluno
- No jogo "A Cor do Som" existir uma forma em que os alunos constroem músicas. Existir "barras" de cores por preencher pelos alunos, que traduzida iria construir uma música. Possível forma de implementar: MIDI
- Tarefas: Aperfeiçoar o protótipo face ao feedback. Explorar o protocolo MIDI.
* Notas:
    * Existir uma forma de dar trofeus diferentes a diferentes alunos. O progresso de cada aluno é diferente e o que pode ser facil para um pode ser dificil para outro. A professora é que dá os prémios aos alunos consoante diferentes tarefas.
    * Existir diferentes velocidades no jogo "A Cor do Som".

## Reunião 22/11/2022
Participantes: Professor António Guilherme, Professor Ilídio Oliveira, Professora André Zúquete
- Foram abordadas as medidas de implementação que tinham que ser tomadas para corresponder ao que foi acordado entre o professor António Guilherme e a Universidade de Aveiro relativo ao RGPD. Pelo que "os dados pessoais que venham a ser recolhidos no decorrer da investigação serão anonimizados e tratados de forma confidencial, encriptados e armazenados em nuvem (OneDrive UA) e/ou base de dados da UA (ARCA) numa pasta protegida por senha e com acesso controlado, respeitando o Regulamento Geral de Protecção de Dados (RGPD)"
* Relativamente à arquitetura ficou definido que:
    * Os vídeos são guardados na cloud cifrados.
    * Os dados dos alunos, premios, aulas, exercicios, etc, são guardados numa base de dados dentro do universo da UA (numa máquina virtual) não cifrados. A máquina virtual tem que ter um numero restrito de utilizadores.
    * A API com que a aplicação móvel irá comunicar vai fornecer um conjunto de queries específicas com o objetivo de proteger e minimizar a exposição dos dados.
    * A API para retornar os vídeos para a aplicação movél, vai obter o vídeo cifrado da cloud, e vai descodificá-lo.
    * Os vídeos que estão guardados na cloud são cifrados com chaves que estão guardados na Base de Dados presente na máquina virtual da UA. Uma chave diferente para cada vídeo.

## Reunião 29/11/2022
Participantes: Professor António Guilherme, Professor Ilídio Oliveira, Professora Clarissa, Aluna Ana Carolina
- Demonstração do protótipo desenvolvido com as novas funcionalidades, receber feedback.
- Nomenclaturas dos troféus ser diferente, uma vez que a palavra "troféus" é associada a competitividade o que não é desejado.
- No jogo A Cor do Som, na versao de contruir melodias, associar a altura do retangulo, à corda especifica.
- O professor conseguir ver os vídeos todos pendentes de revisão, num unico sitio.
- O professor conseguir guardar notas de cada aluno para cada semana.
- A aplicação deve suportar vários professores com várias turmas.
- Tarefas: Aperfeiçoar o protótipo face ao feedback.
* Notas:
    * Avaliar se a parte do professor pode ser uma aplicação Web e não uma aplicação mobile, para facilitar a visualização do progresso dos alunos.

## Reunião 16/12/2022
Participantes: Professor António Guilherme, Professor Ilídio Oliveira, Aluna Ana Carolina
- Demonstração do protótipo desenvolvido com as novas funcionalidades, receber feedback.
- O professor obter notificações de quando os seus alunos submetem vídeos. Os alunos terem notificações de quando existem novos conteúdos.
- Existir uma página na aplicação para gerir os materiais de apoio - vídeos que são diferentes dos vídeos referentes as aulas.
- A funcionalidade Click pode não ser prioritária uma vez que existem soluções já implementadas para esse efeito.
- Tarefas: 
    - Implementar uma versão simples do jogo A Cor do Som com as novas funcionalidades estabelecidas.
    - Retirar a escolha de genero musical uma vez que não é considerado relevante para o estudo.
    - Juntar os desafios semanais, e jogo do movimento nos conteúdos semanais como sendo exercícios simplesmente com um título diferente.
    - Criação de um questionário final que deve existir para todas as semanas.

## Reunião 03/01/2023
Participantes: Professor António Guilherme, Aluna Ana Carolina, Professora Clarissa
- Demonstração do protótipo desenvolvido com as novas funcionalidades, receber feedback.
- Os alunos conseguirem escolher um avatar para o seu perfil.
- Existir uma nova variante do jogo A Cor do Som onde os alunos têm que adivinhar as notas de uma melodia corretamente.
- Tarefas: 
    - Continuar com a implementação.
    - Adicionar um mecanismo para os alunos escolherem avatares.
    - Criar um documento com os requisitos do jogo A Cor do Som, e tentar construir uma solução que suporte todos esse requisitos (prototipo).

## Reunião 17/01/2023
Participantes: Professor António Guilherme, Professor Ilídio Oliveira (online), Aluna Ana Carolina
- Demonstração do protótipo desenvolvido com as novas funcionalidades, receber feedback. Especial foco no jogo A Cor do Som.
- Tarefas: 
    - Permitir que os alunos escolham qualquer tipo de avatar e não apenas por género.
    - Avançar na implementação.