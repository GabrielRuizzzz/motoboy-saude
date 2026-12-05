# Apresentação final — Motoboy Saúde (5 minutos)

**Slides:** 7 · **Divisão:** Gabriel (abertura e problema), Gustavo (pesquisa, solução e demonstração), David (arquitetura, negócio e fechamento)

| Tempo | Quem | Slides |
|---|---|---|
| 0:00 a 1:10 | Gabriel | 1 Capa, 2 Problema |
| 1:10 a 3:15 | Gustavo | 3 Pesquisa, 4 Solução e demonstração ao vivo |
| 3:15 a 5:00 | David | 5 Arquitetura e privacidade, 6 Negócio, 7 Próximos passos |

---

## Gabriel — Slides 1 e 2 (cerca de 1 minuto)

"Boa tarde, professor Robson e pessoal. Somos Gabriel, Gustavo e David, e apresentamos o **Motoboy Saúde**, um aplicativo de saúde e segurança para motoboys, dentro do ODS 3.

Todo dia, milhares de motoboys passam horas no trânsito para entregar o que a gente pede. Só no Brasil, são cerca de 500 mil entregadores por aplicativo. Na cidade de São Paulo, 334 motociclistas morreram no trânsito de janeiro a agosto deste ano, um recorde da série. E só 19,4% dos motociclistas de app têm cobertura previdenciária. Ou seja: quem entrega para todo mundo quase não tem quem cuide dele."

## Gustavo — Slides 3 e 4 e demonstração (cerca de 2 minutos)

"Para entender o problema de perto, perguntamos a 19 motoboys. Quase um terço, 31,6%, já sofreu acidente trabalhando. Mais da metade sente dor lombar e estresse. E 68,4% disseram que usariam um app como esse, e outros 26,3% disseram que talvez.

Com base nisso, o MVP tem cinco funções: lembretes de pausa e água, um botão de emergência, um mapa de saúde e pontos de apoio, dicas de saúde e um painel da região.

Vou mostrar o app funcionando." *(passar para o celular ou computador com o app aberto)*

**Roteiro da demonstração (cerca de 60 segundos):**
1. Mostrar a tela de consentimento (LGPD) já aceita e a tela Início.
2. O lembrete de 1 minuto, ligado antes de começar, dispara com som e mensagem: "O app avisa o motoboy a hora de beber água ou fazer uma pausa."
3. Tocar em **Emergência**: "Em um acidente, um toque abre a ligação para o 192 e uma mensagem de WhatsApp com a localização e a placa. Aqui não vamos ligar de verdade."
4. Passar rápido por Mapa e Região: "O painel mostra os números reais de São Paulo."

## David — Slides 5, 6 e 7 (cerca de 1 minuto e 45 segundos)

"Tecnicamente, o app é um PWA, que se instala no celular sem loja, e está publicado no GitHub Pages. Ele usa a localização do aparelho, o telefone, o WhatsApp e o Google Maps. Na versão final, entram o Firebase para login e os dados abertos do Infosiga e do CNES.

Sobre privacidade, seguimos a LGPD por padrão: consentimento claro, placa e contato opcionais, localização só na emergência e botão para apagar os dados. O professor pediu que verificássemos isso, e a análise está no repositório.

No negócio, o app é gratuito para o motoboy, porque 52,6% só usariam de graça. Quem paga são plataformas como iFood, 99 e Rappi, que ganham com menos acidentes e afastamentos, além de parcerias e do setor público. E para crescer sem anúncio, vamos buscar notícias, grupos de motoboys e associações.

Os próximos passos são o login com Firebase, os dados reais e mais testes com motoboys. Tudo está no nosso repositório no GitHub, com o vídeo de demonstração. Rode com saúde, volte pra casa. Obrigado!"

---

## Antes de apresentar

- [ ] Abrir o app no celular ou no computador e **permitir a localização**
- [ ] Ligar o **lembrete de 1 minuto** durante a fala do Gustavo sobre a pesquisa, para disparar na demonstração
- [ ] Deixar o **vídeo** aberto em outra aba como plano B (internet ou localização falhando)
- [ ] Testar o som e o brilho da tela
- [ ] Ensaiar com cronômetro: ficar entre 4:30 e 5:00

## Perguntas que podem fazer

| Pergunta | Resposta curta |
|---|---|
| Os números são reais? | Sim, de IBGE, Atlas da Violência e Infosiga SP. A pesquisa com 19 motoboys é própria, e a amostra é pequena, então indica tendências. |
| O botão chama o SAMU sozinho? | Não existe API pública do SAMU. O app abre a ligação para o 192 e o usuário confirma; a integração automática é evolução futura. |
| E a LGPD? | Consentimento, dados opcionais, coleta mínima e opção de apagar. A análise está em docs/lgpd.md. |
| Como o projeto ganha dinheiro? | Licença para plataformas de entrega, parcerias e setor público. O valor por entregador ainda é uma hipótese a validar. |
| O que ainda é simulado? | A lista de lugares do mapa e os números fixos do painel. A versão final lê dados abertos. |
| Qual a relação com Linguagens Formais e Autômatos? | O fluxo dos lembretes é um autômato finito (desligado, contando, alerta de água, alerta de pausa), e a placa pode ser validada por uma expressão regular. |
