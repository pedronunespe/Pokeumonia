
<h1 align="center">Pokeumoinia</h1>
<p align="center"><em>Minha história com Pokémon.</em></p>
<p align="center">
 <img width="3840" height="2160" alt="giraforest4k" src="https://github.com/user-attachments/assets/f29f08e8-7c5e-4da3-9bdc-ad764a91c9bf" width="100%"/>
</p>
Sobre o projeto
Pokeumonia é um projeto acadêmico individual: um site que conta a minha trajetória com a franquia Pokémon, do primeiro contato até os dias atuais. Além da linha do tempo da jornada, o site tem cadastro e login com validação de e-mail e senha e um painel de métricas e indicadores.
Contexto
Tudo começou em 2013, com o anime Black & White. Em 2015, X & Y e o mod Pixelmon, no Minecraft, transformaram curiosidade em paixão. Entre 2016 e 2018, vieram o Pokémon Planet e o Pokémon Brick Bronze, no Roblox, com um ano de espera e dois de aventura ao lado dos amigos. Em 2024, a chegada ao Nintendo Switch com Legends: Arceus e o Cobblemon mantiveram essa história viva até hoje.


<sub>Feito para fins educacionais. Pokémon é marca da Nintendo, Game Freak e The Pokémon Company.</sub>



## 🤖 Diário de Prompts — Uso de IA no Projeto

Registro transparente do uso de ferramentas de Inteligência Artificial como apoio técnico, documental e criativo durante o desenvolvimento do **PokÉumoinia** (Novembro de 2026).

### Sobre o Uso das Ferramentas
* **Autor:** Pedro Nunes Pereira
* **Ferramentas utilizadas:** Gemini (Google), Claude (Anthropic) e OpenCode (agente Big Pickle)
* **Papel da IA:** Ferramenta de apoio para tirar dúvidas de código, revisar erros de ambiente/Git, sugerir estilizações, estruturar textos e gerar trechos de código das APIs . Toda a concepção do projeto, relatos pessoais, escolha visual, modelagem das 10 tabelas, regras de negócio e testes locais/VM Linux foram desenvolvidos e validados pelo autor.

---

### Linha do Tempo (Novembro de 2026)

| Data | Etapa | Apoio das IAs (Prompt & Assistência) | O que foi feito pelo Autor |
| :--- | :--- | :--- | :--- |
| **17/11/2026** | **História e Documentação** | *(Gemini e Claude)* Organização cronológica dos marcos pessoais com Pokémon e estruturação inicial da documentação acadêmica. | Redação dos relatos reais (2013 a 2026), revisão textual completa e adequação ao padrão da disciplina. |
| **18/11/2026** | **Visual e Páginas do Site** | *(Claude)* Sugestões de CSS em modo escuro inspirado em *Rival.clay* e orientações para adaptar as páginas ao template *WebDataViz*. | Escolha das imagens de fundo, ajuste fino da paleta, remoção de excessos visuais e montagem das telas (`index`, `login`, `cadastro`, `dashboard`). |
| **19/11/2026** | **Ideias para a Dashboard** | *(Gemini e Claude)* Sugestões de métricas e gráficos focados na jornada pessoal (além de acessos externos) e mockup conceitual de referência. | Definição dos gráficos finais (horas por jogo, radar de status, tipo predominante e geração favorita) e inserção dos dados reais. |
| **20/11/2026** | **Banco de Dados e DER** | *(Gemini e Claude)* Esclarecimento sobre cardinalidades (`1:1`, `1:N`, `N:N`), tipos inteiros (`SMALLINT`), script de `INSERT` das 9 gerações e 18 tipos e geração offline do DER no Workbench. | Modelagem das 10 tabelas do schema `pokeumonia`, execução dos scripts no MySQL, organização visual do diagrama e exportação. |
| **22/11/2026** | **API e Validações em JS** | *(Claude e Big Pickle)* Apoio na adaptação de rotas, *controllers* e *models* ao banco, comentários explicativos no código e simplificação das validações usando apenas estruturas básicas (`if`, `else if`, `for`, `while`, vetores e JSON). | Estruturação dos arquivos da API, integração entre front-end e back-end (utilizando a API de cadastro/validação da faculdade) e testes no navegador. |
| **23/11/2026** | **Lógica da Dashboard e Integração** | *(Claude e Gemini)* Apoio na escrita de funções em JavaScript para cálculo de médias de status (BST) e contagem de tipos/gerações com vetores e laços. | Implementação e ajuste dos scripts da dashboard, conexão com os dados reais da jornada e validação funcional. |
| **23/11/2026** | **Erros de Servidor e Git** | *(Gemini, Claude e Big Pickle)* Diagnóstico de falhas ao iniciar o servidor (`npm start`) e rejeição de push (`non-fast-forward`) no GitHub a partir de prints do terminal. | Correção da estrutura de pastas, integração do histórico remoto (`git pull` antes do `git push`) e envio do repositório atualizado. |
| **24/11/2026** | **Revisão Final e Slides** | *(Gemini e Claude)* Conferência de alinhamento de vocabulário com o *WebDataViz*, ideação visual da capa e consolidação deste diário. | Revisão final do código, validação do ambiente na VM Linux, montagem dos slides no Canva e entrega final. |
