# FORJA — treino de força com autorregulação

App offline-first (PWA) para rotina full-body A/B, 4x por semana, com progressão de carga
guiada por feedback e cálculo automático de anilhas dentro do seu estoque real.

---

## 1. Ponto de atenção: peso da barra

As cargas totais que você passou assumem barra de 20 kg, mas o inventário declara barra
longa de 10 kg. Com barra de 10 kg, os totais reais ficam assim:

| Exercício | Por lado | Total com barra de 10 kg | Total que você citou |
|---|---|---|---|
| Agachamento | 10 kg | **30 kg** | 40 kg |
| Supino reto | 15 kg | **40 kg** | 50 kg |
| Remada no banco inclinado (halteres, só anilhas) | 8 kg por ponta | **16 kg por halter (32 kg)** | — |
| Levantamento terra | 20 kg | **50 kg** | 60 kg |
| Desenvolvimento militar | 5 kg | **20 kg** | 30 kg |
| Afundo com halteres | 3 kg | **8 kg por halter** | 8 kg por halter |

O app trata **carga por lado como fonte da verdade** (é o que você monta na barra) e calcula
o total a partir do peso da barra configurado.

**Se sua barra for mesmo de 20 kg**, vá em *Ajustes → Barras e halteres* e mude o valor.
Todos os totais, 1RM e tonelagem se corrigem sozinhos, sem mexer nas cargas por lado.

Se as cargas iniciais estiverem leves demais na primeira sessão, não force: registre
"Baixa" e o app sobe sozinho a cada série. Em duas sessões você chega no ponto certo.

---

## 2. Estoque e o que é montável

Anilhas: 4×10 kg, 8×5 kg, 4×3 kg, 4×2 kg (100 kg no total).

- **Na barra** (2 pontas): até 50 kg por lado → 110 kg com barra de 10 kg.
- **Nos halteres** (2 halteres = 4 pontas): até 25 kg por ponta → 52 kg por halter.

Cargas por lado montáveis na barra: 0, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13… Nem todo
valor existe — o app sempre arredonda para a combinação real mais próxima e, no empate,
escolhe a mais leve e com menos anilhas.

**Caso concreto do afundo:** subir de 3 para 6 kg por ponta exigiria 8 anilhas de 3 kg
(você tem 4). O app pula direto para 5 kg por ponta → **12 kg por halter**. Isso aparece
como "Estoque de anilhas não permite" quando você tenta um passo impossível.

---

## 3. Como a autorregulação funciona

Depois da **primeira série** de cada exercício, o app pergunta como foi:

| Resposta | Significado | Séries 2 e 3 | Próxima sessão | RPE gravado |
|---|---|---|---|---|
| **Baixa** | sobraram 3+ reps | +2 kg/lado (superiores) · +3 kg/lado (inferiores) | grava a carga já aumentada | 7 |
| **Boa** | sobraram 1–2 reps | mantém | +2 ou +3 kg/lado *se* fechar as 3 séries no alvo | 8,5 |
| **Pesada** | falha ou 0 reps | −2 ou −3 kg/lado | grava a carga reduzida | 10 |

Superiores: supino, remada, desenvolvimento. Inferiores: agachamento, terra, afundo.

Nas séries 2 e 3 o feedback é opcional. Se você marcar "Pesada" na última série, o app
**não sugere aumento** para a próxima sessão, mesmo que a primeira tenha sido "Boa".

Toda sugestão de carga aparece na tela de resumo com botões − e + antes de salvar.
Você tem a última palavra.

---

## 4. Periodização — ciclo de 3 meses

12 semanas = 3 blocos de 4 semanas, 4 sessões por semana (48 sessões).

| Semana | O que acontece |
|---|---|
| 1 | Adaptação com as cargas iniciais |
| 2–3, 5–7, 9–11 | Progressão linear conforme o feedback |
| 4, 8, 12 | Deload a 65% (ajustável em Ajustes) |
| Ciclo novo | Reinicia com as cargas da semana 11 |

A semana avança a cada 4 sessões registradas. A tela inicial mostra o bloco atual, a data
prevista de término (início + 3 meses) e o ritmo em relação a 4 sessões por semana. O ciclo
só fecha ao completar as 48 sessões; se você treinar menos, ele passa de 3 meses.
Para treinar fora do ritmo, force a semana em *Ajustes → Ciclo*.

**Durante o deload a carga de trabalho gravada não muda.** A autorregulação continua
ativa para ajustar as séries do dia, mas o próximo bloco parte das cargas gravadas.

---

## 5. Aquecimento

Dois níveis, como você definiu: carga baixa e alongamento máximo.

- **Checklist geral** antes de tudo: elevar FC, mobilidade de tornozelo/quadril, rotação
  torácica, ombro com a barra curta, ativação de glúteo e escápula.
- **Dentro de cada exercício**: barra vazia × alvo+3 reps com pausa de 2 s no ponto de
  maior alongamento, depois 50% da carga × reps do alvo com amplitude máxima. Essas séries
  aparecem no topo do exercício e somem quando você registra a primeira série de trabalho.

Séries de aquecimento não entram na tonelagem nem no cálculo de 1RM.

---

## 6. Segurança

- **Agachamento e supino**: travas do suporte reguladas na altura do ponto mais baixo,
  sempre. Sem travas, pare com 2 repetições na reserva — não vá à falha.
- **Terra e desenvolvimento em pé**: não têm trava. Se travar, devolva a barra ao chão à
  frente dos pés.
- **Afundo**: espaço livre atrás e ao lado; se perder o equilíbrio, solte os halteres para
  fora e para trás.

O aviso específico de cada exercício aparece na tela durante a execução.

---

## 7. Tempo de sessão

Alvo abaixo de 60 min. Somando aquecimento, séries, descansos padrão e troca de anilhas,
os dois treinos ficam na faixa de **35 a 50 min** — o limite superior é o dia em que a
autorregulação manda subir carga e você precisa remontar a barra entre séries. O
cronômetro da sessão fica no topo da tela e, se passar de 1 hora, o resumo avisa.

Descansos padrão (editáveis): agachamento 2:45 · supino 2:45 · remada 2:00 · terra 3:00 ·
desenvolvimento 2:30 · afundo 1:45.

---

## 8. Dados

- **Registro por série**: data, ciclo, semana, exercício, carga por lado, carga por
  implemento, carga total, anilhas usadas, repetições, feedback, RPE, descanso real.
- **Indicadores por exercício** (aba Evolução): volume total e por sessão, maior carga, variação do 1RM, reps por série, % de sessões com alvo cumprido, intensidade média (% do 1RM), RPE médio, descanso médio, frequência semanal e gráfico de volume por sessão. Deload fica fora da variação de 1RM, da taxa de alvo e da intensidade.
- **1RM estimado** pela fórmula de Epley: `1RM = peso × (1 + reps ÷ 30)`.
- **Gráfico** por exercício com carga total (linha cheia) e 1RM estimado (tracejada).
  Pontos em âmbar são sessões de deload.
- **Exportação** em CSV (separador `;`, decimal com vírgula, abre direto no Excel) e JSON.
- **Importação** de JSON restaura tudo — use para trocar de aparelho.

Tudo fica no `localStorage` do aparelho. Exporte o JSON de vez em quando.

---

## 9. Instalar e publicar

### Usar direto
Abra o `index.html` no celular. Funciona, mas sem service worker fora de um servidor.

### Publicar no Vercel (recomendado)
```bash
cd forja
npx vercel --prod
```
Não há build: é um site estático. O `vercel.json` já garante que o `sw.js` não fique
cacheado entre deploys.

### Instalar no celular
- **Android/Chrome**: menu ⋮ → *Instalar app* (ou o botão em Ajustes).
- **iPhone/Safari**: Compartilhar → *Adicionar à Tela de Início*.

Depois de instalado, funciona 100% offline.

---

## 10. Estrutura

```
forja/
├── index.html          app inteiro (HTML + CSS + JS, ~67 KB)
├── manifest.json       metadados do PWA
├── sw.js               service worker, cache-first
├── vercel.json         headers de deploy
├── icon-192.png
├── icon-512.png
└── icon-maskable.png
```

Nenhuma dependência externa, nenhuma requisição de rede em uso normal — só o link
opcional de vídeos de técnica, que abre uma busca no YouTube.

---

## 11. Alarme, notificações e tela ligada

- **Alarme**: ao zerar o descanso o app toca e vibra repetidamente até você tocar na tela
  (máx. ~35 s). Desative em *Ajustes → Timer e avisos*.
- **Tela ligada**: durante o treino o app pede ao celular para não apagar a tela e religa a
  trava ao voltar para o app.
- **Aviso com o app fechado (Web Push)**: ao iniciar o descanso, o app chama
  `POST /api/descanso`; a função do Vercel espera o tempo restante e envia o push. Funciona
  com a tela apagada e o app fechado.
  - Descansos acima de 280 s não usam push (limite da função); valem o alarme e o aviso locais.
  - Pular, +30 s e −30 s invalidam o aviso anterior (o app grava o id do descanso vigente).
  - O aviso usa o som e a vibração de notificação do sistema; não é um alarme do relógio,
    não fura o modo silencioso nem o "Não perturbe".
  - iPhone: só com o app instalado na tela de início (iOS 16.4+).

### Ativar o push (uma vez)

1. As chaves estão em `vapid-keys.txt` (fora do Git, ver `.gitignore`).
2. No Vercel: *Project → Settings → Environment Variables*, criar `VAPID_PUBLIC_KEY` e
   `VAPID_PRIVATE_KEY` com os valores do arquivo (Production, Preview e Development).
3. Fazer deploy (`git push`). A chave pública também fica em `index.html` (`VAPID_PUBLIC`);
   se gerar novas chaves, atualize os dois lugares e todos os aparelhos precisam permitir de novo.
4. No celular: reinstale o app, abra *Ajustes → Permitir notificações* e use
   *Testar aviso (10 s)*; feche o app e espere.
5. A função precisa de duração até 300 s (Hobby com Fluid compute, padrão em projetos novos).
   Se o deploy recusar `maxDuration: 300`, ative o Fluid compute em *Settings → Functions*.

Segurança: a função só aceita chamadas do próprio domínio, endpoints dos serviços de push
conhecidos e texto fixo. Qualquer pessoa com a URL do seu app e uma inscrição válida poderia
disparar avisos nela; a inscrição é secreta e fica só no aparelho.

## Treino de emergência (sem equipamento)
Card na tela inicial. Só peso do corpo: agachamento com pausa, flexão, ponte unilateral, flexão pike, afundo reverso, superman com puxada de cotovelos e prancha. 3 séries cada, descanso de 60 s, cerca de 40 min, esforço com 2–3 repetições na reserva (repetível em 48 h). Progressão dupla por repetições/segundos. Fica em `emerg`, fora do ciclo, das cargas, da reentrada e dos gráficos de força; sincroniza entre aparelhos (união por id). Limite: não há estímulo de puxada real sem apoio ou carga.

## Troca de exercícios (volta de dez/2026)
- **Remada unilateral (serrote)** substitui a remada com 2 halteres. Implemento `halterUni`: um halter, cabo sem peso, só anilhas; a carga é "kg por ponta" (halter = 2 × lado). Reps contadas por lado.
- **Elevação pélvica com barra** substitui o afundo (Treino B: terra, militar, elevação pélvica).
- Remada e afundo ficam arquivados: continuam no histórico e nos gráficos, mas saem dos treinos e da lista de cargas.
- Migração única (`mig.volta2026`): cargas-base = última carga com série limpa (agachamento 25, supino 23, terra 35, militar 10, remada unilateral 10, elevação 12 kg por lado) e reentrada recalculada pelo tempo parado (22–45 dias: 75% → 85% → 92%).

## Robustez e progressão (v11)
- Importar JSON: valida estrutura (sessões, ids duplicados), mostra treinos do arquivo vs. do aparelho e pede confirmação. Guarda o estado anterior; "Desfazer a última importação" em Ajustes.
- Cópias automáticas: as 3 últimas, gravadas ao salvar cada treino (`forja.auto`), com botão Restaurar. Não substituem o JSON exportado (ficam no mesmo navegador).
- Recorde: ao salvar o treino, aviso se o 1RM estimado (Epley) superou o melhor anterior. Deload não conta.
- Platô: etiqueta "platô (3 sessões sem ganho)" quando o 1RM estimado das 3 últimas sessões de trabalho (sem deload/reentrada) não supera as duas anteriores.

## Atualizar o app (v12)
Ajustes > "Buscar atualização do app": apaga os caches `forja-*`, remove o service worker e recarrega. localStorage (treinos, sessão, chave de sync) não é tocado. O service worker serve do cache e atualiza em segundo plano, por isso uma versão nova normalmente só aparece na 2ª abertura.
