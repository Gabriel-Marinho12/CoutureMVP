# Couture: plano de growth

> **Versão 1, 30/11/2026.** Parte do `SPEC.md` v2 (a fonte da verdade do
> negócio) e da revisão completa deste repositório. Cada recomendação diz em
> que evidência se apoia: estudos revisados por pares, dados de mercado com
> fonte, a legislação em vigor e, quando for o caso, práticas consolidadas de
> mercado (sinalizadas como tal). As referências completas estão na seção 14.
> Onde não há dado, o plano diz isso e propõe como medir. Números marcados
> como **hipótese** servem para dimensionar o trabalho; não são benchmarks.

## Sumário

1. [Resumo](#1-resumo)
2. [O que a revisão do repositório encontrou](#2-o-que-a-revisão-do-repositório-encontrou)
3. [A conta de cada peça](#3-a-conta-de-cada-peça)
4. [Princípios: o que a evidência diz para este negócio](#4-princípios-o-que-a-evidência-diz-para-este-negócio)
5. [Para quem: clientes e designers](#5-para-quem-clientes-e-designers)
6. [Métricas e medição](#6-métricas-e-medição)
7. [Canais](#7-canais)
8. [Experimentos priorizados](#8-experimentos-priorizados)
9. [Roteiro com datas](#9-roteiro-com-datas)
10. [Depois da Fase 0](#10-depois-da-fase-0)
11. [O atendimento, passo a passo](#11-o-atendimento-passo-a-passo)
12. [Riscos e salvaguardas](#12-riscos-e-salvaguardas)
13. [Checklist para publicar a vitrine](#13-checklist-para-publicar-a-vitrine)
14. [Referências](#14-referências)

---

## 1. Resumo

**Onde a Couture está.** A Couture é uma marca e loja de roupas de luxo
feitas sob encomenda a partir de desenhos de designers independentes, que
recebem royalty sobre a margem de cada peça (SPEC §1 e §2). Está na Fase 0. A
vitrine estática está pronta para receber conteúdo real, mas ainda não pode ir
ao ar: faltam fotos das pilotos, designers reais, dados da empresa, a política
de frete e a revisão jurídica. Ainda não houve venda, então não existe nenhum
dado de demanda.

**O que é crescer agora.** Nesta fase, crescer não é comprar tráfego. É provar
com poucas peças o que o SPEC §3 pergunta: que há quem pague por estas peças e
espere por elas, que a margem real paga o royalty e que a produção entrega
qualidade de luxo no prazo. O custo que mais pode ser perdido são as pilotos
(cerca de R$ 1.000 por design, SPEC §3.2). Por isso, a primeira alavanca de
growth é escolher, com dados de comportamento, quais desenhos viram piloto
(experimento E01).

**A tese.** O motor de uma marca de luxo sob encomenda é a recomendação, não a
mídia. O ciclo começa no designer e na comunidade dele, passa pelos primeiros
clientes, por uma espera bem cuidada e por uma entrega impecável, e volta como
presente, indicação e conteúdo de clientes para a próxima edição. Mídia paga
entra pequena, para medir, e só cresce se o custo por pedido couber na margem.

**Decisões desta semana** (cada uma destrava as seguintes):

1. **Nome da marca** (SPEC §7.6). "Couture" tende a ser descritivo para
   roupas, o que pode impedir o registro como marca e dificulta a busca
   (§12.1). Decidir antes de criar domínio, perfil, embalagem e etiquetas.
2. **Empresa, contador e advogado** (SPEC §7.2 e §7.3). Sem nome empresarial,
   CNPJ e endereço a vitrine não pode ir ao ar (Decreto 7.962/2013, art. 2º).
3. **Parceiro de produção** (SPEC §3.1), com orçamento real de piloto.
4. **Calendário.** Abrir as vendas em 08/03/2027 e fechar a janela em
   04/04/2027, último dia para pagar e receber antes do Dia das Mães
   (09/05/2027). A justificativa está na §9.1.
5. **Medição.** Planilha de pedidos, etiquetas do WhatsApp Business e links
   com `utm_` (§6) prontos antes do primeiro post.

| | Fase 0 |
|---|---|
| **North Star** | Peças entregues no prazo e sem defeito, por mês |
| **Indicador semanal** | Encomendas pagas |
| **Meta (SPEC §3)** | Pelo menos 8 encomendas pagas na janela de 4 semanas, margem real igual ou maior que a planejada, prazo cumprido, nenhuma devolução por defeito e os 2 designers querendo continuar |

---

## 2. O que a revisão do repositório encontrou

Todo o repositório foi lido (59 arquivos) e os testes do backend rodados. O que
estava errado foi corrigido nesta mesma branch.

| Área | O que havia | O que foi feito |
|---|---|---|
| Direção do produto | `README.md`, `PRODUCT.md` e `CLAUDE.md` §1 ainda descreviam o SaaS Web3, direcionamento que o SPEC substituiu em 03/11 (o módulo Solana ficou congelado para a Fase 2) | Reescritos a partir do SPEC, como o SPEC §6 pedia |
| Vitrine, build | No Windows (CRLF), cada rebuild mudava todos os hashes `?v=` e a versão do service worker sem nada ter mudado | `.gitattributes` com LF, saída gravada em LF e hash com fim de linha normalizado |
| Vitrine, preço no Pix | `round()` arredonda metades para o par: R$ 890 com 5% aparecia como R$ 846, menos desconto do que o anunciado | Arredondamento para baixo com `Decimal`: nunca menos que o percentual divulgado (CDC, art. 30) |
| Vitrine, prévia pública | O GitHub Pages já publica `/vitrine/site/` com conteúdo de exemplo, indexável por buscadores | `noindex` em todas as páginas enquanto houver bloqueio |
| Vitrine, exigências legais | Endereço físico e frete não eram exigidos (Decreto 7.962/2013, art. 2º, II e IV); o bloqueio dos textos jurídicos era fixo no código | Novos bloqueios, `marca.frete` e `marca.textos_legais_revisados`; meio de desistência na página de trocas (art. 5º) |
| Vitrine, compartilhamento | Sem `og:image` nem `og:url`: o link de uma peça no WhatsApp saía sem foto | Open Graph completo quando `url_publica` existir |
| Vitrine, medição | Não havia como saber de onde vinha cada pedido | `Ref.:` na mensagem do WhatsApp a partir de `utm_source` e `utm_campaign`, sem cookies (§6.4) |
| Vitrine, texto | O retrato do designer dizia "Foto da piloto em breve" | "Retrato em breve" |
| Registro Solana (congelado) | Duas quebras das regras de segurança do `CLAUDE.md`: outro ateliê podia tomar um design legado que falhou, e o replay idempotente de certificado devolvia 429 no limite de gasto; nome do certificado divergente entre a blockchain e os metadados | Corrigidos, com testes de regressão (34 testes passando) |
| Site antigo (`frontend/`, raiz do GitHub Pages) | Prometia "prova de autoria" e registro "permanente" | Texto corrigido para "prova datada de posse", como manda o `PRODUCT.md` |

---

## 3. A conta de cada peça

Pelo SPEC §2.2:

```
margem da peça  = preço − (produção + taxas de pagamento + embalagem + frete subsidiado)
royalty         = 35% a 40% da margem
contribuição    = margem − royalty      (o que sobra para a Couture)
```

No exemplo hipotético do SPEC, o preço de R$ 1.800 dá margem de cerca de
R$ 1.030, royalty de R$ 360 a R$ 412 e **contribuição de R$ 618 a R$ 670 por
peça**. O que isso significa para o growth:

1. **Cada piloto se paga com cerca de 2 peças vendidas.** São R$ 1.000 de
   piloto divididos por R$ 618 a R$ 670 por peça, ou 1,5 a 1,6 peça, antes de
   foto, contratos e divulgação. Um design que vende 0 ou 1 peça dá prejuízo, e
   a curadoria e o E01 existem para evitar isso.
2. **Teto para o custo de aquisição.** Enquanto a recompra não for medida, cada
   cliente vale uma peça. A regra deste plano: um canal pago só cresce se o
   custo por pedido pago ficar em até 1/3 da contribuição (cerca de R$ 200 no
   exemplo). Os outros 2/3 pagam as pilotos e os custos fixos.
3. **O parcelamento é a maior taxa da conta.** No link de pagamento do
   Mercado Pago (página oficial, consultada em 30/11/2026), o Pix custa 0,99%,
   e o cartão, 4,98% para receber na hora (3,99% para receber em 30 dias).
   Parcelar sem acréscimo para o comprador soma uma taxa de parcelamento, que
   em 6× é de 9,96%. Numa peça de R$ 1.800, isso dá:

   | Forma de pagamento (receber na hora) | Taxa | Custo |
   |---|---|---|
   | Pix | 0,99% | R$ 17,82 |
   | Cartão à vista | 4,98% | R$ 89,64 |
   | Cartão em 6× sem juros | 4,98% + 9,96% = 14,94% | R$ 268,92 |

   As somas são nossas, a partir das taxas publicadas; confira as taxas da
   conta antes de fechar preços. O exemplo do SPEC não diz que taxa assume.
   Parcelar é o normal em moda: no 1º semestre de 2026, só 26% do gasto com
   cartão em roupas, sapatos e acessórios foi à vista, e 58,5% foi em até 6×
   (ABECS). Por isso:
   - refazer a margem planejada com a taxa de cada forma de pagamento;
   - avaliar uma parcela mínima (por exemplo, R$ 200), que limita o número
     de parcelas sem juros das peças mais baratas (decisão em aberto no SPEC
     §7.4);
   - receber na hora custa cerca de 1 ponto a mais que em 30 dias e resolve o
     risco de pagar a produção antes de receber (SPEC §2.3);
   - registrar a taxa real de cada pedido (`taxas_pagamento` na planilha).

   Cada cliente que escolhe o Pix em vez de 6× economiza para a Couture cerca
   de R$ 251 em taxas (R$ 268,92 − R$ 17,82) numa peça de R$ 1.800, bem mais
   que os R$ 90 do desconto de 5%.
4. **Peça de entrada não pode dar prejuízo.** O custo de produção não cai com
   o preço. Uma peça mais barata (um lenço, por exemplo) baixa a barreira de
   confiança da primeira compra, mas precisa ter margem própria.

---

## 4. Princípios: o que a evidência diz para este negócio

### 4.1 Raridade real, sem urgência fabricada

- **Regra:** edição limitada, numerada, declarada e cumprida. Nada de contagem
  regressiva, falsas "últimas unidades" ou estoque inventado.
- **Evidência:** a escassez de oferta (edição limitada) aumenta mais o desejo
  por produtos de consumo ostensivo do que a escassez causada pela procura
  (Gierl & Huettl, 2010). Mensagens de quantidade limitada funcionam melhor que
  as de tempo limitado, sobretudo em marcas simbólicas (Aggarwal, Jun & Huh,
  2011). Na revisão de 41 estudos de Lynn (1991), a escassez aumenta o valor
  percebido com efeito confiável, mas pequeno: a raridade ajuda, não faz o
  produto sozinha. Crescer sem perder a raridade é o problema central da
  gestão do luxo, que recorre a táticas de "raridade virtual" (Kapferer,
  2012). E escassez falsa é publicidade enganosa (CDC, art. 37, §1º).
- **Na prática:** "edição de 30 peças, numeradas" (a vitrine já mostra). Dizer
  "restam X" só quando for verdade e significativo, por exemplo com menos de um
  terço da edição disponível. Entregar o cartão "peça nº 7 de 30".

### 4.2 Desconto não é alavanca

- **Regra:** nenhuma liquidação, cupom ou Black Friday.
- **Evidência:** em mais de oito anos de dados de painel de um bem de consumo,
  as promoções de preço tornaram os clientes mais sensíveis a preço e a
  promoções, e a publicidade fez o contrário (Mela, Gupta & Lehmann, 1997). Na
  gestão do luxo, as regras são contraintuitivas (Kapferer & Bastien, 2009):
  entre as "anti-leis" do livro dos mesmos autores estão "o luxo define o
  preço, o preço não define o luxo" e "não responder à demanda crescente"
  (Kapferer & Bastien, *The Luxury Strategy*, 2009).
- **Na prática:** o desconto no Pix é uma condição de pagamento, permitida e
  de informação obrigatória (Lei 13.455/2017; Lei 10.962/2004, art. 5º-A), que
  repassa uma taxa menor (§3). Apresentá-lo como condição à vista, nunca como
  promoção. O Pix já responde por cerca de 42% do e-commerce brasileiro (2025,
  segundo a EBANX com dados da PCMI e o Global Payments Report 2026). As
  recompensas por indicação não são em dinheiro (§4.7).

### 4.3 O preço é um sinal de qualidade

- **Regra:** preços redondos (R$ 1.500, não R$ 1.497), sem final 9.
- **Evidência:** o preço tem efeito positivo sobre a qualidade percebida (Rao
  & Monroe, 1989). Preços redondos combinam com compras guiadas por emoção, e
  preços quebrados, com compras racionais (Wadhwa & Zhang, 2015). Em anúncios
  de varejistas de maior qualidade, o final 99 faz o preço parecer de
  liquidação e prejudica a imagem de qualidade (Schindler & Kibarian, 2001).
- **Na prática:** a faixa de preço de cada design é testada com reservas pagas
  (E01), nunca com promoções.

### 4.4 Curadoria e ofício dão status ao designer novo

- **Regra:** comunicar "selecionado e produzido pela Couture", com o nome do
  designer em destaque e o processo à vista (modelagem, prova, costura,
  acabamento).
- **Evidência:** em marcas de moda de luxo, rotular uma coleção como "criada
  por usuários" reduz a demanda, porque os produtos parecem de qualidade menor
  e deixam de sinalizar status (Fuchs, Prandelli, Schreier & Dahl, 2013).
  Estudantes de moda não são "usuários", mas o mecanismo vale: o cliente
  precisa enxergar competência em quem cria e em quem produz. O carisma do
  criador, encenado com arte na loja, constrói o luxo (Dion & Arnould, 2011),
  e o culto do designer é uma das alavancas centrais do luxo (Kapferer, 2012).
  Produtos feitos à mão são percebidos como "feitos com amor" e preferidos,
  sobretudo como presente para quem se ama, e não para pessoas distantes
  (Fuchs, Schreier & van Osselaer, 2015).
- **Na prática:** contar a história e a formação do designer sem títulos que
  soem amadores; "estudante" aparece na ficha do designer, não na manchete.

### 4.5 Personalização curta, com padrão já escolhido

- **Regra:** manter o cardápio fechado do SPEC (2 ou 3 valores por opção, um
  deles pré-selecionado, como a vitrine já faz) e a ficha que resume a escolha.
- **Evidência:** a disposição a pagar por relógios desenhados pelo próprio
  cliente foi, em média, cerca de 100% maior que pelos modelos padrão (Franke &
  Piller, 2004), em parte pela sensação de "fui eu que fiz" (Franke, Schreier
  & Kaiser, 2010). Mas o excesso de opções atrapalha
  quando a escolha é complexa ou a preferência é incerta (Chernev, Böckenholt
  & Goodman, 2015), e na média dos estudos o efeito é perto de zero, com grande
  variação (Scheibehenne, Greifeneder & Todd, 2010).

### 4.6 A espera faz parte da experiência

- **Regra:** o "diário da peça" (E03): três fotos durante a produção (corte,
  costura, acabamento), enviadas pelo WhatsApp.
- **Evidência:** esperar por uma compra é mais prazeroso para experiências do
  que para bens materiais (Kumar, Killingsworth & Gilovich, 2014). Em serviços
  on-line, mostrar o trabalho feito para o cliente fez as pessoas preferirem
  esperar mais (Buell & Norton, 2011). E uma espera necessária pode sinalizar
  qualidade e aumentar a intenção de compra e a satisfação quando a qualidade
  importa e é desconhecida (Giebelhausen, Robinson & Cronin, 2011), o caso de
  uma marca nova. A hipótese deste plano é que uma peça feita para a pessoa
  pode ser vivida como experiência, se a espera for contada.
- **O contraponto:** para roupa comum, entrega mais rápida vende mais (Fisher,
  Gallino & Xu, 2019). A espera só vale se for de produção e estiver explicada;
  depois de pronta, a peça sai no mesmo dia.

### 4.7 Recomendação vale mais que mídia

- **Regra:** presente e indicação no centro do plano (E09), conteúdo de
  clientes com autorização de imagem e designers como canal (E04).
- **Evidência:** nos cadastros de um site de rede social, as indicações boca a
  boca tiveram efeito mais duradouro e elasticidade bem maior que as ações de
  marketing tradicionais: 0,53 no longo prazo, cerca de 20 vezes a dos eventos
  de marketing (Trusov, Bucklin & Pauwels, 2009; o número está na versão de
  trabalho do artigo). Num banco alemão, clientes indicados deram mais margem,
  ficaram mais tempo e valeram pelo menos 16% mais (Schmitt, Skiera & Van den
  Bulte, 2011). Recompensas aumentam a indicação,
  principalmente entre conhecidos distantes e para marcas menos fortes (Ryu &
  Feick, 2007), o caso de uma marca nova. As pessoas compartilham para cuidar
  da própria imagem, regular emoções, buscar informação, criar vínculo e
  persuadir (Berger, 2014).
- **Na prática:** em luxo, a recompensa é acesso e cuidado (prioridade na
  próxima edição, iniciais de cortesia), não desconto (§4.2). Foto de cliente
  só com autorização por escrito (Código Civil, art. 20; Súmula 403 do STJ).

### 4.8 Decidir por comportamento, não por opinião

- **Regra:** enquete não decide piloto; reserva paga decide (E01). Todo
  experimento tem critério de decisão escrito antes de começar (§8).
- **Evidência:** a disposição a pagar declarada supera a real; em 28 estudos,
  a razão mediana entre o valor declarado e o pago foi de 1,35, com casos
  muito maiores (Murphy, Allen, Stevens & Weatherhead, 2005). A intenção de
  compra prevê pior as vendas de produtos novos (Morwitz, Steckel & Gupta,
  2007). Vender antecipado pode ser lucrativo quando o comprador ainda está
  incerto sobre o valor (Xie & Shugan, 2001). Na moda, adiar o compromisso de
  produção dos itens imprevisíveis até os primeiros sinais de venda aumentou o
  lucro de uma fabricante de roupas de esqui (Fisher, Hammond, Obermeyer &
  Raman, 1994; Fisher & Raman, 1996); o modelo sob encomenda e o E01 levam essa
  ideia ao limite. Num ensaio randomizado com 116 startups italianas, as
  treinadas para formular e testar hipóteses mudaram de rumo com mais
  frequência e tiveram desempenho melhor, inclusive em receita (Camuffo,
  Cordova, Gambardella & Spina, 2020).

### 4.9 Responder rápido, e sempre uma pessoa

- **Regra:** primeira resposta em até 15 minutos no horário de atendimento
  (E05). Fora dele, mensagem de ausência com o horário de retorno.
- **Evidência:** com dados do Alibaba (tablets) corrigidos para autosseleção, o
  chat ao vivo aumentou a probabilidade de compra em cerca de 16% e ajudou mais os
  vendedores com poucas avaliações (Tan, Wang & Tan, 2019), o caso de uma
  marca nova. Numa auditoria de 2.241 empresas americanas (estudo de mercado,
  não revisado por pares), o tempo médio de resposta a contatos on-line foi de
  42 horas entre as que responderam em até 30 dias, e 23% nunca responderam;
  os autores mostram que o contato esfria em poucas horas (Oldroyd, McElheran
  & Elkington, 2011).
- **Sobre IA no atendimento** (SPEC §5): num experimento de campo com mais de
  6.200 clientes, revelar no início que quem atende é um robô reduziu as
  compras em mais de 79% (Luo, Tong, Fang & Qu, 2019). Esconder também não é
  bom caminho: o CDC exige informação clara ao consumidor, e a autorregulação
  vai na direção da transparência (o guia do CONAR de 2026 a pede para conteúdo
  feito com IA). Se a IA entrar, que seja para preparar respostas que uma
  pessoa revisa e envia.

### 4.10 Marca discreta, para quem reconhece o ofício

- **Regra:** monograma de linha fina, nome do designer, cartão numerado e
  embalagem; nada de logomania.
- **Evidência:** consumidores ricos com pouca necessidade de status preferem
  sinais discretos, e os que precisam de status, sinais ostensivos (Han, Nunes
  & Drèze, 2010). A estética da marca já fala com o primeiro grupo.

---

## 5. Para quem: clientes e designers

### 5.1 Clientes

**O trabalho que a pessoa quer resolver** (o "job to be done" de Christensen,
Hall, Dillon & Duncan, 2016): "quero uma peça única e bem-feita, com
história, para mim ou para dar de presente, e aceito esperar por ela."

Hipóteses de segmento a testar na Fase 0 (não são dados):

| Hipótese | Por que pode comprar | Risco principal | Como medir |
|---|---|---|---|
| H1. Rede do designer (família, colegas, seguidores) | Vínculo com quem criou | Alcance pequeno | Pedidos com `Ref.: designer-*` |
| H2. Quem compra para presentear (Dia das Mães) | Efeito do feito à mão em presentes (§4.4) | Tamanho de outra pessoa | Pergunta "é presente?" na planilha |
| H3. Compradoras de moda autoral em São José dos Campos e São Paulo | Já pagam por design e acabamento | Não conhecem a marca | Pedidos por Instagram, provador e anúncios |

Barreiras e respostas:

| Barreira | Resposta |
|---|---|
| Confiança numa marca nova | CNPJ e endereço visíveis, política de trocas clara, atendimento por uma pessoa, pagamento pelo Mercado Pago, fotos reais |
| Tamanho | Tabela de medidas, confirmação de medidas antes de pagar, provador presencial, acessórios de tamanho único |
| Espera | Prazo claro em toda a jornada (SPEC §2.3) e diário da peça (§4.6) |
| Preço | Ofício visível, raridade real e parcelamento sem juros |

O que os dados brasileiros dizem sobre essas barreiras:

- 48,1% dos brasileiros já abandonaram uma compra por não confiar no site ou
  no app, motivo que só perde para o frete caro (75,6%) (Serasa Experian,
  Relatório de Identidade e Fraude 2025).
- 64% descartam uma loja com reputação ruim no Reclame Aqui (pesquisa do
  Reclame Aqui divulgada pelo SBT News em 29/09/2026; amostra não informada).
- Entre quem compra pelo celular, o que mais desagrada é o custo do frete
  (40%), não poder tocar ou provar o produto (23%), a entrega lenta (16%) e a
  falta de um vendedor para tirar dúvidas (13%) (Panorama Mobile Time/Opinion
  Box, dez. 2025, n = 2.309).
- Em moda, a devolução on-line fica entre 12% e 18%, e o tamanho errado
  explica 55% das devoluções (Confi/Neotrust e E-commerce Brasil, 1º semestre
  de 2026, via Central do Varejo).

Contexto de mercado: o luxo no Brasil foi estimado em R$ 98 bilhões em 2024,
em 9 segmentos, crescendo cerca de 12% ao ano desde 2022 (Bain & Company,
2025), dos quais cerca de R$ 21 bilhões em moda e itens pessoais (Valor
Econômico, via BP Money). A Euromonitor relata que 42% dos consumidores
passaram a "comprar menos e melhor" (via Mercado&Consumo, 2026), o que combina
com peças numeradas e feitas à mão. Não encontramos estimativa publicada do
mercado de moda autoral.

### 5.2 Designers

**O trabalho que o designer quer resolver:** "quero ver meu desenho virar
produto, receber por isso e não ser copiado."

**A proposta:** royalty de 35% a 40% da margem desde a primeira peça (de 20%
a 23% do preço no exemplo do SPEC), crédito em tudo, contrato feito por
advogado, modelagem e piloto pagos pela Couture e extrato por venda (SPEC
§2.2).

**Há talento de sobra para escolher.** Em 2025, o Brasil tinha 164 cursos
superiores de moda (134 deles chamados "Design de Moda"), com 21.343
matrículas e 3.715 concluintes no ano. 43% das matrículas eram a distância
(tabulação deste plano a partir dos microdados do Censo da Educação Superior
2025, do INEP, área CINE "Moda"). A chamada de designers não precisa ficar
presa às escolas de São José dos Campos e São Paulo, e a seletividade é parte
do luxo: com tantos candidatos possíveis, a Couture pode aprovar poucos.

**O que a lei já garante e o que o contrato precisa dizer:**

- O desenho é protegido por direito autoral desde a criação, sem registro
  (Lei 9.610/1998, art. 7º, VIII, e art. 18).
- A licença deve ser escrita e listar cada uso: produção e venda das peças,
  fotos, site, Instagram, anúncios e imprensa. Sem contrato escrito, o prazo
  máximo é de cinco anos; a cessão vale só no país em que o contrato foi
  firmado, salvo cláusula em contrário; e, sem especificar os usos, o contrato
  é lido de forma restritiva, limitado ao uso indispensável à sua finalidade
  (Lei 9.610/1998, art. 49, III a VI). A cessão de direitos se faz sempre por
  escrito (art. 50). A venda internacional da Fase 2 depende de cláusula de
  território.
- Para os designs mais vendidos, o registro de desenho industrial no INPI
  protege forma e estampa por 10 anos, prorrogáveis por mais três períodos de
  5 (Lei 9.279/1996, arts. 95 e 108). O pedido custa R$ 175 com o desconto de
  50% para pessoa física, MEI, ME e EPP (tabela do INPI de 20/12/2025) e pode
  ser feito até 180 dias depois de o próprio autor divulgar o desenho (art. 96,
  §3º). Divulgar na vitrine ou no Instagram, portanto, abre um prazo. Quem
  registra e quem paga fica definido no contrato.
- Termo de sigilo com modelista e ateliê (SPEC §2.2).
- O registro na blockchain (Fase 2) é prova datada de posse, não de autoria.

---

## 6. Métricas e medição

### 6.1 North Star e árvore de métricas

**North Star: peças entregues no prazo e sem defeito, por mês.** Ela junta a
demanda (alguém pagou), a operação (prazo e qualidade) e o designer (cada peça
entregue é royalty pago). Como só aparece quatro semanas depois do pedido, a
gestão semanal usa o indicador antecedente **encomendas pagas**.

| Etapa | Métrica | Onde medir |
|---|---|---|
| Alcance | Alcance e visitas ao perfil | Instagram |
| Interesse | Visitas às páginas de peça (opcional) | Analytics sem cookies (§6.4) |
| Intenção | Conversas iniciadas no WhatsApp, por `Ref.:` | WhatsApp e planilha |
| Pedido | Fichas confirmadas (resumo enviado) | Planilha |
| Pagamento | Encomendas pagas, ticket médio, Pix ou cartão, parcelas | Mercado Pago e planilha |
| Entrega | No prazo, sem defeito, sem retrabalho | Planilha |
| Recomendação | Nota de 0 a 10, indicações feitas, fotos autorizadas | Planilha |

Do lado dos designers: candidaturas, designs aprovados, pilotos aprovadas,
peças publicadas e royalty pago por designer.

**Limites que não podem ser cruzados para crescer:** margem real abaixo da
planejada, atraso, defeito, desistência nos 7 dias e reclamação pública.

**Sobre o NPS:** com poucos clientes, a nota de 0 a 10 serve para abrir a
conversa, não como meta. A superioridade do NPS para prever crescimento não se
confirmou (Keiningham, Cooil, Andreassen & Aksoy, 2007). O que conta é o
comportamento: indicação feita e recompra.

### 6.2 Metas da Fase 0 e o que aprender

| Critério (SPEC §3) | Meta |
|---|---|
| Encomendas pagas | Pelo menos 8 na janela de 4 semanas, somando as 4 peças |
| Margem real | Igual ou maior que a planejada |
| Prazo | Cumprido em todos os pedidos |
| Devoluções por defeito | Nenhuma |
| Designers | Os 2 querem continuar |

Sem meta, mas obrigatório medir: a conversão de cada etapa, o custo por pedido
de cada canal, o tempo até a primeira resposta, a taxa de tamanho certo, a
parcela de pedidos que são presente e os motivos de perda.

### 6.3 Quanto alcance é preciso (cenários, não benchmarks)

`pedidos = visitantes das páginas de peça × taxa visita→conversa × taxa conversa→pagamento`

| Visita → conversa (**hipótese**) | Conversa → pagamento (**hipótese**) | Conversas para 8 pedidos | Visitantes necessários |
|---|---|---|---|
| 2% | 25% | 32 | 1.600 |
| 2% | 40% | 20 | 1.000 |
| 5% | 25% | 32 | 640 |
| 5% | 40% | 20 | 400 |

Na primeira semana da janela de vendas, troque as hipóteses pelas taxas reais
e recalcule quanto alcance falta.

### 6.4 Como medir sem cookies

1. **Links com `utm_`.** Todo link de divulgação leva `utm_source` (e, se
   útil, `utm_campaign`). O site guarda os dois só na aba e a mensagem do
   WhatsApp chega com `Ref.: origem/campanha` (o `utm_medium` é ignorado).
   Use minúsculas, sem espaço nem acento; o site remove outros caracteres e
   corta em 40.

   | `utm_source` | Quando |
   |---|---|
   | `instagram` | Bio, posts e stories (`utm_campaign=bio`, `reels-20270308`, `stories-20270310`) |
   | `designer-<slug>` | Link pessoal de cada designer |
   | `influenciador-<perfil>` | Cada perfil parceiro |
   | `imprensa-<veiculo>`, `evento-<nome>`, `indicacao` | Matérias, provadores e indicações |

   Exemplo: `https://<site>/pecas/<slug>/index.html?utm_source=designer-<slug>&utm_campaign=lancamento`.
2. **Uma pergunta no atendimento:** "Como você conheceu a Couture?". Ela
   captura o boca a boca que não deixa rastro em link.
3. **WhatsApp Business** (o aplicativo gratuito tem catálogo, etiquetas,
   respostas rápidas e mensagens de saudação e de ausência): etiquetas por
   etapa (novo contato, ficha enviada, pago, em produção, enviado, entregue,
   desistiu, anúncio), respostas rápidas com o roteiro da §11 e mensagem de
   ausência com o horário de retorno.
4. **Planilha privada** a partir de `docs/growth/registro-de-pedidos.csv`: uma
   linha por contato que vira lead, revista toda semana em 30 minutos. O
   repositório é público: nenhum dado de cliente entra nele.
5. **Anúncios que levam ao WhatsApp:** anúncios do Facebook e do Instagram que
   abrem uma conversa no WhatsApp podem ser otimizados para conversas, e o
   Gerenciador de Anúncios mostra as "conversas por mensagem iniciadas". A
   otimização por compra depende da API de Conversões, que exige a plataforma
   do WhatsApp Business (API), e não o aplicativo. Na Fase 0, com o
   aplicativo, marque essas conversas com a etiqueta "anúncio" e registre a
   venda na planilha.
6. **Analytics, se quiserem:** só ferramenta sem cookies e com dados
   agregados. A ANPD admite o legítimo interesse para medir audiência de forma
   agregada e sem perfis, mas recomenda consentimento para cookies de
   publicidade (Guia de cookies, 2022, p. 24 e 25). Por isso, nada de pixel da
   Meta nem remarketing na Fase 0.

---

## 7. Canais

| # | Canal | Papel | O que fazer na Fase 0 | Métrica | Base |
|---|---|---|---|---|---|
| 1 | Rede dos designers | Semente | Link próprio, kit de conteúdo, convite para o provador | Pedidos com `Ref.: designer-*` | E04; §4.7 |
| 2 | Instagram orgânico | Descoberta e prova | Processo (modelagem, prova, costura), designer e peça vestida; link na bio com `utm_` | Alcance e conversas por `Ref.:` | Dados abaixo; §4.4 |
| 3 | WhatsApp | Conversão e relacionamento | Atendimento pessoal, ficha, resumo antes de pagar, diário da peça, pós-venda | Conversa → pagamento; tempo de resposta | Dados abaixo; §4.9 |
| 4 | Lista de espera | Abertura de cada edição | Inscrição com consentimento a partir do E01 | Conversão na primeira semana | E11 |
| 5 | Provador em São José dos Campos | Confiança e tamanho | Um encontro na janela de vendas, com as pilotos | Pedidos por encontro | E06 |
| 6 | Indicação | Multiplicador | Prioridade na próxima edição ou iniciais de cortesia | Pedidos indicados | E09 |
| 7 | Anúncios que levam ao WhatsApp | Teste de escala | R$ 800, São José dos Campos e São Paulo, dois ângulos | Custo por pedido pago | E10, E02 |
| 8 | Influenciadores de porte médio | Alcance qualificado | 2 ou 3 perfis de moda autoral, com `#publi` | Custo por pedido pago | E08 |
| 9 | Imprensa local e de moda | Credibilidade | Pauta: desenho de estudante vira peça de luxo, com royalty | Menções e `Ref.: imprensa-*` | — |
| 10 | Escolas de moda | Oferta e comunidade | Chamada de designers, banca, exposição das pilotos | Candidaturas | SPEC §3 |

**Por que Instagram e WhatsApp.** O Instagram alcança 144 milhões de pessoas
com anúncios no Brasil, 67% da população (DataReportal, Digital 2027: Brazil,
nov. 2026). 73% dos usuários já compraram algo que descobriram nele, e 69%,
algo que alguém recomendou lá (Opinion Box, Instagram no Brasil 2026, n =
1.102). O WhatsApp está em 98,3% dos smartphones; 79,5% dos usuários falaram
com empresas por ele nos últimos 12 meses, e 57% desses o fizeram para comprar
(Super Panorama Mobile Time/Opinion Box, jun. 2026, n = 4.138). Entre quem
compra pelo celular, 53% já fizeram encomendas pelo WhatsApp e 39% pelo
Instagram, com as mulheres à frente no Instagram (46% contra 31% dos homens)
(Panorama Mobile Time/Opinion Box, dez. 2025). Esses números vêm de pesquisas
de mercado: não há estudo revisado por pares sobre compras pelo WhatsApp com
dados brasileiros, e por isso a Fase 0 mede o próprio funil (§6).

Sobre influenciadores: o estudo de Wies, Bleier & Edeling (2023), com 802
campanhas no Instagram, mostra que o engajamento cresce com o número de
seguidores só até certo ponto e depois cai. Ele mede engajamento, não vendas,
por isso o E08 mede pedidos. Toda publicidade com influenciador precisa ser
identificada (`#publi`, "publicidade"), como pede o guia do CONAR.

**Fora da Fase 0, e por quê:**
- **SEO em escala:** fica para a Fase 1, com páginas no servidor (SPEC §3).
  Até a vitrine poder ser publicada, ela sai com `noindex`; depois disso,
  cadastrar no Search Console.
- **Marketplaces:** cobram taxas e diluem a marca.
- **Black Friday e cupons:** ver §4.2.
- **Pixel e remarketing:** exigem consentimento (§6.4).
- **Checkout e contas:** são da Fase 1.

---

## 8. Experimentos priorizados

**Como priorizar.** Nota ICE (impacto, confiança e facilidade, de 1 a 10,
média das três), uma prática de mercado (Ellis & Brown, 2017) usada só para
ordenar. As notas iniciais são estimativas deste plano e devem ser revistas
pela equipe. A sequência real segue o calendário (§9). O backlog completo, com
hipótese, métrica e critério, está em
[`docs/growth/experimentos.csv`](docs/growth/experimentos.csv).

**Como decidir com poucos dados:**
1. O critério de decisão é escrito antes do teste (§4.8).
2. Com dezenas de pedidos, só diferenças grandes aparecem. Teste mudanças
   grandes (preço, ângulo, canal), não detalhes como a cor de um botão. Testes
   A/B formais ajudam startups (Koning, Hasan & Chatterji, 2022), mas pedem um
   volume de tráfego que a Fase 0 não terá.
3. Converse com cada cliente e com cada pessoa que desistiu, e registre o
   motivo de perda na planilha.

| ID | Experimento | Decide | ICE | Quando |
|---|---|---|---|---|
| E04 | Designer como canal | Se a rede do designer entra como critério de curadoria | 7,7 | Lançamento |
| E01 | Reserva com sinal antes da piloto | Quais designs viram piloto | 7,3 | 11 a 24/01 |
| E03 | Diário da peça | Se vira padrão de atendimento | 7,3 | Todo pedido pago |
| E02 | Ângulo de presente feito à mão | A mensagem principal da janela | 7,0 | Janela de vendas |
| E05 | Primeira resposta em até 15 minutos | O padrão e o horário de atendimento | 7,0 | Lançamento |
| E09 | Indicação com recompensa não monetária | Se o programa de indicação continua | 6,7 | Depois das primeiras entregas |
| E10 | Anúncios que levam ao WhatsApp | Se a mídia paga cresce | 6,7 | Janela de vendas |
| E11 | Lista de espera | Se a lista abre cada edição | 6,7 | Da publicação ao lançamento |
| E07 | Iniciais bordadas como opção paga | O preço das opções | 6,0 | Lançamento |
| E06 | Provador presencial | Se o encontro se repete | 5,7 | Semanas 2 e 3 da janela |
| E08 | Influenciadores de porte médio | Se vale repetir e com quem | 5,7 | Janela de vendas |

### E01, em detalhe (o experimento mais importante)

1. Pré-selecionar de 6 a 8 designs, de 3 ou 4 designers.
2. Para cada um, uma ilustração realista com o rótulo "Ilustração. A peça real
   será fotografada após a piloto." (SPEC §5; CDC, art. 37, §1º). O novo guia
   do CONAR (2026) também pede transparência sobre conteúdo feito com IA.
3. Publicar no Instagram e no WhatsApp, não na vitrine, que só mostra fotos
   reais da piloto (SPEC §4).
4. Abrir reservas por 14 dias, com sinal reembolsável (valor a definir com o
   advogado), devolvido por inteiro se a peça não for produzida ou se a pessoa
   desistir antes da produção. Os termos ficam por escrito.
5. Decisão: piloto para os 4 designs com mais reservas, desde que cada um tenha
   pelo menos 3. Se nenhum chegar a 3, rever curadoria, preço ou peça antes de
   gastar com pilotos.
6. Na janela de vendas, a reserva vira pedido e o sinal é abatido.

O termo de reserva e a regra de desistência precisam passar pelo advogado: o
art. 49 do CDC não traz exceção para peças sob encomenda.

---

## 9. Roteiro com datas

### 9.1 Por que mudar o calendário

Começando em 07/12/2026 e seguindo as semanas do SPEC §3, as pilotos cairiam
entre 21/12 e 24/01 (Natal, Ano-Novo e férias escolares; muitos ateliês param
no fim do ano) e a janela de vendas (semanas 8 a 12) iria de 25/01 a
28/02/2027, atravessando o Carnaval (06 a 10/02). Janeiro e fevereiro também concentram as
despesas de início de ano das famílias. O risco é um **falso negativo**: não
chegar às 8 encomendas por causa da época, e não do produto.

A alternativa recomendada é preparar tudo entre dezembro e fevereiro e vender
de 08/03 a 04/04/2027. Com cerca de 4 semanas de produção e 1 de envio,
04/04 é o último dia para pagar e receber antes do Dia das Mães (09/05/2027).
Assim a janela pega a motivação de presente, em que o efeito do feito à mão é
mais forte (§4.4). O custo da mudança: a decisão sobre a Fase 1 passa do começo
de março para meados de maio. O E01, em janeiro, compensa em parte, porque traz
o primeiro sinal de demanda cerca de 6 semanas antes da abertura das vendas.

### 9.2 Roteiro recomendado

| Período | Entregas |
|---|---|
| 07 a 20/12/2026 | Decisões: nome e busca de marca, CNPJ, contador, advogado. Pelo menos 2 orçamentos de piloto. Contratos modelo (licença com royalty, sigilo, termos de venda, termo de reserva). WhatsApp Business, planilha e convenção de `utm_`. Perfil do Instagram com o nome decidido. |
| 14/12/2026 a 10/01/2027 | Chamada de designers por portfólio (Instagram, Behance, indicação de professores), porque as escolas estão de férias. Pré-seleção de 6 a 8 designs. |
| 11 a 24/01 | E01 (reservas) no Instagram e no WhatsApp; abertura da lista de espera (E11). |
| 25/01 a 28/02 | Modelagem, pilotos e provas dos 4 designs escolhidos (5 semanas, com o Carnaval no meio). |
| 01 a 07/03 | Fotos das pilotos e retratos, com autorização de imagem. Preencher `catalog.json`, `build.py --strict` passando, revisão jurídica, publicação. |
| 08/03 a 04/04 | Janela de vendas: abertura para a lista, links dos designers, provador em São José dos Campos (semanas 2 e 3), anúncios que levam ao WhatsApp (R$ 800). |
| 05/04 a 09/05 | Produção e entregas, diário da peça, pós-venda (cuidados, nota, indicação, autorização de foto). |
| 10 a 16/05 | Decisão sobre a Fase 1 (§9.3). |

Se a equipe preferir manter o calendário original do SPEC, o E01 pode rodar em
dezembro junto com a busca do parceiro. Nesse caso, leia o resultado de
fevereiro como um piso da demanda, não como o teto.

### 9.3 A decisão sobre a Fase 1

| Resultado | Decisão |
|---|---|
| Todos os critérios do SPEC §3 atingidos | Fase 1 (loja própria) e segunda edição para o Dia dos Pais (pagamento até 04/07/2027) ou para o Natal (pagamento até 20/11/2027) |
| 8 ou mais pedidos, mas margem abaixo da planejada | Ajustar preço ou custo antes de construir software |
| Menos de 8 pedidos, com muitas conversas perdidas | Corrigir o motivo de perda mais frequente (preço, prazo, tamanho, frete ou confiança) e repetir uma janela curta |
| Poucas conversas | Rever canais e posicionamento antes de concluir que o produto falhou |
| Atraso ou defeito | Resolver a produção, com um segundo parceiro, antes de vender mais |
| Designers não querem continuar | Rever os termos da licença |

---

## 10. Depois da Fase 0

Se a Fase 0 der certo (SPEC §3, Fase 1):

- **Loja própria com checkout** (Pix e cartão pelo Mercado Pago), sem perder o
  atendimento: "falar com a Couture" continua em toda peça.
- **SEO:** páginas renderizadas no servidor com `schema.org/Product`, sitemap
  e Search Console, e conteúdo sobre ofício e designers.
- **Relacionamento com consentimento:** clientes recebem cada edição antes,
  além de cuidados com a peça e o aniversário da compra.
- **Programa de indicação** formal, se o E09 funcionar.
- **Cadência de edições:** duas por semestre, ancoradas em datas de presente.
- **Designers em escala:** candidatura on-line (SPEC, Fase 2), banca de
  curadoria e contrato padrão.
- **Capacidade:** um segundo parceiro de produção antes de dobrar o volume
  (SPEC §2.3).
- **Novas métricas:** recompra em 12 meses, custo de aquisição por canal,
  contribuição depois do marketing e royalty pago por designer. A retenção
  merece prioridade: em cinco empresas analisadas, melhorar a retenção em 1%
  aumentou o valor da empresa em cerca de 5%, contra 1% para a margem e 0,1%
  para o custo de aquisição (Gupta, Lehmann & Stuart, 2004).

Fase 2: registro na blockchain e certificado de autenticidade (rastreabilidade
e revenda), a linha "atelier" sob medida, o inglês e a venda internacional,
que depende da cláusula de território da licença (Lei 9.610/1998, art. 49,
IV).

---

## 11. O atendimento, passo a passo

O roteiro junta o luxo do atendimento pessoal às exigências do Decreto
7.962/2013 e do CDC.

1. **Primeiro contato, em até 15 minutos:** saudação, "como você conheceu a
   Couture?" e confirmação da peça, do tamanho e das opções da ficha.
2. **Medidas:** confirmar as medidas do corpo e, na dúvida, combinar o
   tamanho ou o ajuste antes de pagar.
3. **Resumo antes de pagar** (art. 4º, I): peça, tamanho, opções, preço total,
   forma de pagamento e parcelas, frete, prazo de produção e de entrega, número
   da edição e regra de desistência.
4. **Pagamento:** link do Mercado Pago e confirmação imediata do recebimento
   (art. 4º, III), com o `id_pedido`.
5. **Diário da peça:** fotos do corte, da costura e do acabamento (E03).
6. **Envio:** rastreio, cartão numerado, história do designer e guia de
   cuidados.
7. **Três dias depois da entrega:** como ficou, nota de 0 a 10 e o motivo,
   convite para indicar e pedido de autorização por escrito para usar fotos.
8. **Desistência em até 7 dias** (CDC, art. 49; Decreto 7.962/2013, art. 5º):
   aceitar pelo mesmo canal da compra, confirmar na hora, pedir o estorno ao
   Mercado Pago e devolver de imediato os valores pagos. Qualquer pedido do
   cliente é respondido em até 5 dias (art. 4º, parágrafo único).

**Capacidade:** aceitar só os pedidos que a produção entrega no prazo. Se
lotar, informar o novo prazo antes do pagamento, nunca depois.

---

## 12. Riscos e salvaguardas

### 12.1 O nome da marca

A Lei 9.279/1996 (art. 124, VI) não permite registrar como marca um "sinal de
caráter genérico, necessário, comum, vulgar ou simplesmente descritivo, quando
tiver relação com o produto ou serviço a distinguir", salvo com forma
distintiva suficiente. "Couture" (costura, em francês, e sinônimo de moda de
alta-costura) aplicado a roupas tende a cair nessa regra. Isso pode impedir a
exclusividade do nome e o torna difícil de encontrar em buscas, já disputadas
por um termo genérico. **Ação:** busca de anterioridade no INPI com o advogado
e decisão do nome (SPEC §7.6) antes de investir em domínio, perfil, embalagem
e etiquetas.

### 12.2 Outros riscos

| Risco | Sinal | Salvaguarda |
|---|---|---|
| Falso negativo por calendário | Poucas conversas em janeiro e fevereiro | Janela de vendas de 08/03 a 04/04 (§9.1) |
| Piloto que não vende | Design sem reservas | E01 e curadoria |
| Dependência de um único parceiro | Atraso ou fila | Dois parceiros antes de escalar (SPEC §2.3) |
| Erro de tamanho | Troca ou retrabalho | Confirmação de medidas, provador, peças de caimento tolerante, acessórios |
| Desistência de peça personalizada | Pedido de devolução em 7 dias | O CDC (art. 49) não traz exceção no texto; prever o custo na margem e validar a regra com o advogado |
| Caixa apertado com o parcelado | Produção paga antes de receber | Desconto no Pix, capital de giro reservado (SPEC §3.2) e recebimento na hora (cerca de 1 ponto a mais que em 30 dias, §3). Contas novas no Mercado Pago podem começar recebendo em 7 dias |
| Publicidade enganosa | Ilustração confundida com foto | Rótulo em toda ilustração (CDC, art. 37, §1º; guia do CONAR de 2026) |
| Influenciador sem identificação | Post sem `#publi` | Contrato exige a identificação (guia do CONAR) |
| Dados pessoais | Pixel, planilha ou dados no repositório | Nada de pixel sem consentimento; planilha privada; canal para pedidos de titulares (Resolução CD/ANPD nº 2/2022, art. 11); nenhum dado de cliente no repositório público |
| Cópia no caminho até a peça | Peça parecida no mercado | Termo de sigilo e registro no INPI dos designs mais vendidos (§5.2) |
| Reputação | Reclamação pública | Resposta rápida, política clara e solução em até 5 dias. Em livros vendidos on-line, a avaliação de uma estrela pesou mais nas vendas do que a de cinco estrelas (Chevalier & Mayzlin, 2006) |

---

## 13. Checklist para publicar a vitrine

O `python vitrine/build.py --strict` só passa quando os itens do catálogo
estão prontos; os demais são manuais.

- [ ] `marca`: `whatsapp`, `razao_social`, `cnpj`, `endereco`, `email`,
      `frete`, `url_publica` e `instagram` preenchidos.
- [ ] Advogado revisou trocas e privacidade, e `textos_legais_revisados` está
      `true`.
- [ ] Fotos reais das pilotos (retrato 3:4) e retratos dos designers, com
      autorização de imagem por escrito.
- [ ] Nenhum `"exemplo": true` no catálogo.
- [ ] `python vitrine/build.py --strict` termina com "pronta para publicar".
- [ ] Endereço público decidido: domínio próprio apontando para `vitrine/site/`,
      ou a raiz do GitHub Pages redirecionando para a vitrine (hoje redireciona
      para o registro antigo em `frontend/`).
- [ ] Apresentação dos preços validada com o advogado: preço à vista junto à
      imagem, em fonte não inferior a doze (Lei 10.962/2004, art. 2º, III), e
      parcelamento com número, valor e periodicidade das parcelas (Decreto
      5.903/2006, art. 3º).
- [ ] Recomendado: hospedar as fontes no próprio site, para não enviar o IP dos
      visitantes ao Google e carregar mais rápido.
- [ ] Testar no WhatsApp o link de cada peça (a prévia deve mostrar a foto).
- [ ] WhatsApp Business com etiquetas, respostas rápidas e mensagem de ausência.
- [ ] Planilha privada criada a partir de `docs/growth/registro-de-pedidos.csv`.

---

## 14. Referências

Os estudos revisados por pares foram conferidos em 30/11/2026 no Crossref, no
OpenAlex ou na editora (autores, ano, periódico, volume e páginas), e o que o
plano diz de cada um foi comparado com o resumo publicado. Os dados de mercado
e as leis foram lidos na fonte indicada, na mesma data. "Via" indica que o
número foi lido numa reportagem que cita a fonte original.

### Estudos revisados por pares

- Aggarwal, P., Jun, S. Y., & Huh, J. H. (2011). Scarcity messages. *Journal of Advertising, 40*(3), 19–30. https://doi.org/10.2753/JOA0091-3367400302
- Berger, J. (2014). Word of mouth and interpersonal communication: A review and directions for future research. *Journal of Consumer Psychology, 24*(4), 586–607. https://doi.org/10.1016/j.jcps.2014.05.002
- Buell, R. W., & Norton, M. I. (2011). The labor illusion: How operational transparency increases perceived value. *Management Science, 57*(9), 1564–1579. https://doi.org/10.1287/mnsc.1110.1376
- Camuffo, A., Cordova, A., Gambardella, A., & Spina, C. (2020). A scientific approach to entrepreneurial decision making: Evidence from a randomized control trial. *Management Science, 66*(2), 564–586. https://doi.org/10.1287/mnsc.2018.3249
- Chernev, A., Böckenholt, U., & Goodman, J. (2015). Choice overload: A conceptual review and meta-analysis. *Journal of Consumer Psychology, 25*(2), 333–358. https://doi.org/10.1016/j.jcps.2014.08.002
- Chevalier, J. A., & Mayzlin, D. (2006). The effect of word of mouth on sales: Online book reviews. *Journal of Marketing Research, 43*(3), 345–354. https://doi.org/10.1509/jmkr.43.3.345
- Dion, D., & Arnould, E. (2011). Retail luxury strategy: Assembling charisma through art and magic. *Journal of Retailing, 87*(4), 502–520. https://doi.org/10.1016/j.jretai.2011.09.001
- Fisher, M. L., Gallino, S., & Xu, J. J. (2019). The value of rapid delivery in omnichannel retailing. *Journal of Marketing Research, 56*(5), 732–748. https://doi.org/10.1177/0022243719849940
- Fisher, M., & Raman, A. (1996). Reducing the cost of demand uncertainty through accurate response to early sales. *Operations Research, 44*(1), 87–99. https://doi.org/10.1287/opre.44.1.87
- Franke, N., & Piller, F. (2004). Value creation by toolkits for user innovation and design: The case of the watch market. *Journal of Product Innovation Management, 21*(6), 401–415. https://doi.org/10.1111/j.0737-6782.2004.00094.x
- Franke, N., Schreier, M., & Kaiser, U. (2010). The "I designed it myself" effect in mass customization. *Management Science, 56*(1), 125–140. https://doi.org/10.1287/mnsc.1090.1077
- Fuchs, C., Prandelli, E., Schreier, M., & Dahl, D. W. (2013). All that is users might not be gold: How labeling products as user designed backfires in the context of luxury fashion brands. *Journal of Marketing, 77*(5), 75–91. https://doi.org/10.1509/jm.11.0330
- Fuchs, C., Schreier, M., & van Osselaer, S. M. J. (2015). The handmade effect: What's love got to do with it? *Journal of Marketing, 79*(2), 98–110. https://doi.org/10.1509/jm.14.0018
- Giebelhausen, M. D., Robinson, S. G., & Cronin, J. J. (2011). Worth waiting for: Increasing satisfaction by making consumers wait. *Journal of the Academy of Marketing Science, 39*(6), 889–905. https://doi.org/10.1007/s11747-010-0222-5
- Gierl, H., & Huettl, V. (2010). Are scarce products always more attractive? The interaction of different types of scarcity signals with products' suitability for conspicuous consumption. *International Journal of Research in Marketing, 27*(3), 225–235. https://doi.org/10.1016/j.ijresmar.2010.02.002
- Gupta, S., Lehmann, D. R., & Stuart, J. A. (2004). Valuing customers. *Journal of Marketing Research, 41*(1), 7–18. https://doi.org/10.1509/jmkr.41.1.7.25084
- Han, Y. J., Nunes, J. C., & Drèze, X. (2010). Signaling status with luxury goods: The role of brand prominence. *Journal of Marketing, 74*(4), 15–30. https://doi.org/10.1509/jmkg.74.4.015
- Kapferer, J.-N. (2012). Abundant rarity: The key to luxury growth. *Business Horizons, 55*(5), 453–462. https://doi.org/10.1016/j.bushor.2012.04.002
- Kapferer, J.-N., & Bastien, V. (2009). The specificity of luxury management: Turning marketing upside down. *Journal of Brand Management, 16*(5–6), 311–322. https://doi.org/10.1057/bm.2008.51
- Keiningham, T. L., Cooil, B., Andreassen, T. W., & Aksoy, L. (2007). A longitudinal examination of net promoter and firm revenue growth. *Journal of Marketing, 71*(3), 39–51. https://doi.org/10.1509/jmkg.71.3.39
- Koning, R., Hasan, S., & Chatterji, A. (2022). Experimentation and start-up performance: Evidence from A/B testing. *Management Science, 68*(9), 6434–6453. https://doi.org/10.1287/mnsc.2021.4209
- Kumar, A., Killingsworth, M. A., & Gilovich, T. (2014). Waiting for merlot: Anticipatory consumption of experiential and material purchases. *Psychological Science, 25*(10), 1924–1931. https://doi.org/10.1177/0956797614546556
- Luo, X., Tong, S., Fang, Z., & Qu, Z. (2019). Frontiers: Machines vs. humans: The impact of artificial intelligence chatbot disclosure on customer purchases. *Marketing Science, 38*(6), 937–947. https://doi.org/10.1287/mksc.2019.1192
- Lynn, M. (1991). Scarcity effects on value: A quantitative review of the commodity theory literature. *Psychology & Marketing, 8*(1), 43–57. https://doi.org/10.1002/mar.4220080105
- Mela, C. F., Gupta, S., & Lehmann, D. R. (1997). The long-term impact of promotion and advertising on consumer brand choice. *Journal of Marketing Research, 34*(2), 248–261. https://doi.org/10.2307/3151862
- Morwitz, V. G., Steckel, J. H., & Gupta, A. (2007). When do purchase intentions predict sales? *International Journal of Forecasting, 23*(3), 347–364. https://doi.org/10.1016/j.ijforecast.2007.05.015
- Murphy, J. J., Allen, P. G., Stevens, T. H., & Weatherhead, D. (2005). A meta-analysis of hypothetical bias in stated preference valuation. *Environmental and Resource Economics, 30*(3), 313–325. https://doi.org/10.1007/s10640-004-3332-z
- Rao, A. R., & Monroe, K. B. (1989). The effect of price, brand name, and store name on buyers' perceptions of product quality: An integrative review. *Journal of Marketing Research, 26*(3), 351–357. https://doi.org/10.2307/3172907
- Ryu, G., & Feick, L. (2007). A penny for your thoughts: Referral reward programs and referral likelihood. *Journal of Marketing, 71*(1), 84–94. https://doi.org/10.1509/jmkg.71.1.084
- Scheibehenne, B., Greifeneder, R., & Todd, P. M. (2010). Can there ever be too many options? A meta-analytic review of choice overload. *Journal of Consumer Research, 37*(3), 409–425. https://doi.org/10.1086/651235
- Schindler, R. M., & Kibarian, T. M. (2001). Image communicated by the use of 99 endings in advertised prices. *Journal of Advertising, 30*(4), 95–99. https://doi.org/10.1080/00913367.2001.10673654
- Schmitt, P., Skiera, B., & Van den Bulte, C. (2011). Referral programs and customer value. *Journal of Marketing, 75*(1), 46–59. https://doi.org/10.1509/jm.75.1.46
- Tan, X., Wang, Y., & Tan, Y. (2019). Impact of live chat on purchase in electronic markets: The moderating role of information cues. *Information Systems Research, 30*(4), 1248–1271. https://doi.org/10.1287/isre.2019.0861
- Trusov, M., Bucklin, R. E., & Pauwels, K. (2009). Effects of word-of-mouth versus traditional marketing: Findings from an internet social networking site. *Journal of Marketing, 73*(5), 90–102. https://doi.org/10.1509/jmkg.73.5.90 (as elasticidades estão na versão de trabalho: https://doi.org/10.2139/ssrn.1129351)
- Wadhwa, M., & Zhang, K. (2015). This number just feels right: The impact of roundedness of price numbers on product evaluations. *Journal of Consumer Research, 41*(5), 1172–1185. https://doi.org/10.1086/678484
- Wies, S., Bleier, A., & Edeling, A. (2023). Finding Goldilocks influencers: How follower count drives social media engagement. *Journal of Marketing, 87*(3), 383–405. https://doi.org/10.1177/00222429221125131
- Xie, J., & Shugan, S. M. (2001). Electronic tickets, smart cards, and online prepayments: When and how to advance sell. *Marketing Science, 20*(3), 219–243. https://doi.org/10.1287/mksc.20.3.219.9765

### Livros e práticas de mercado (não revisados por pares)

- Kapferer, J.-N., & Bastien, V. (2009). *The luxury strategy: Break the rules of marketing to build luxury brands*. Kogan Page. (as "anti-leis" citadas na §4.2)
- Christensen, C. M., Hall, T., Dillon, K., & Duncan, D. S. (2016). Know your customers' "jobs to be done". *Harvard Business Review, 94*(9). (o "trabalho que a pessoa quer resolver" da §5)
- Ellis, S., & Brown, M. (2017). *Hacking growth: How today's fastest-growing companies drive breakout success*. Penguin Random House. (a nota ICE, popularizada por Ellis, usada na §8)
- Fisher, M. L., Hammond, J. H., Obermeyer, W. R., & Raman, A. (1994). Making supply meet demand in an uncertain world. *Harvard Business Review, 72*(3), 83–93. https://hbr.org/1994/05/making-supply-meet-demand-in-an-uncertain-world
- Oldroyd, J. B., McElheran, K., & Elkington, D. (2011). The short life of online sales leads. *Harvard Business Review, 89*(3), 28.

### Dados do mercado brasileiro

- ABECS (2026). Balanço do setor de meios eletrônicos de pagamento, 1º semestre de 2026 (slide por setor: roupas, sapatos, acessórios e afins). https://abecs.org.br/storage/sector_balances/28/01M0G2Y0P06511MJ59MSX3B323.pdf
- Bain & Company (2025). A nova era do mercado de luxo no Brasil. https://www.bain.com/pt-br/insights/o-mercado-de-luxo-no-brasil/
- BP Money (21/08/2025). Mercado de luxo brasileiro movimentou R$ 98 bi (citando o Valor Econômico). https://bpmoney.com.br/ocasional/mercado-de-luxo-brasileiro-movimentou-r-98-bi-entre-2022-e-2024/
- Central do Varejo (2026). Confi/Neotrust e E-commerce Brasil, "Da Compra à Confiança", 1º semestre de 2026 (devoluções em moda). https://centraldovarejo.com.br/e-commerce-brasileiro-fatura-r-208-bilhoes-no-1o-semestre/
- DataReportal, Kepios, We Are Social e Meltwater (05/11/2026). Digital 2027: Brazil. https://datareportal.com/reports/digital-2027-brazil
- EBANX (15/01/2026). Análise de dados da PCMI sobre meios de pagamento no e-commerce brasileiro em 2025. https://business.ebanx.com/en/press-room/press-releases/digital-wallets-become-the-fastest-growing-payment-method-in-brazilian-e-commerce-in-2025-pcmi/ebanx-reports
- Finsiders Brasil (2026). Sobre o Global Payments Report 2026 (Worldpay/Global Payments). https://finsidersbrasil.com.br/estudos-e-relatorios/pix-dinheiro-pagamento-global-payments-report/
- INEP (26/11/2026). Microdados do Censo da Educação Superior 2025 (tabela de cursos, área CINE 0212M01 "Moda"; tabulação deste plano). https://download.inep.gov.br/microdados/microdados_censo_educacao_superior_2025.zip
- Mercado&Consumo (22/03/2026). Euromonitor no LuxuryLab Global Brasil. https://mercadoeconsumo.com.br/22/03/2026/noticias-varejo/brasil-avanca-acima-da-media-global-e-deve-alcancar-us-10-bilhoes-no-mercado-de-luxo/
- Mercado Pago (consultado em 30/11/2026). Link de pagamento: tarifas e taxas de parcelamento. https://www.mercadopago.com.br/ferramentas-para-vender/link-de-pagamento
- Meta (consultado em 30/11/2026). Anúncios de clique para o WhatsApp e API de Conversões para mensagens. https://whatsappbusiness.com/pt-br/products/ads-that-click-to-whatsapp/ e https://developers.facebook.com/documentation/ads-commerce/conversions-api/business-messaging
- Mobile Time e Opinion Box (dez. 2025). Panorama: pagamentos móveis e comércio móvel (n = 2.309). https://pesquisas.mobiletime.com.br/download/36216/
- Mobile Time e Opinion Box (jun. 2026). Super Panorama (n = 4.138). https://pesquisas.mobiletime.com.br/super-panorama-junho-2026/
- Opinion Box (fev. 2026). Instagram no Brasil 2026 (n = 1.102). https://blog.opinionbox.com/pesquisa-instagram/
- SBT News (29/09/2026). Pesquisa do Reclame Aqui sobre reputação e compra. https://sbtnews.sbt.com.br/noticia/economia/87-dos-brasileiros-vao-usar-i-as-na-black-friday
- Serasa Experian (13/05/2025). Relatório de Identidade e Fraude 2025. https://www.serasaexperian.com.br/sala-de-imprensa/prevencao-a-fraude/mais-de-80-dos-brasileiros-mantem-rotina-de-compras-online-mas-inseguranca-no-digital-ainda-preocupa-mostra-serasa-experian/
- WhatsApp Business (consultado em 30/11/2026). Recursos do aplicativo. https://whatsappbusiness.com/products/business-app-features/

### Legislação e normas

- Lei 8.078/1990, Código de Defesa do Consumidor: arts. 30, 37 e 49. https://www.planalto.gov.br/ccivil_03/leis/l8078compilado.htm
- Lei 9.279/1996, Propriedade Industrial: arts. 95, 96, 108 e 124. https://www.planalto.gov.br/ccivil_03/leis/l9279.htm
- Lei 9.610/1998, Direitos Autorais: arts. 7º, 18, 49 e 50. https://www.planalto.gov.br/ccivil_03/leis/l9610.htm
- Lei 10.406/2002, Código Civil: art. 20. https://www.planalto.gov.br/ccivil_03/leis/2002/l10406compilada.htm
- Lei 10.962/2004 (preços; arts. 2º, III, e 5º-A, incluídos pelas Leis 13.543/2017 e 13.455/2017). https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2004/lei/l10.962.htm
- Lei 13.455/2017, diferenciação de preços por forma de pagamento. https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13455.htm
- Lei 13.709/2018, LGPD: arts. 7º e 9º. https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm
- Decreto 5.903/2006 (informação de preços e parcelamento): art. 3º. https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/decreto/d5903.htm
- Decreto 7.962/2013 (comércio eletrônico): arts. 2º, 4º e 5º. https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2013/decreto/d7962.htm
- ANPD (2022). Guia orientativo: cookies e proteção de dados pessoais. https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia-orientativo-cookies-e-protecao-de-dados-pessoais.pdf
- ANPD. Resolução CD/ANPD nº 2/2022 (agentes de tratamento de pequeno porte), art. 11. https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/resolucao-cd-anpd-no-2-de-27-de-janeiro-de-2022
- INPI (20/12/2025). Tabela de retribuições de desenho industrial. https://www.gov.br/inpi/pt-br/servicos/desenhos-industriais/NovaTabeladeRetribuiesINPI_DI_Final_20_dez_25.pdf
- STJ, Súmula 403 (indenização pelo uso comercial não autorizado da imagem).
- CONAR (13/05/2026). Guia de Marketing e Publicidade por Influenciadores Digitais, nova edição (via Propmark; conferir no texto oficial do CONAR). https://propmark.com.br/digital/conar-atualiza-guia-de-publicidade-com-influenciadores-e-inclui-regras-sobre-ia/
