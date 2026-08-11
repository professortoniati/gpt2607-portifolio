# Documento de Requisitos — DEV_GEN_AI

## 1. Visão geral

### 1.1 Objetivo
Documentar os requisitos identificados a partir do arquivo `index.html`, que implementa uma página web de portfólio/apresentação do curso **“IA Generativa aplicada à Programação”**.

### 1.2 Escopo identificado
A página apresenta:
- Curso de 48 horas sobre IA Generativa aplicada à Programação.
- Instituição SENAI Ary Torres.
- Professor Leandro Toniati.
- Conteúdos e conhecimentos adquiridos.
- Tecnologias e conceitos estudados.
- Projetos desenvolvidos.
- Certificação do curso.
- Navegação por âncoras.
- Rodapé com links externos.
- Layout responsivo para desktop e dispositivos móveis.

> **Observação:** o HTML é predominantemente uma interface estática. Não foram identificados backend, banco de dados, framework JavaScript de aplicação ou funções JavaScript próprias no arquivo analisado.

---

## 2. Requisitos funcionais

### RF-01 — Exibir navegação principal
O sistema deve apresentar uma barra de navegação fixa no topo da página.

Itens identificados:
- Home
- Knowledge
- Stack
- Projects
- Journey
- Connect

### RF-02 — Navegar entre seções
Os links internos devem direcionar o usuário para seções por meio de âncoras HTML.

Âncoras identificadas:
- `#hero`
- `#sobre`
- `#projetos`
- `#contato`

> `#stack`, `#jornada` e `#contato` são referenciados pela navegação, porém não existem seções correspondentes com esses IDs no HTML analisado.

### RF-03 — Apresentar seção Hero
A página deve apresentar:
- Identificação do curso.
- Carga horária de 48h.
- Instituição e professor.
- Título principal.
- Indicação de desenvolvimento com ChatGPT.
- Texto introdutório.
- Botão para conhecer o curso.
- Botão para visualizar projetos.
- Perfil do desenvolvedor.

### RF-04 — Apresentar informações do curso
A seção `sobre` deve apresentar:
- Carga horária: 48h.
- Instituição: SENAI.
- Foco: GenAI.
- Prática: Dev.

### RF-05 — Apresentar trilha de evolução
A interface deve representar visualmente a sequência:
1. Conceitos
2. Programação
3. IA
4. Projetos
5. APIs
6. Chatbots

### RF-06 — Apresentar fluxo de desenvolvimento com IA
A página deve apresentar o fluxo:
`IDE → PROMPT → IA → CÓDIGO → TESTE → APLICAÇÃO`

### RF-07 — Apresentar conhecimentos adquiridos
A página deve listar os seguintes conhecimentos:
- IA Generativa & ChatGPT
- Python
- Java + IA
- HTML/CSS/JS
- APIs
- Chatbots
- Machine Learning
- GitHub & Versionamento

### RF-08 — Apresentar nível visual de conhecimento
Python e Java + IA possuem indicadores visuais de progresso:
- Python: 80%
- Java + IA: 70%

Esses valores são representações visuais no HTML, não avaliações funcionais ou métricas calculadas.

### RF-09 — Apresentar projetos
A seção de projetos deve apresentar quatro projetos:
1. Jogo Web Interativo
2. Aplicação Java com IA
3. Assistente Virtual (Chatbot)
4. Integração Multi-API

### RF-10 — Apresentar tecnologias dos projetos
Tecnologias identificadas:
- HTML/JS
- ChatGPT
- Java
- Machine Learning Base
- Python
- NLP
- REST APIs
- OpenAI API

### RF-11 — Disponibilizar acesso aos projetos
Cada projeto possui um link “Ver Projeto”.

> Os links estão configurados como `href="#"`; não foram identificadas URLs reais dos projetos.

### RF-12 — Apresentar certificação
A página deve apresentar:
- Certificação SENAI.
- Conclusão do curso.
- Carga horária de 48 horas.
- Botão “Visualizar Certificado”.

> O botão não possui evento ou destino funcional identificado no HTML.

### RF-13 — Apresentar rodapé
O rodapé deve apresentar:
- Copyright.
- Indicador `SYSTEM.ONLINE`.
- Links para Github, LinkedIn e Source.

> Os três links externos estão configurados como `href="#"`.

### RF-14 — Permitir edição de determinados conteúdos
Alguns elementos possuem `contenteditable="true"`:
- Nome do desenvolvedor.
- Nome dos projetos.
- Descrição dos projetos.

Isso permite edição direta no navegador, sem persistência identificada.

---

## 3. Requisitos não funcionais

### RNF-01 — Responsividade
A interface deve adaptar sua apresentação a diferentes tamanhos de tela utilizando classes responsivas do Tailwind CSS.

Breakpoints identificados:
- `md`
- `lg`

### RNF-02 — Interface visual
A aplicação utiliza:
- Tema predominantemente escuro.
- Estética tecnológica/neon.
- Efeitos de glassmorphism.
- Gradientes.
- Animações de hover.
- Elementos inspirados em terminais.

### RNF-03 — Tipografia
Fontes externas utilizadas:
- Inter
- JetBrains Mono

### RNF-04 — Framework de estilos
A interface utiliza Tailwind CSS via CDN:

`https://cdn.tailwindcss.com?plugins=forms,container-queries`

### RNF-05 — Ícones
A interface utiliza Material Symbols Outlined via Google Fonts.

### RNF-06 — Rolagem
O elemento HTML possui `scroll-smooth`, indicando rolagem suave entre âncoras.

### RNF-07 — Compatibilidade
A página deve funcionar em navegadores modernos com suporte a:
- HTML5
- CSS moderno
- CSS `backdrop-filter`
- Classes utilitárias Tailwind
- JavaScript necessário ao Tailwind CDN

### RNF-08 — Acessibilidade
A implementação deve preservar:
- Estrutura semântica de navegação.
- Elementos HTML de botão e link.
- Texto alternativo/descritivo associado às imagens por meio de `data-alt`.

> O atributo utilizado nas imagens é `data-alt`, e não `alt`; portanto, o HTML não fornece um atributo `alt` padrão para acessibilidade.

---

## 4. Estrutura de páginas/seções

### 4.1 Navegação
Componente:
`nav`

Responsabilidades:
- Identidade `DEV_GEN_AI`.
- Navegação entre seções.
- Acesso ao contato.
- Menu mobile representado por botão.

### 4.2 Hero
ID:
`hero`

Responsabilidades:
- Apresentação principal.
- Identificação do curso.
- Perfil do desenvolvedor.
- CTAs para curso e projetos.

### 4.3 Curso
ID:
`sobre`

Responsabilidades:
- Informações do curso.
- Indicadores.
- Trilha de evolução.

### 4.4 IA no desenvolvimento
Responsabilidades:
- Explicar a relação entre IDE, prompt, IA, código, teste e aplicação.

### 4.5 Knowledge Base
Responsabilidades:
- Apresentar competências técnicas adquiridas.

### 4.6 Projetos
ID:
`projetos`

Responsabilidades:
- Listar projetos.
- Exibir tecnologia utilizada.
- Exibir descrição.
- Disponibilizar link de projeto.

### 4.7 Certificação
Responsabilidades:
- Apresentar conclusão do curso.
- Exibir botão para certificado.

### 4.8 Footer
Responsabilidades:
- Informações institucionais.
- Status do sistema.
- Links sociais e fonte.

---

## 5. Principais componentes/classes

Como o arquivo não contém classes JavaScript próprias, “classes” abaixo refere-se principalmente às classes CSS/estilísticas relevantes e aos componentes estruturais identificáveis.

### 5.1 Classes CSS customizadas

#### `.glass-panel`
Responsabilidade:
- Criar painel translúcido.
- Aplicar `backdrop-filter`.
- Aplicar borda semitransparente.

#### `.neon-glow-primary`
Responsabilidade:
- Destacar componentes com efeito neon verde em hover.

#### `.neon-glow-secondary`
Responsabilidade:
- Destacar componentes com efeito neon ciano em hover.

#### `.terminal-bg`
Responsabilidade:
- Aplicar fundo quase preto para elementos com estética de terminal.

#### `.bg-grid-pattern`
Responsabilidade:
- Criar padrão de grade utilizando gradientes CSS.

---

## 6. Principais funções identificadas

### 6.1 Funções JavaScript próprias
**Nenhuma função JavaScript própria foi identificada.**

O arquivo contém configuração do Tailwind, mas não apresenta funções de negócio, handlers, classes JavaScript ou módulos próprios.

### 6.2 Comportamentos implementados por HTML/CSS
Os principais comportamentos são:
- Navegação por âncoras.
- Rolagem suave.
- Hover com mudança de borda.
- Hover com brilho neon.
- Hover que remove escala de cinza das imagens.
- Animação de entrada/rolagem indicada por `animate-bounce`.
- Indicador de sistema online com `animate-pulse`.
- Edição direta de alguns textos com `contenteditable`.

---

## 7. Modelo conceitual de dados

Não existe modelo de dados persistente no HTML.

Entidades conceituais inferidas da interface:

### Curso
Atributos:
- nome
- carga horária
- instituição
- professor
- foco

### Conhecimento
Atributos:
- nome
- categoria
- nível visual
- descrição

### Projeto
Atributos:
- nome
- descrição
- tecnologias
- imagem
- URL

### Certificação
Atributos:
- instituição
- curso
- carga horária

### Perfil
Atributos:
- nome
- cargo/descrição
- imagem

---

## 8. Projetos identificados

### Projeto 01 — Jogo Web Interativo
Tecnologias:
- HTML/JS
- ChatGPT

Descrição:
Desenvolvimento de jogo para navegador utilizando prompts estruturados para geração lógica de JavaScript e estilização CSS.

### Projeto 02 — Aplicação Java com IA
Tecnologias:
- Java
- Machine Learning Base

Descrição:
Sistema backend em Java incorporando lógicas de tomada de decisão baseadas em conceitos de inteligência artificial.

### Projeto 03 — Assistente Virtual
Tecnologias:
- Python
- NLP

Descrição:
Agente conversacional capaz de interpretar intenções e gerar respostas contextuais dinâmicas.

### Projeto 04 — Integração Multi-API
Tecnologias:
- REST APIs
- OpenAI API

Descrição:
Aplicação web conectando múltiplos serviços externos e processando dados em tempo real com auxílio de GenAI.

---

## 9. Tecnologias e dependências

### Tecnologias declaradas ou referenciadas
- HTML5
- CSS
- JavaScript
- Tailwind CSS
- Python
- Java
- APIs REST
- OpenAI API
- GitHub
- Machine Learning
- NLP
- ChatGPT

### Recursos externos
- Tailwind CSS CDN
- Google Fonts / Inter
- Google Fonts / JetBrains Mono
- Google Material Symbols
- Imagens hospedadas externamente no Googleusercontent

---

## 10. Regras e restrições identificadas

### RN-01
A navegação deve utilizar identificadores de seção.

### RN-02
O layout deve priorizar a estética escura e tecnológica definida no HTML.

### RN-03
Os projetos devem ser apresentados em cards.

### RN-04
Os conteúdos técnicos devem ser apresentados de forma visual e resumida.

### RN-05
O conteúdo deve ser responsivo para desktop e mobile.

### RN-06
Elementos interativos devem apresentar feedback visual por hover quando aplicável.

---

## 11. Lacunas e pontos a confirmar

O HTML não permite determinar:

- Backend utilizado.
- Banco de dados.
- Autenticação/autorização.
- Persistência dos conteúdos editáveis.
- URLs reais dos projetos.
- URL do GitHub.
- URL do LinkedIn.
- URL da fonte.
- Funcionalidade real do menu mobile.
- Funcionalidade do botão de certificado.
- Funcionalidade do botão Connect.
- Conteúdo de uma seção `Stack`.
- Conteúdo de uma seção `Journey`.
- Conteúdo de uma seção `Contato`.
- APIs realmente consumidas em runtime.
- Chaves ou mecanismos de autenticação da OpenAI API.
- Testes automatizados.
- Pipeline de deploy.
- Requisitos de segurança.
- Métricas de desempenho.
- Política de armazenamento ou privacidade.

---

## 12. Critérios de aceite principais

### CA-01
A página deve carregar e apresentar a navegação principal.

### CA-02
Os links existentes para seções devem realizar navegação por âncora.

### CA-03
A seção inicial deve apresentar o curso, perfil e CTAs.

### CA-04
A seção do curso deve apresentar 48h, SENAI, GenAI e Dev.

### CA-05
A trilha deve apresentar as seis etapas definidas.

### CA-06
A Knowledge Base deve apresentar os conhecimentos listados.

### CA-07
A área de projetos deve apresentar quatro cards.

### CA-08
Cada card deve apresentar nome, descrição, tecnologias e ação “Ver Projeto”.

### CA-09
A área de certificação deve apresentar o curso e o botão de certificado.

### CA-10
O rodapé deve apresentar status e links sociais.

### CA-11
A interface deve adaptar-se a diferentes larguras de tela.

### CA-12
Os elementos com `contenteditable` devem permitir edição local no navegador.

---

## 13. Resumo técnico

O artefato analisado é uma **landing page/portfólio estática**, construída em HTML com Tailwind CSS via CDN e recursos externos de tipografia, ícones e imagens.

O projeto possui forte foco visual e apresenta o percurso de aprendizagem em IA Generativa aplicada à programação. As principais áreas funcionais são apresentação do curso, conhecimentos, projetos, certificação e navegação.

Não foram encontrados no arquivo mecanismos de aplicação como classes JavaScript, funções de negócio, persistência, backend ou integração funcional implementada. As referências a OpenAI API, ChatGPT, APIs REST, Python, Java e Machine Learning aparecem principalmente como conteúdo descritivo dos projetos e competências.

**Fonte da análise:** `index.html` fornecido pelo usuário.
