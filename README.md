# ProjetoGram

Oi! Esse é o meu primeiro projetinho sério de front-end 😅  
É uma recriação da **tela de login antiga do Instagram (aquela de 2022)**, feita só com HTML e CSS. Eu fiz querendo aprender na prática como as coisas funcionam, e também para colocar no meu currículo.

![Tela de login](assets/main-foto.png)

## Por que eu fiz isso

Eu comecei a estudar programação recentemente e queria um projeto para fixar o que estava aprendendo. Como a tela de login do Instagram é bem conhecida, pensei: "vou tentar reproduzir ela sem copiar o código de ninguém, só olhando e montando do meu jeito".

No começo pareceu simples, mas depois fui percebendo os detalhes: o espaço entre os campos, a cor do botão, a borda do card, o rodapé... acabei aprendendo bastante mexendo neles.

## O que tem no projeto

- A tela de login com o logo, campo de usuário e senha e o botão "Entrar"
- Um link para ir para a tela de cadastro
- A tela de cadastro (`signup.html`) com o botão de Facebook, o "ou" e os campos (celular/email, nome completo, usuário e senha)
- Os botinhos da App Store e Google Play
- O rodapé com os linkzinhos (About us, Support, Blog...)
- Uma versão que se ajusta quando abre no celular (a foto da esquerda some e os campos ficam menores)

## O que eu usei

Só o básico mesmo:

- **HTML** para montar a estrutura das páginas
- **CSS** para deixar bonito e organizado (usei flexbox, umas variáveis de cor e as "media queries" para o celular)
- As imagens que eu separei na pasta `assets`

Não usei JavaScript, nem framework, nem nada pronto. Tudo escrito na mão. Isso ajudou a entender melhor como as coisas funcionam por baixo.

## Como abrir

É bem fácil: é só abrir o arquivo `index.html` no navegador. Não precisa instalar nada.

Se quiser rodar como se fosse um site de verdade, abre o terminal na pasta do projeto e escreve:

```bash
python -m http.server 8000
```

Depois entra em `http://localhost:8000`. Pra ir no cadastro, clica em "Cadastre-se" ou abre o `signup.html`.

## Como os arquivos estão organizados

```
Projetogram/
├── index.html        (a tela de login)
├── signup.html       (a tela de cadastro)
├── style.css         (onde ficam todos os estilos)
├── assets/
│   ├── logo.png
│   ├── main-foto.png
│   ├── appstore.png
│   └── googleplay.png
└── README.md         (esse arquivo aqui)
```

## Coisas que eu aprendi fazendo

- Como organizar os arquivos de um projeto (separar HTML, CSS e imagens)
- Como usar o flexbox para centralizar e alinhar as coisas
- Como usar variáveis no CSS para não repetir a mesma cor várias vezes
- Como fazer o layout se adaptar para telas menores
- Que é importante prestar atenção nos detalhes pequenos — foi o que mais me ajudou a chegar perto da tela original

Ainda tenho muito o que aprender, mas esse projeto me deu um pouco mais de confiança pra continuar. 🙂

---

Feito por Thomas Clemente — [meu GitHub](https://github.com/27Clemente).  
*Projeto só pra estudar. Não tenho nada a ver com o Instagram/Meta, haha.*
