# estrategias.md — Estratégias e Decisões do Projeto

> Registra decisões técnicas, de produto e de arquitetura já tomadas. O Claude não questiona nem sugere mudar o que está aqui — apenas aplica.

---

## Stack definida

| Camada | Tecnologia | Observação |
|--------|------------|------------|
| Frontend | Vanilla HTML5 / CSS3 / JS | Alta performance e carregamento rápido para SEO. |
| Backend | N/A | Landing Page puramente estática. |
| Ferramentas | Instaloader (Python) | Script para baixar fotos e vídeos do Instagram (`baixar_insta.py`). |
| Deploy | Hostinger (ou similar) | Arquivos estáticos puros, sem build step. |

---

## Arquitetura

Landing Page estática no modelo Single Page (âncoras), projetada com foco absoluto em conversão mobile e tempo de carregamento. O uso de bibliotecas externas foi restrito ao mínimo possível (apenas Bootstrap Icons) para maximizar o PageSpeed e diminuir a taxa de rejeição de cliques em anúncios (Google Ads).

---

## Decisões técnicas registradas (ADRs simplificados)

### [001] Vanilla CSS em vez de Tailwind ou Bootstrap
- **Decisão:** Escrever CSS puro (`style.css`) sem frameworks utilitários.
- **Motivo:** O cliente não tinha preferência e o site é pequeno o suficiente para que o Vanilla CSS resulte no menor tamanho de arquivo possível. Facilita muito a manutenção do layout visual "Premium" customizado.
- **Alternativas descartadas:** TailwindCSS, Bootstrap.
- **Data:** 2026-05

### [002] Vídeo Nativo de Fundo no Hero
- **Decisão:** Usar a tag `<video>` para um vídeo de background na primeira dobra (`Hero Section`).
- **Motivo:** Passar um aspecto hiper-profissional instantâneo assim que a página é carregada.
- **Alternativas descartadas:** YouTube iframe (lento para carregar, marca d'água, controles que estragam o design).
- **Data:** 2026-05

### [003] Script Python para Download de Mídia
- **Decisão:** Criação de um script local `baixar_insta.py` usando `instaloader`.
- **Motivo:** Evitar bloqueios do Instagram. O cliente usa a própria máquina para fazer scraping manual sob demanda e salva os arquivos limpos.
- **Data:** 2026-05

---

## Estratégia de produto

- **MVP / fase atual:** Lançamento de Landing Page para receber tráfego orgânico e pago (Google Ads). Foco total em clique no botão de WhatsApp.
- **O que está fora do escopo agora:** Painel administrativo, formulários complexos de e-mail (usamos contato direto via link `wa.me`).

---

## Integrações externas

| Serviço | Finalidade | Status |
|---------|------------|--------|
| Google Avaliações | Prova social estática | Implementado via texto |
| WhatsApp (wa.me) | Conversão/Lead | Implementado |
