# ☕ Clube de Fidelidade — Café Encantado

Aplicação web *single-page* (SPA) *mobile-first* desenvolvida para digitalizar o programa de fidelidade de uma cafeteria, unindo experiência do cliente, regras antifraude e coleta estruturada de dados para análise de negócio.

![Mockup do App Café Encantado]([./assets/mockup-cafe-encantado.jpg](https://github.com/cutefuguu/coffeeshop-loyalty-program/blob/50535997c57574efd70d405e84c791e699211371/assets/POST/1.png))

---

## ✨ Funcionalidades

### Experiência do Cliente
* **Cadastro e Check-in rápido:** Identificação pelo WhatsApp com máscara automática e persistência em nuvem.
* **Cartão Fidelidade Digital (10 selos):** Acompanhamento visual em tempo real do progresso de visitas.
* **Roleta Encantada de Brindes:** Ao completar 10 visitas, o cliente desbloqueia o sorteio de recompensas (descontos progressivos, fatia de torta/bolo ou bebida grátis).

### Regras de Negócio e Antifraude
* **Validação por Geolocalização (GPS):** Cálculo de distância real via **Fórmula de Haversine** (raio de 100m) para garantir que o check-in seja feito presencialmente.
* **Trava de 1 check-in por dia:** Bloqueio automático por número de telefone/data local (`YYYY-MM-DD`).
* **Confirmação por PIN:** Validação do atendente antes de liberar a roleta e zerar o cartão, preservando o histórico de visitas totais acumuladas.

### Área do Gestor & Dados
* **Dashboard em tempo real:** Métricas de clientes cadastrados, check-ins totais/do dia, resgates e clientes elegíveis (`10/10`).
* **Controle operacional:** Switch sincronizado na nuvem para ativar/desativar a exigência de GPS em casos de exceção.
* **Exportação para Análise de Dados (CSV):** Geração de bases em UTF-8 (com BOM, prontas para Excel e Google Sheets) separadas em **Clientes** e **Histórico de Visitas/Resgates** (incluindo dia da semana, horário e brinde sorteado).

---

## 🛠️ Tecnologias Utilizadas

* **Front-end:** HTML5, CSS3, [Tailwind CSS](https://tailwindcss.com/) e JavaScript (ES Modules)
* **Banco de Dados:** [Firebase Cloud Firestore](https://firebase.google.com/docs/firestore) (SDK modular v10+)
* **Geolocalização:** Geolocation API + Fórmula de Haversine
* **Hospedagem:** Netlify

---

## 🗄️ Estrutura do Banco de Dados (Firestore)

* `clientes`: documentos indexados pelo telefone (apenas dígitos), armazenando dados cadastrais, `cartao_atual`, `visitas_totais`, `recompensas_resgatadas` e `ultima_visita`.
* `historico_visitas`: registro de cada evento (`check-in` ou `resgate`) com `data`, `hora`, `dia_da_semana`, `brinde_sorteado` e `timestamp` do servidor.
* `configuracoes/geral`: flags operacionais do sistema (como `exigir_gps`).

---

## 🚀 Como executar localmente

1. Clone o repositório:
   ```bash
   git clone [[https://github.com/cutefuguu/fidelidade-cafe-encantado.git](https://github.com/cutefuguu/fidelidade-cafe-encantado.git)](https://github.com/cutefuguu/coffeeshop-loyalty-program)
