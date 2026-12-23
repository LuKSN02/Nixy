# 🎙️ Portfólio da Nixy

Site portfólio da **Nixy**, fan dubladora, artista e cosplayer. É uma página única em HTML, CSS e JavaScript puro, sem frameworks e sem etapa de build.

## ✨ Funcionalidades

- **Início** com apresentação, trajetória e atalhos para os trabalhos
- **Dublagens** em cards com filtros: vídeo, ou foto do personagem com player de áudio
- **Desenhos** em galeria com visualização ampliada (as artes não são para comissão)
- **Cosplay** com várias fotos por personagem
- **Contato** com Instagram, TikTok e e-mail, com botão de copiar e links diretos
- Português e inglês, escolhidos pelo idioma do navegador ou pelo botão no topo
- Modo claro e escuro, layout responsivo e animações que respeitam a opção "reduzir movimento"

## 🚀 Como abrir

Baixe o projeto e abra o `index.html` no navegador.

As fontes vêm do Google Fonts. Sem internet, o site usa fontes do próprio sistema.

## 📁 Estrutura sugerida

```
.
├── index.html
├── README.md
├── preview.jpg  # imagem que aparece ao compartilhar o link
├── img/      # capas, desenhos e fotos de cosplay
├── audio/    # dublagens em áudio
└── video/    # dublagens em vídeo
```

As pastas de mídia são opcionais e devem ser criadas quando houver arquivos.

## ✏️ Como adicionar trabalhos

Todo o conteúdo das galerias e os contatos ficam no bloco `CONFIG`, dentro do `<script>` no fim do `index.html`. Campos vazios aparecem como "em breve".

### Dublagem

```js
{ personagem: "Nome", obra: "Nome da obra", categoria: "Cenas", tipo: "Fan dublagem",
  descricao: "Sobre a cena", capa: "img/personagem.jpg",
  audio: "audio/cena.mp3", video: "", link: "" }
```

| Campo | O que faz |
| --- | --- |
| `video` | Arquivo `.mp4` ou link do YouTube. Tem prioridade sobre o áudio |
| `audio` | Toca com a foto do personagem quando não há vídeo |
| `link` | Opcional. Mostra os botões de ver o trabalho completo e compartilhar |
| `categoria` | Precisa ser uma das listadas em `categoriasDublagem` |

Links do YouTube tocam dentro do site quando ele está publicado. Abrindo o arquivo direto do computador, aparece um botão para assistir no YouTube.

### Desenho

```js
{ imagem: "img/desenho.jpg", titulo: "Título", categoria: "Personagens", tecnica: "Digital" }
```

### Cosplay

```js
{ personagem: "Nome", obra: "Nome da obra", descricao: "Sobre o cosplay",
  fotos: ["img/cosplay-1.jpg", "img/cosplay-2.jpg"] }
```

### Contato

```js
{ nome: "Instagram", texto: "@nixy.cosp", link: "https://instagram.com/nixy.cosp" }
```

Cada contato precisa de `nome`, `texto` (o que é copiado) e `link`. Sem `link`, o botão fica desativado. Para o e-mail, use `texto: "nome@exemplo.com"` e `link: "mailto:nome@exemplo.com"`.

## 🌎 Idiomas

As frases em inglês ficam no objeto `EN`, no `<script>` do `index.html`. Se mudar um texto em português, atualize a mesma frase lá.

Nos itens do `CONFIG`, a versão em inglês é opcional e usa o sufixo `_en`, como `descricao_en`, `obra_en` ou `titulo_en`. Sem ela, aparece o texto em português. Uma categoria nova precisa ser adicionada ao `EN`.

## 🌐 Publicar no GitHub Pages

1. Envie os arquivos para o repositório.
2. Abra **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
4. Salve e aguarde o endereço aparecer na mesma tela.

## 🔗 Prévia do link

O `preview.jpg` precisa ficar na raiz, ao lado do `index.html`. Se o endereço do site mudar, atualize as tags `og:url` e `og:image` no começo do `index.html`.

## 🎨 Créditos

- Ilustração da personagem principal: _adicionar o nome e o link do artista_
- Fontes: Fraunces, Nunito e Caveat (Google Fonts)

As fan dublagens são trabalhos de fã, sem vínculo oficial. Personagens e obras pertencem aos seus respectivos donos.
