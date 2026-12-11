# Treino CPA

**Plataforma gratuita de simulados para a certificação CPA da Anbima.**
Feita por quem precisava estudar sem poder pagar um curso de preparação.

🔗 **Acesse aqui:** https://vivmartins.github.io/treino-cpa/

![Tela inicial](img/inicio.png)

![Resultado do simulado](img/resultado.png)

## Por que criei

Enquanto estudava para a CPA, percebi que aprendo melhor praticando com questões do que só lendo ou assistindo aulas. Eu queria treinar e, ao final, enxergar com clareza em quais temas já estava bem e quais precisavam de mais estudo.

Até encontrei plataformas de simulado e cursos de preparação, mas eram pagos, e eu não tinha condições de pagar neste momento. Em vez de desistir de treinar, decidi montar a minha: gratuita, sem cadastro e aberta para qualquer pessoa que esteja no mesmo lugar que eu.

## O que a plataforma faz

| Recurso | Como funciona |
| --- | --- |
| **Prova no formato oficial** | 50 questões em 2h30, sendo 40 de múltipla escolha e 10 árvores de decisão, com os pesos dos 4 módulos (20/40/30/10) e dificuldade 25% fácil, 50% média e 25% difícil |
| **Árvores de decisão** | Casos em formato de conversa com o cliente, com nota parcial em cada etapa |
| **Resumo dos tópicos** | 48 tópicos do Programa Detalhado explicados, com busca e filtro dos mais cobrados |
| **Banco de questões** | Mais de 200 questões originais, com gabarito comentado e fontes para aprofundar cada assunto |
| **Treino flexível** | Escolha de quantas questões sortear, treino por módulo ou matéria, refazer só os erros e modo estudo |
| **Análise de desempenho** | Gráficos por módulo, pontos fortes, temas a revisar e evolução entre tentativas |
| **Exportar** | PDF com gabarito, envio por e-mail e compartilhamento no LinkedIn |

Tudo roda no navegador, sem cadastro e sem instalar nada. O progresso fica salvo só no seu aparelho.

## Decisões de projeto

- **Simular a prova de verdade:** reproduzi a estrutura do exame (tempo, quantidade, módulos, pesos e dificuldade), porque treinar no mesmo formato reduz a surpresa no dia.
- **Mostrar onde estudar, não só a nota:** o relatório separa o que está forte, o que está em evolução e o que é prioridade, e destaca os erros dados com certeza, que indicam um conceito aprendido de forma errada.
- **Explicar cada resposta:** o gabarito comenta por que a alternativa certa está certa e por que as outras estão erradas, com fonte indicada.
- **Privacidade por padrão:** não há conta nem servidor. Nada do seu desempenho sai do seu navegador.
- **Respeito aos direitos autorais:** a versão pública tem apenas questões originais. Uma versão separada, só para meu estudo pessoal, mantém questões de materiais oficiais.

## Como foi construída

A plataforma foi desenvolvida com apoio de IA (Claude, da Anthropic), que escreveu o código. Minha parte foi conduzir o projeto:

- identificar a necessidade e definir o que a plataforma precisava ter
- reunir o material de base: Programa Detalhado, Guia de Elaboração de Questões e Caderno de Questões da Anbima, além de conteúdos de cursos gratuitos
- definir as funcionalidades, como a prova no formato oficial, as árvores de decisão e a análise de desempenho
- testar, pedir ajustes e escolher o layout final
- preparar a versão pública só com questões originais
- publicar no GitHub Pages para que outras pessoas pudessem usar

**Ferramentas:** HTML, CSS e JavaScript (um único arquivo, sem bibliotecas) · GitHub Pages · Claude (IA)

## O que aprendi

- Pesquisar e organizar conteúdo de várias fontes oficiais e gratuitas em um só lugar
- Transformar uma necessidade pessoal em uma ferramenta que outras pessoas também podem usar
- Traduzir o formato de uma prova real em regras de produto, como pesos, tempo e pontuação
- Escrever instruções claras para a IA e revisar o resultado com olhar crítico
- Publicar um projeto na web e organizar um repositório no GitHub
- Pensar em direitos autorais antes de tornar um conteúdo público

## Como usar localmente

Baixe o `index.html` e abra no navegador. Não precisa instalar nada.

## Avisos

Material de estudo independente, sem vínculo com a Anbima. Todas as questões são originais e não são questões reais de prova. O conteúdo foi produzido com apoio de IA, e regras de tributação e normas mudam com o tempo, então confirme na fonte vigente antes de prestar o exame.

## Licença

Código e conteúdo sob licença MIT (veja `LICENSE`). "Anbima" e "CPA" são marcas de seus titulares.

---

Feito por Vitória Martins · [LinkedIn](https://www.linkedin.com/in/vitoriamartinssilva/)
