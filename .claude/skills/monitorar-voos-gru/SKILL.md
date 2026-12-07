---
name: monitorar-voos-gru
description: Monitora preços de passagens Irlanda (Shannon/Cork/Dublin) → São Paulo GRU para março de 2027 (2 adultos + bebê de colo) lendo alertas de preço no Gmail e pesquisando na web; avisa o usuário quando o preço estiver dentro da meta. Use quando pedirem para checar/monitorar os voos da viagem ao Brasil.
---

# Monitor de voos Irlanda → GRU (março 2027)

## Viagem
- 2 adultos + 1 bebê de colo (3–4 meses). Pelo menos 1 mala de 23 kg incluída.
- Origem: SNN (preferida), ORK, DUB. Destino: GRU.
- Ida: 08–11/03/2027. Volta: 23–25/03 ou 30–31/03/2027 (evitar 26–29/03, Páscoa).
- Máximo 1 escala de até ~5 h (mínimo 1h45). Bilhete único (nunca separados).

## Faixas (por ADULTO, ida e volta, com mala)
- ≤ €520 → 🟢 COMPRE JÁ
- €521–600 → 🟢 Dentro da meta (compre em 24–48 h)
- €601–680 → 🟡 Aceitável (comprar se já for depois de 20/01/2027)
- > €680 → 🔴 aguardar
Se o alerta mostrar o total para 3 passageiros: (total − ~€120 do bebê) ÷ 2. Se mostrar só 1 adulto, use direto.

## Passos (seja econômico: no máximo ~6 chamadas de ferramenta)
1. Gmail: `search_threads` com
   `newer_than:2d (from:google.com OR from:skyscanner OR from:kayak OR from:momondo OR subject:(price alert OR alerta de preço OR preço OR price)) (GRU OR "São Paulo" OR "Sao Paulo")`.
   Leia só as mensagens de alerta das últimas ~26 h e extraia: origem, datas, companhia, escalas/duração da conexão, preço.
   Leia também e-mails promocionais recentes de TAP, Iberia, KLM, Air France, BA e LATAM que falem de Brasil/São Paulo.
   Somente leitura: nunca envie, apague ou altere e-mails.
2. WebSearch (modo standard, 2–3 buscas), por exemplo: "Dublin São Paulo flight sale March 2027", "Shannon to Sao Paulo cheap flights", "TAP OR Iberia OR KLM Brazil sale Ireland".
   Considere só ofertas datadas dos últimos 7 dias que cubram março de 2027.
3. Classifique o melhor achado em uma das faixas. Descarte o que tiver conexão > 5h30, 2+ escalas, bilhete separado ou datas fora da janela.
4. Responda em português, em no máximo 8 linhas:
   faixa · preço/adulto · total estimado da família · rota/companhia · datas · conexão · onde comprar (link) · se a mala está incluída.
   Se nada estiver em 🟢/🟡, a resposta é só: "Sem oportunidade hoje (melhor visto: €X)".
5. Se a data de hoje for depois de 15/02/2027, acrescente: "Já passou da janela ideal; se ainda não comprou, compre a melhor opção ≤ €750, e me peça para desligar este monitor."

Plano completo: `viagem-gru/PLANO.md`.
