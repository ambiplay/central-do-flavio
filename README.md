# Central do Flavio

Um app pessoal que junta estudos, dinheiro e organização do dia num lugar só. Ao abrir, ele responde "o que eu faço agora?": entregas e provas da faculdade, revisões do dia, tarefas, hábitos e quanto vai sobrar de dinheiro no mês.

É um único arquivo HTML que roda como artifact do claude.ai, com o Claude integrado ao app. No celular, o menu lateral vira uma barra inferior.

![Tela inicial da Central do Flavio, em modo local e sem dados](docs/print-inicio.png)

## Funcionalidades

**Dia a dia**
- **Início:** agenda do dia, tarefas, hábitos, resumo do dinheiro e um botão "+ Adicionar" para tarefa, gasto, compromisso ou nota.
- **Agenda, Tarefas e Hábitos:** compromissos, tarefas da semana e hábitos com calendário do mês.
- **Segundo cérebro:** notas, ideias, referências e links, com tags, busca e notas fixadas no topo.

**Estudos**
- **Matérias, assuntos e revisão espaçada:** cada assunto passa por "não vi → estudando → entendi → dominado", e as revisões voltam em 1, 7, 15 e 30 dias.
- **Questões e simulados:** prática por matéria e assunto.
- **Atividades:** trabalhos com prazo.
- **Planejar e Cronômetro de foco:** quadro de assuntos por etapa e registro do tempo estudado.
- **Arquivos:** PDFs e fotos enviados para o app.
- **Concursos, Livros, Gráficos e Estatísticas.**

**Dinheiro**
- **Financeiro:** resumo do mês com a sobra prevista, lançamentos, cartões com faturas e parcelas, investimentos e sugestões.
- **Regra 50/30/20:** os gastos se dividem entre necessidades, escolhas e o que é guardado.

**Claude dentro do app**
- Lê PDFs e fotos e os transforma em atividades, assuntos e questões.
- Tira dúvidas sobre o assunto aberto e conduz uma aula guiada passo a passo.
- Corrige a foto de uma resolução feita à mão e dá um veredito: certo, parcial ou errado.
- Analisa o mês financeiro recebendo **só os totais**, nunca a descrição dos gastos.

## Tecnologias

- **HTML, CSS e JavaScript** sem framework e sem build, em um único arquivo.
- **API de artifacts do claude.ai** (`window.claude`), com cinco recursos:
  - banco de dados compartilhado para os estudos;
  - área privada por usuário para as finanças;
  - envio de arquivos;
  - chamadas ao Claude com streaming e imagens;
  - downloads.
- **pdf.js** para ler PDFs no navegador.
- **Web Animations API** para as microinterações (risco animado nas tarefas, números em odômetro, círculo de hábitos que enche como água), respeitando `prefers-reduced-motion`.
- **Tema claro e escuro** com variáveis CSS.
- **localStorage como alternativa:** fora do claude.ai, o app roda em modo local, salva só no navegador e esconde as funções do Claude.

## Como rodar

Abra o `central-do-flavio.html` no navegador. Ele abre em modo local, como no print acima. Os dados reais ficam na conta do claude.ai, e o arquivo guarda só o código.

## Histórico

A Central junta dois apps que antes eram separados, o [Planner de estudos](https://github.com/ambiplay/planner-de-estudos) e o [Minhas Finanças](https://github.com/ambiplay/minhas-financas). Os dois foram unidos em novembro de 2026.
