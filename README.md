# Links TechTux

Página de links do **TechTux** — tecnologia, tutoriais e notícias tech.

[![Deploy](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel&logoColor=white)](https://links-techtux.vercel.app)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](#tecnologias)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](#tecnologias)

> 🔗 **Demo:** [links-techtux.vercel.app](https://links-techtux.vercel.app)

## 📌 Sobre

Projeto estático e leve que reúne os canais oficiais do TechTux em uma única página, com foto de perfil, identificação e botões para cada rede social. Sem frameworks, apenas HTML e CSS.

## ✨ Funcionalidades

- Foto de perfil e descrição do canal
- Botões para **YouTube**, **Instagram** e **TikTok**
- Links abrem em uma nova aba (`target="_blank"`)
- Efeito de _hover_ nos botões
- Layout centralizado e simples de personalizar
- Deploy automático na Vercel a cada push

## 🗂️ Estrutura do projeto

```text
links-techtux/
├── assets/
│   ├── instagram.png
│   ├── profile.jpg
│   ├── tiktok.jpg
│   └── yotube.png
├── styles/
│   └── styles.css
└── index.html
```

## 🛠️ Personalização

| O que mudar | Onde |
| --- | --- |
| Foto, nome e descrição | `index.html` (tag `<header>`) |
| Links das redes sociais | `index.html` (atributo `href` de cada `<a class="barra-link">`) |
| Cores, tamanhos e espaçamentos | `styles/styles.css` |
| Imagens e ícones | pasta `assets/` |

As cores principais do tema são `#1c54b5` (botões), `#143d85` (hover) e `#EFEFEF` (fundo).

## 🧰 Tecnologias

- HTML5
- CSS3 (Flexbox)
- [Vercel](https://vercel.com) para hospedagem

## 👤 Autor

**Jose Jacsan** — [@JoseJacsanCode](https://github.com/JoseJacsanCode)

---

© 2026 Jose Jacsan. Todos os direitos reservados.
