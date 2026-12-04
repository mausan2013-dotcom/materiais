# Materiais — gestão de materiais (PWA para Android e PC)

App irmão da Ferramentaria: controla **consumíveis, peças de reposição e EPI** da equipe de manutenção de vagões.
A equipe conta o estoque, o app calcula o consumo e, na análise semanal, gera a reserva para repor até o estoque padrão. Mesmos logins e níveis de acesso da Ferramentaria.

## Arquivos
- `index.html` — o app inteiro (funciona sem internet)
- `manifest.webmanifest`, `sw.js`, `icon-*.png` — instalação na tela inicial e uso offline (só valem hospedado em HTTPS)
- `supabase/01-tabelas-materiais.sql` — tabelas `mat_config`, `mat_itens`, `mat_movs`, regras de acesso e visões

## Como funciona (v3.0 — caixas amarelas)
- **Caixas**: 10 caixas amarelas, uma por posto (Ajustes → "número; posto"). Todo material ativo existe em todas as
  caixas, com o mesmo mínimo e máximo (lista atual: 12 itens, mín. 5 / máx. 15 — `importar-caixas-amarelas.txt`).
- **Contagem**: caixa por caixa, como no formulário em papel — caixa, turno, nome e matrícula CS de quem contou
  (equipe em Ajustes: "nome; matrícula"). Todos os itens da caixa precisam ser contados (zero se não tiver).
  Usado = anterior − contado. Primeira contagem de uma caixa não gera consumo.
- **Saldo por caixa** = última contagem da caixa + abastecimentos registrados depois dela.
- **Reserva — análise semanal** (supervisor/programador): por caixa, máximo − saldo − já reservado e não recebido
  (regra do usuário: **sempre completa até o máximo**; o mínimo é só alerta). A reserva soma as caixas e guarda quanto
  é de cada uma. Caixa **nunca contada fica fora** da conta (aviso). Total editável; o que passar da soma fica "sem caixa".
  Nº SAP opcional; compartilhar em texto e CSV.
- **Recebimento**: informa o total que chegou por item; o app distribui nas caixas na ordem da reserva e soma ao saldo
  de cada uma. Parcial → "Recebida em parte"; "Encerrar" devolve o restante para a próxima sugestão.
  **Abastecimento avulso** na tela da caixa para material fora de reserva.
- **Estorno** (supervisor): de contagem (saldo da caixa volta ao da anterior) e de abastecimento (volta a constar como falta).
- **Relatórios**: consumo por caixa e por turno, materiais mais usados com média semanal, reservas, aguardando
  recebimento; filtro por caixa; CSV de consumo e de saldo das caixas; imprimir/PDF; resumo em texto.
- **PC**: menu lateral a partir de 900 px. No celular, Ajustes fica no ícone do topo.

## Nuvem (Supabase) — mesmo projeto da Ferramentaria
- Projeto `blizyewnlcyaxizwlzdk`. Usa `perfis` e `eh_supervisor()` do script 04 da Ferramentaria: supervisor lá é
  supervisor aqui (também faz o papel de programador). Rodar `supabase/01-tabelas-materiais.sql` (pode rodar de novo).
- Caixas ficam em `mat_config` (dados->caixas). Tabelas: `mat_config`, `mat_itens`, `mat_contagens`, `mat_reservas`, `mat_movs` (recebimentos/entradas).
  Técnico grava só contagens e só altera as que ele mesmo lançou (coluna `autor`); estorno só supervisor.
- Sincronização igual à da Ferramentaria; estorno sempre prevalece. Chaves locais com prefixo `materiais_`.
- Excel/Power BI: `v_mat_caixas_saldo` (saldo, reservado e repor por caixa), `v_mat_contagem_linhas`, `v_mat_reserva_linhas`,
  `v_mat_movimentacoes`.

## Versão 1.0 (05/10/2026)
- Primeira versão: cadastro/importação, retirada em lote, devolução, entrada, inventário, estorno, alertas,
  relatórios com CSV/PDF, nuvem com níveis de acesso, layout celular + PC.
- Testada localmente (Playwright, Pixel 7 e 1366×860, modo sem nuvem). Nuvem ainda não testada: depende do script SQL.

## Versão 2.0 (05/10/2026)
- Pedido do usuário: em vez de lançar retiradas, a equipe **conta** e o sistema calcula a diferença e a **reserva**.
- Sai a tela de retirada/devolução e o EPI por colaborador. Entram contagem, análise semanal de reserva com
  acompanhamento até o recebimento, estoque padrão e setor no cadastro.
- Testada localmente (Playwright, Pixel 7 e 1366×860, sem nuvem). Nuvem ainda não testada.

## Versão 3.0 (05/10/2026)
- Lista real recebida (formulário "Materiais das caixas amarelas"): 12 itens, mín. 5 / máx. 15, 10 caixas por posto.
- Saldo, contagem, reserva e recebimento passam a ser por caixa. Setores saem (o posto fica na caixa).
- SQL atualizado (visão `v_mat_caixas_saldo`). Testada localmente com os 12 itens reais e 10 caixas.
- Caixas 01 a 10 já vêm cadastradas (sem nome de posto). Programador da reserva: caique@ferramentaria.app (supervisor).
- Publicado em 05/10/2026: https://mausan2013-dotcom.github.io/materiais/ (atualizar com `publica-materiais`).
- v3.1 (05/10/2026): botão "Carregar os 12 materiais das caixas amarelas" (supervisor, lista embutida, ids fixos `mat-<SAP>`: não duplica). Sincronização testada com nuvem simulada (supervisor → técnico → supervisor).
- v3.2 (14/10/2026): **contagem geral no retorno da folga**, ligada à escala do app Revistamento (mesmo ciclo 6,6,14,14,22,22,R,F; deslocamento A6 B4 C2 D0 vs 01/10/2026; código copiado, não depende de nuvem). No 1º dia de serviço (06–14) após a folga da equipe, todas as caixas devem ser contadas: cartão no Início com n de 10, bolinhas por caixa (verde = no turno, azul = depois do turno, laranja = falta, vermelho = não contada), cor/selo em cada caixa, ⏳ na tela Contar, quadro da escala (ret = borda laranja, ★ a vir, ✓ completa, ✕ incompleta) e tabela "Contagem geral no retorno" nos Relatórios. Turno sugerido na contagem = equipe em serviço pela escala (adicionado "Turno D"). Só cobra retornos depois da 1ª contagem do app.
- v3.3 (18/10/2026): **foto obrigatória da caixa ao encerrar cada contagem**. Só câmera ao vivo (getUserMedia, sem opção de galeria/arquivo); a imagem sai com marca d'água (data, hora com segundos, caixa, turno, responsável). Sem foto não encerra. A foto fica no aparelho (IndexedDB) e sobe ao Storage privado `mat-fotos` quando há sinal; a tela da contagem mostra a foto (baixa da nuvem em outros aparelhos). Precisa rodar `supabase/02-fotos-materiais.sql` no Supabase (sem ele as fotos ficam pendentes no aparelho e o ☁ mostra a quantidade). Contagens antigas ficam "sem foto".
- v3.5 (27/11/2026): botão **Exportar PDF** na tela do material (aba Materiais → material): gera no próprio app (sem internet) um PDF "Onde tem o material" com total, caixas com saldo, tabela por caixa (saldo, situação, contado em) e últimos abastecimentos; no celular abre o compartilhar (WhatsApp etc.), no PC baixa o arquivo. Disponível para todos os níveis.
- v3.6 (02/12/2026): **correção de caixas que sumiam**. Causa: se a internet caía no meio da sincronização, o controle de envio era salvo sem os dados; ao reabrir, o aparelho mandava a lista velha (ou a de fábrica, 01 a 10) por cima da nuvem. Agora os dados são gravados a cada página recebida; aparelho que perdeu os dados baixa tudo de novo; ajustes de fábrica nunca sobem; antes de enviar ajustes, caixas que só a nuvem tem são mantidas. `supabase/03-protege-caixas.sql` faz a mesma proteção no banco (vale para aparelhos ainda desatualizados). Lista recuperada em `recuperacao/`.
- v3.7 (02/12/2026): **limpeza semanal do aparelho** (pedido do usuário; o analista usa a base na sexta). A partir de sábado 05/12, na primeira sincronização de cada semana, as contagens antigas (e fotos já enviadas) saem só do celular/PC; a nuvem guarda tudo. Ficam as 2 últimas de cada material por caixa, as da semana, o retorno em andamento e o que ainda não subiu. Relatórios do app passam a começar no sábado. Sem login (modo local) nada é apagado.
- v3.8 (04/12/2026): **correção do "Erro ao sincronizar (sem espaço para salvar no aparelho)"**. O localStorage tem uns 5 MB para o endereço github.io inteiro (dividido com a Ferramentaria e o link antigo do Revistamento) e encheu; como a falha ao gravar interrompia a sincronização, nada era enviado. Agora dados, sessão e controle de envio ficam no IndexedDB (`materiais_dados`), gravados na mesma transação; a passagem é automática na 1ª abertura e o espaço antigo só é liberado depois de a cópia ser conferida. Se o aparelho não conseguir salvar, o envio continua e o app avisa. Sem IndexedDB, segue no localStorage. Testada no Chromium e no WebKit com nuvem simulada (inclusive o erro reproduzido na v3.7).
