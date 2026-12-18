> **Aviso:** documento elaborado com apoio de IA generativa (Claude, Anthropic). A utilização está descrita em [04_utilizacao_de_ia.md](04_utilizacao_de_ia.md).

# 06 — User stories

Este documento reúne as user stories da plataforma de gestão de TFC. Estão também no relatório da 1.ª entrega intercalar (secção 3.1.3), do DEISI2257 e do DEISI2256.

## 1. Como ler este documento

As user stories complementam os casos de uso de [05_casos_de_uso.md](05_casos_de_uso.md), mas não são uma subdivisão deles (Reunião 8, 18/11). Descrevem, do ponto de vista de quem usa a plataforma, o valor que cada funcionalidade traz. Partem dos pedidos do inquérito ([analise-exploratoria.md](analise-exploratoria.md)).

Cada user story segue o formato **Como** «perfil», **quero** «funcionalidade», **para** «objetivo».

O critério de aceitação não é escrito de novo: remete para os casos de teste dos casos de uso (`CT-xx.yy.n`), que já o descrevem como teste. O módulo é o do caso de uso, segundo a coluna Módulo de 05 (1 Base e importação, 2 Entregas e avaliação, 3 Resultados, acompanhamento e reporting, 4 Propostas, candidaturas e atribuição).

## 2. User stories

| ID | User story | Critério de aceitação | Casos de uso | Módulo |
|---|---|---|---|---|
| US-01 | Como aluno, quero filtrar os temas por tecnologia, disciplina e orientador, para encontrar depressa os que me interessam | Filtrar por uma tecnologia devolve só os temas com essa tecnologia (CT-02.5.1) | UC-02.5 | 4 |
| US-02 | Como aluno, quero candidatar-me a um tema sozinho ou com um colega, para concorrer ao TFC que prefiro | A candidatura fica na última posição da lista; em grupo, fica à espera do colega (CT-03.1.1, CT-03.2.1) | UC-03.1, UC-03.2 | 4 |
| US-03 | Como aluno, quero ordenar as minhas candidaturas pela preferência, para que a seleção respeite o que mais quero | Subir uma candidatura troca as posições sem deixar lacunas (CT-03.4.1) | UC-03.4 | 4 |
| US-04 | Como colega de grupo, quero aceitar ou recusar cada candidatura que o grupo faz, para só concorrer aos temas com que concordo | Confirmar torna a candidatura ativa; recusar tira-a da lista e as seguintes sobem (CT-03.3.1, CT-03.3.2) | UC-03.3 | 4 |
| US-05 | Como aluno, quero ver ao entrar o estado do meu TFC e o que tenho de fazer a seguir, para não perder prazos | As tarefas pendentes aparecem com o prazo (CT-09.1.1) | UC-09.1 | 2 |
| US-06 | Como aluno, quero enviar o relatório ao orientador e saber se foi aceite, para submeter a entrega a tempo | O orientador é notificado; o aluno vê a decisão e os comentários (CT-05.1.3, CT-05.2.1) | UC-05.1, UC-05.2 | 2 |
| US-07 | Como orientador, quero ver os candidatos de um tema com as notas nas UCs relevantes, para escolher o mais adequado | Só aparecem as candidaturas ativas (CT-03.7.1) | UC-03.7 | 4 |
| US-08 | Como docente, quero ver as avaliações que tenho pendentes, para as fazer dentro do prazo | A validação pendente aparece entre as tarefas (CT-09.1.2) | UC-09.1 | 2 |
| US-09 | Como jurado, quero que a avaliação fique guardada enquanto escrevo, para não perder o texto se a sessão expirar | O texto escrito fica guardado como rascunho (CT-06.6.3) | UC-06.6 | 2 |
| US-10 | Como coordenação, quero confirmar a seleção de cada tema, para publicar atribuições corretas | A confirmação cria o TFC e atualiza as listas dos outros candidatos (CT-03.9.2, CT-03.10.1) | UC-03.9, UC-03.10 | 4 |
| US-11 | Como coordenação, quero configurar os momentos, critérios e pesos de cada ano sem alterar o código, para acompanhar as mudanças do regulamento | Pesos que não somam 100% são recusados; alterar um momento usado cria uma versão nova (CT-06.1.1, CT-06.1.2) | UC-06.1 | 2 |
| US-12 | Como coordenação, quero exportar as listas de candidaturas e de alunos sem TFC, para as analisar fora da plataforma | O relatório mostra as candidaturas recusadas por falta de créditos e os alunos sem TFC (CT-09.3.1, CT-09.3.2) | UC-09.3 | 3 |

## 3. Por perfil

| Perfil | User stories |
|---|---|
| Aluno | US-01, US-02, US-03, US-05, US-06 |
| Aluno (colega do grupo) | US-04 |
| Docente (orientador ou jurado) | US-07, US-08, US-09 |
| Coordenação | US-10, US-11, US-12 |

## 4. Notas

- **US-08:** o docente ver as suas avaliações pendentes ainda não tem processo próprio; o UC-09.1 só cobre as tarefas do orientador (lacuna 1 de 05).
- **US-12:** a exportação para Excel ou PDF ainda não está em nenhum processo; o critério de aceitação cobre só a consulta dos relatórios (lacuna 2 de 05).
- **US-09:** o rascunho da avaliação ainda não está no P-06.6 (lacuna 8 de 05).

## Referências

- [05_casos_de_uso.md](05_casos_de_uso.md): casos de uso e casos de teste.
- [02_processos.md](02_processos.md): processos e máquinas de estados.
- [analise-exploratoria.md](analise-exploratoria.md): resultados do inquérito.
- [reunioes.md](reunioes.md): Reunião 8 (18/11), sobre casos de uso e user stories.
