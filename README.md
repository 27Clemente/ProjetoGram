# ProjetoGram

Recriação da **tela de login do Instagram (versão antiga, a utilizada em 2022)** em HTML e CSS puro, com uma página de cadastro complementar. Projeto desenvolvido para fins de estudo e para constar no currículo como demonstração de domínio de HTML5 e CSS3.

![Tela de login](assets/main-foto.png)

## Sobre o projeto

O objetivo foi reproduzir fielmente a interface clássica do Instagram de 2022, sem frameworks ou bibliotecas externas — apenas HTML semântico e CSS. A página de login traz o layout em duas colunas (imagem ilustrativa à esquerda e formulário à direita), o card branco com borda cinza clara, os campos de usuário e senha, o botão azul de entrada, o link para cadastro, os botões das lojas de aplicativos e o rodapé com links em caixa alta.

Também foi implementada a **página de cadastro** (`signup.html`), seguindo o mesmo padrão visual, com o botão "Entrar com Facebook", o divisor "ou" e os campos de número/email, nome completo, nome de usuário e senha.

## Funcionalidades

- Tela de login com logo, campos de telefone/usuário/e-mail e senha
- Botão de entrada estilizado e link para a página de cadastro
- Página de cadastro com botão "Entrar com Facebook", divisor "ou" e formulário completo
- Seção "Obtenha o aplicativo" com botões da App Store e Google Play
- Rodapé com links (About us, Support, Blog, Press, API, Jobs, Privacy, Terms, etc.)
- Layout responsivo: a coluna de imagem some em telas menores e os campos se ajustam em dispositivos móveis

## Tecnologias utilizadas

- **HTML5** — estrutura semântica das páginas
- **CSS3** — flexbox, variáveis CSS (`custom properties`), media queries e unidades relativas
- **Recursos visuais** — imagens PNG (logo, foto ilustrativa e botões das lojas)

Sem JavaScript, sem frameworks e sem dependências externas.

## Estrutura de arquivos

```
Projetogram/
├── index.html          # Página de login
├── signup.html         # Página de cadastro
├── style.css           # Estilos compartilhados (inclui responsividade)
├── assets/
│   ├── logo.png        # Logo "Projetogram" em estilo manuscrito
│   ├── main-foto.png   # Imagem ilustrativa da coluna esquerda
│   ├── appstore.png    # Botão de download da App Store
│   └── googleplay.png  # Botão de download da Google Play
└── README.md
```

## Como executar

Basta abrir o arquivo `index.html` no navegador. Não é necessário instalar nada nem rodar um servidor.

Se preferir servir os arquivos localmente, execute na pasta do projeto:

```bash
python -m http.server 8000
```

E acesse `http://localhost:8000` no navegador. Para ir à tela de cadastro, clique em **Cadastre-se** ou acesse `signup.html`.

## Decisões de implementação

- **Variáveis CSS:** cores principais (fundo `#FAFAFA`, azul do botão `#0095f6`, bordas `#e6e6e6`) foram centralizadas em `:root`-like variables dentro de `body`, facilitando manutenção e consistência entre as duas páginas.
- **Flexbox:** usado para centralizar o conteúdo e organizar o formulário verticalmente, reproduzindo o alinhamento da interface original.
- **Responsividade:** duas media queries (`850px` e `560px`) escondem a imagem lateral em telas menores e reduzem a largura dos campos no celular.
- **Semântica e acessibilidade:** uso de `lang="pt-br"`, `meta viewport`, `alt` nas imagens e `user-select: none` em textos puramente decorativos.

## O que este projeto demonstra

- Domínio de HTML5 semântico e organização de arquivos
- Domínio de CSS3: flexbox, variáveis, pseudo-elementos, bordas e arredondamentos
- Implementação de layout responsivo com media queries
- Atenção a detalhes visuais na recriação de uma interface real
- Boas práticas de acessibilidade e estrutura de projeto

## Autor

Projeto criado por Thomas Clemente — [GitHub](https://github.com/Thomas-Clemente).

---

*Recriação educacional da interface do Instagram de 2022. O ProjetoGram não é afiliado ao Instagram/Meta.*
