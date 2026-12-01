<p align="center">
  <img src=".github/capa.svg" width="100%" alt="Paola Bevilacqua: psicóloga online" />
</p>

<p align="center">
  <a href="https://paola-bevilacqua.vercel.app"><img src="https://img.shields.io/badge/ver%20no%20ar-000000?style=for-the-badge&logo=vercel&logoColor=white&labelColor=000000" alt="Ver no ar" /></a>
  <img src="https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=white&labelColor=000000" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-000000?style=for-the-badge&logo=css3&logoColor=white&labelColor=000000" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white&labelColor=000000" alt="JavaScript" />
  <img src="https://img.shields.io/badge/WhatsApp-000000?style=for-the-badge&logo=whatsapp&logoColor=white&labelColor=000000" alt="WhatsApp" />
</p>

## Sobre
Landing page feita para a psicóloga **Paola Bevilacqua**, que atende online. O site explica como funciona a terapia online e leva o visitante direto ao agendamento pelo WhatsApp.

## O que ele faz
- Apresenta a profissional, as modalidades de atendimento e as etapas até a primeira conversa.
- Reúne perguntas frequentes e política de privacidade.
- Todos os botões de agendamento abrem o WhatsApp com mensagem pré-preenchida.
- Registra o clique em cada botão (`agendar_click`, com o local do botão) no `dataLayer`.
- Mostra aviso de cookies e só carrega a tag de medição (Google Tag Manager ou Google Tag) depois do aceite. A personalização de anúncios fica sempre negada.
- Traz dados estruturados e metadados Open Graph para busca e compartilhamento.
- Por cuidado ético da área, não exibe valores de sessão nem depoimentos.

## Tecnologias
| Camada | Ferramentas |
|---|---|
| Páginas | HTML5 |
| Estilo | CSS3 (fontes Google: Merriweather, Poppins, Quicksand) |
| Lógica | JavaScript puro |
| Hospedagem | Vercel |

## Como rodar
Site estático, sem build. Abra `index.html` no navegador ou:

```bash
npx serve .
```

## Estrutura
```
index.html                     página principal
politica-de-privacidade.html   política de privacidade
styles.css                     estilos
main.js                        WhatsApp, cookies, medição, animações
assets/                        fotos, texturas e ícones
LEIA-ME.md                     pendências e notas de publicação
```

---
<sub>Feito por <a href="https://github.com/matheuscassiano07">Matheus Cassiano</a> · <a href="https://linkedin.com/in/matheus-cassiano-">LinkedIn</a></sub>
