<div align="center">

# 🎂 Bday 2.0

### Uma festa de aniversário inteira dentro de uma página.

**Um presente digital pra Maria Eduarda pelos 18 anos** — com bolo de verdade pra soprar as velas, carta, vales, mural de recados e música. Tudo em um único arquivo HTML, sem cadastro e sem servidor.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![Zero dependencias](https://img.shields.io/badge/zero_dependencias-ff6b9c?style=for-the-badge)](#)

🎉 **Abrir o presente:** https://allyxzs.github.io/bday/

![Demonstração da festa de aniversário](assets/demo.gif)

</div>

---

## 💌 A história

Em julho de 2025, a Allyson fez uma página simples pra comemorar os 18 anos da sua amiga **Maria Eduarda, a Duda**: um presente clicável, uma carta escrita com carinho e uma chuva de pétalas.

A **versão 2.0** transforma essa página na festa que ela merecia desde o começo — sem mudar uma palavra da carta original.

## ✨ O que tem na festa

| Atração | O que acontece |
|---|---|
| 🎁 **O presente** | A festa começa aqui: clique no presente e o confete explode |
| 🎂 **Bolo com 18 velas** | Clique em cada velinha pra apagar — ou sopra todas de uma vez e faça um pedido |
| ⏳ **Contagem regressiva** | Dias, horas, minutos e segundos pro próximo aniversário (a data pode ser corrigida no ⚙️) |
| 🌸 **Flores que desabrocham** | Toque em cada flor e ela revela um pedacinho da carta |
| 💌 **A carta** | O texto original, agora com os parágrafos de verdade (na v1 tudo virava um bloco só) |
| 🎁 **Vales pra resgatar** | Cinema, brigadeiro, playlist e abraço — validade: pra sempre |
| 💬 **Mural de recados** | Quem visita deixa um recado, que fica guardado no navegador |
| ♪ **Parabéns pra você** | A melodia toca de verdade, sintetizada no navegador — sem nenhum arquivo de áudio |
| 🎉 **Confete a qualquer hora** | Botão no rodapé pra chover confete quando der vontade |

## 🖼️ Por dentro

### A entrada — clique no presente
![Tela inicial com o presente](assets/print-home.png)

### O bolo — 18 velas pra soprar
![Bolo de aniversário com 18 velas](assets/print-bolo.png)

### A carta
![Carta de aniversário](assets/print-carta.png)

### Vales e mural de recados
![Vales de presente e mural de recados](assets/print-mural.png)

## 🚀 Como usar

**Abrir a festa:** https://allyxzs.github.io/bday/

**Rodar no computador:**
```bash
git clone https://github.com/allyxzs/bday.git
cd bday
# abra docs/index.html no navegador — não precisa instalar nada
```

> ⚙️ **A data do aniversário está errada?** Clique no ⚙️ ao lado da contagem e digite o dia certo no formato DD/MM. Ela fica salva no navegador.

## 🧰 Tecnologias

- **HTML + CSS + JavaScript puro** — um único `docs/index.html`, zero build, zero dependência pra rodar.
- **WebAudio API** — a melodia de "Parabéns pra você" é sintetizada com osciladores, sem arquivo de som.
- **localStorage** — guarda os recados do mural e a data do aniversário, só no navegador de quem visita.
- **Google Fonts (Pacifico)** — a tipografia festiva dos títulos.

## 🔒 Privacidade

Não tem servidor, não tem conta e nada é enviado pra lugar nenhum. Os recados do mural ficam salvos no `localStorage` do navegador de quem escreveu — cada visitante vê os seus próprios recados.

## 🐛 Corrigido nesta versão

- **A carta virava um paredão de texto** — na v1, as quebras de parágrafo do texto original se perdiam no HTML. Agora a carta tem os parágrafos, a letra capitular e a respiração que ela merece (sem mudar nenhuma palavra).
- **A chuva de pétalas duplicava** — cada vez que o presente era aberto, 30 pétalas novas eram criadas por cima das antigas. Agora a chuva é recriada do zero, sempre com 30 pétalas.
- **O título ficava com sombra estranha** — `text-shadow` atrás de texto com gradiente e `color: transparent` criava um borrão rosa. Agora o brilho usa `drop-shadow`, do jeito certo.
- **Presente inacessível por teclado** — agora dá pra abrir com Enter ou Espaço também.

## 📁 Estrutura

```
bday/
├── docs/
│   ├── index.html          # a festa inteira (HTML + CSS + JS)
│   └── .nojekyll           # GitHub Pages
├── assets/
│   ├── demo.gif
│   ├── print-home.png
│   ├── print-bolo.png
│   ├── print-carta.png
│   └── print-mural.png
└── README.md
```

## 📜 Histórico

- **v2.0.0 — 08/12/2026 — "A Festa"** 🎉 — super update: bolo com 18 velas, contagem regressiva, flores que desabrocham, vales, mural de recados, música sintetizada, confete a qualquer hora e 4 correções.
- **v1.0 — 23/07/2025** — primeira versão: presente clicável, carta, flores, confete e chuva de pétalas.

---

<div align="center">

Feito com 💗 pra Duda — porque 18 anos merecem uma festa que nunca acaba.

**com amor, Allyson ❤️**

</div>
