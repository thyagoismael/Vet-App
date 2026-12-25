# Caixa de Ferramentas da Bruna — documentação completa

Documento de contexto para gerar imagens e textos sobre o aplicativo. Tudo o que está aqui descreve o arquivo como ele é; nada deve ser acrescentado por imaginação.

## 1. O presente

- **Nome:** Caixa de Ferramentas da Bruna.
- **O que é:** um aplicativo em um único arquivo HTML (`presente-da-bruna.html`, cerca de 330 KB), feito para abrir no celular e funcionar sem internet depois de baixado.
- **Para quem:** Bruna, estudante de Medicina Veterinária, que se forma em 2027. Ela ainda não é médica-veterinária registrada; nenhum texto ou imagem deve chamá-la de doutora nem implicar que ela já exerce a profissão como responsável.
- **De quem:** do irmão dela.
- **Para que serve:** uso diário o ano inteiro — na reta final da faculdade, no estágio e, depois, nos primeiros atendimentos. Não é um presente temático de data comemorativa: o aplicativo não tem tema de Natal, não tem carta nem dedicatória.
- **Como ela recebe:** pelo WhatsApp, como documento; baixa e abre com o navegador do celular (Chrome, por exemplo).

## 2. Identidade visual

Paleta exata, e somente ela, com tons derivados:

- Verdigris: `#009A80` — cor principal, ícones e destaques.
- Branco: `#FFFFFF` — fundo.
- Tinta: `#040F0F` — texto principal.
- Jato: `#2D3A3A` — texto secundário e superfícies escuras.

Características: fundo branco, cartões em verdigris bem claro, ícones de linha fina desenhados à mão (casa, chave de fenda, pessoas, balão de conversa, engrenagem, patinha), tipografia sem serifa, cantos arredondados, muito espaço em branco. Tema escuro existe como opção nos ajustes, mas o padrão é claro, com fundo branco. Nada de degradê roxo, nada de ilustração genérica de banco de imagens, nada de emoji como ícone.

## 3. Estrutura do aplicativo

Navegação inferior com cinco destinos, no alcance do polegar: **Início · Ferramentas · Pacientes · Mensagens · Ajustes**.

- **Início:** busca de ferramenta, vencimentos da semana, favoritos, ferramentas usadas recentemente e atalhos por categoria (Cálculo, Clínica, Referência, Estudo).
- **Barra do paciente:** espécie e peso digitados uma vez e reaproveitados em todas as calculadoras.
- **Espécies:** cão, gato, cavalo, bovino, cabra, ovelha, porco, ave, coelho e outro.
- **Ajustes:** nome da clínica, nome de quem assina as mensagens, chave Pix, desconto no Pix, emoji nas mensagens, tema claro/escuro/do aparelho, ajuda de uso e cópia de segurança.

## 4. As 21 ferramentas

### Cálculo (11)

Todas seguem a mesma regra de segurança: **nenhuma dose de fármaco vem embutida**. Ela digita dose, concentração, alvo e plano a partir das referências dela; o aplicativo faz a conta, mostra a fórmula, ecoa os valores interpretados e pede conferência. Nenhum campo clínico vem pré-preenchido. As calculadoras clínicas foram feitas e conferidas para **cão e gato**; ao selecionar outra espécie, o aplicativo se recusa a transferir a conta e explica por quê.

1. **Calculadora de dose** — dose por quilo vira miligramas e mililitros ou comprimidos; exige o tipo da porcentagem (% p/v, % p/p ou % v/v) para não haver ambiguidade de unidade.
2. **Fluidoterapia** — manutenção por três métodos lado a lado (sem média escondida), déficit de desidratação, reposição em horas e taxa em mL/h e gotas por minuto; choque fica explicitamente fora da calculadora.
3. **Energia e ração** — necessidade energética em faixa de kcal por dia e gramas de alimento por dia e por refeição, a partir da energia declarada na embalagem.
4. **Infusão contínua** — taxa em mL/h e preparo da bolsa, com a dose convertida ao lado da original.
5. **Diluição** — quanto de solução concentrada e quanto de diluente para chegar à concentração desejada, sempre com o tipo da porcentagem declarado.
6. **Superfície corporal** — área em m² a partir do peso, para doses expressas por metro quadrado.
7. **Volume de transfusão** — faixa de volume estimado a partir do peso e dos hematócritos digitados, com aviso de tipagem sanguínea.
8. **Chocolate em cães** — estimativa de metilxantinas ingeridas por quilo, sem nenhuma faixa chamada de segura; a orientação é sempre procurar atendimento.
9. **Gestação e idade** — janela provável do parto por marco escolhido (cobertura, ovulação, pico de LH, diestro) para cadela e gata; idade e fase da vida a partir da data de nascimento.
10. **Condição corporal** — escore de 1 a 9, com ideal declarado por espécie e peso ideal estimado quando há excesso.
11. **Conversões** — unidades clínicas usuais, incluindo ureia e nitrogênio ureico como analitos diferentes, sem conversor genérico perigoso.

### Clínica (4)

12. **Orçamento** — itens com preço digitado por ela (nenhum preço vem embutido), desconto, duas formas apresentadas como alternativas: Pix à vista ou entrada com saldo parcelado, sempre com o total explícito, parcela a parcela em centavos exatos, validade escolhida e texto pronto para enviar ao tutor, com a chave Pix quando cadastrada. Orçamentos ficam salvos no aparelho.
13. **Ficha de atendimento** — formulário que gera um texto organizado do atendimento para copiar e guardar onde ela quiser; não é prontuário e o aplicativo diz isso.
14. **Listas de conferência** — anamnese, exame físico, pré-operatório, alta, triagem por mensagem e mala para atendimento domiciliar.
15. **Receituário: o que precisa conter** — referência do que uma receita precisa trazer; não gera receita assinável, porque ela ainda não é registrada.

### Referência (5)

16. **Parâmetros vitais** — temperatura, frequência cardíaca e respiratória em repouso: cão e gato, e também cavalo, bovino, cabra, ovelha, porco, ave e coelho, com a ressalva de que as fontes divergem um pouco e contexto manda.
17. **Exames laboratoriais: intervalos indicativos** — faixas de referência com o aviso de que vale o intervalo do laboratório que emitiu o laudo.
18. **Vacinação: resumo e planejador** — esquema essencial e não essencial de cães e gatos, antirrábica no Brasil a partir dos 3 meses e reforço anual, e planejador de datas da série inicial a partir do nascimento.
19. **Abreviaturas de prescrição** — para ler prescrições de outros profissionais; a orientação é prescrever por extenso.
20. **Sinais de emergência** — reconhecer e encaminhar; nunca ordem de tratamento, nunca induzir vômito nem indicar remédio caseiro.

### Estudo (1)

21. **Cartões de estudo** — 42 cartões em 7 temas, com explicação, marcação de "eu sabia / não sabia", os errados voltando primeiro e progresso guardado.

## 5. Pacientes e lembretes

- Cadastro mínimo: tutor (nome e WhatsApp) e animais dele, vários por tutor. Sem documento, sem endereço completo, sem foto, sem dado de cartão.
- Consentimento separado: lembretes de cuidado e promoções são perguntas diferentes, e nenhuma nasce presumida.
- Vencimentos por animal: vacina, vermífugo, antipulgas, retorno, banho ou outro, com estado vencido, hoje, em 7 dias, em 30 dias ou em dia.
- Tela "esta semana" com botões de WhatsApp, Feito e Adiar 7 dias.
- Nunca gera lembrete para animal falecido nem para tutor que recusou lembretes; enviar nesses casos exige confirmação explícita.
- Busca sem acento, ficha imprimível e cópia de segurança exportável e importável, com aviso quando a última cópia passa de 30 dias.

## 6. Mensagens prontas

14 modelos em português brasileiro natural, com linha em branco entre parágrafos, preenchidos a partir do paciente e dos ajustes, editáveis antes de enviar, com copiar ou abrir direto no WhatsApp do tutor. Entre eles: confirmação de consulta, retorno após a consulta, orçamento, falta e reagendamento, lembrete de vencimento, vacina, resultado de exame pronto para ser explicado pessoalmente, pós-operatório e pedido para sair da lista. Nenhum modelo diagnostica, interpreta exame ou indica medicamento; o jejum é campo definido por ela, não número universal. Se algum campo ficar sem preencher, o envio é bloqueado e o aplicativo diz o que falta.

## 7. Privacidade e limites — o que o aplicativo não faz

- Os dados ficam no aparelho e no navegador dela; o arquivo não envia nada sozinho. Ao abrir uma mensagem no WhatsApp, é ela quem envia o texto.
- Não tem conta, senha, servidor nem sincronização. Trocar de celular pede exportar a cópia antes e importar depois; a cópia reduz o risco de perder os cadastros, sem promessa absoluta.
- Não diagnostica, não prescreve, não substitui professores, livros, referências nem o julgamento dela.
- Não é prontuário, não é agenda completa, não controla estoque nem finanças da clínica.
- Emergência é reconhecer e encaminhar.
- Calculadoras clínicas valem para cão e gato; animais de fazenda entram no cadastro, nos lembretes, nas mensagens, no orçamento e nos parâmetros vitais.

## 8. Por que isso é útil para ela

- **No estágio:** conta conferida na hora, sem depender de internet nem de sinal no interior; fórmula visível para mostrar ao supervisor como chegou ao número.
- **Na reta final:** cartões de estudo para revisar em poucos minutos, entre um atendimento e outro.
- **Com tutores:** mensagem pronta, educada e sem erro de campo esquecido; orçamento com total explícito, sem mal-entendido sobre parcela e juros.
- **Na rotina:** vencimento de vacina e vermífugo aparece sozinho na tela inicial, em vez de depender da memória ou de caderno.
- **Com animais de fazenda:** cadastro, lembretes e parâmetros vitais de cavalo, bovino, cabra, ovelha, porco, ave e coelho, comuns na região dela.
- **Sem custo e sem conta:** um arquivo só, no celular que ela já tem, funcionando sem internet.

## 9. Regras para qualquer imagem ou texto sobre o aplicativo

- Somente português brasileiro, com acentuação correta.
- Paleta da seção 2, fundo branco, ícones de linha fina, sem degradê roxo, sem emoji.
- Nada de tema de Natal, Papai Noel, árvore, neve ou guirlanda.
- Nada de carta, dedicatória ou texto sentimental longo.
- Não chamá-la de doutora; não mostrar jaleco com nome bordado de clínica, carimbo, receita assinada nem estetoscópio como símbolo de autoridade já conquistada. Ela é estudante na reta final.
- Não inventar função, número, preço, depoimento ou avaliação. Os números verdadeiros são: 21 ferramentas, 14 modelos de mensagem, 42 cartões de estudo, 5 destinos na navegação, 10 opções de espécie.
- Animais podem aparecer: cão, gato e animais de fazenda, em ilustração simples e digna, sem caricatura infantil.
- Texto dentro de imagem deve ser curto e exato, copiado das listas dos pedidos abaixo, sem acrescentar palavra nenhuma.

## 10. Pedido da imagem 1 — cartão de entrega do presente (2:3)

Uso: acompanhar a entrega do arquivo a ela. É um cartão, não um anúncio.

Textos exatos que podem aparecer, e nenhum outro:

- `Para minha irmã`
- `Caixa de Ferramentas da Bruna`

### Prompt para colar no ChatGPT

```text
Crie uma imagem vertical no formato 2:3, um cartão de entrega de presente, em ilustração editorial simples e elegante, fundo branco puro (#FFFFFF).

Paleta restrita a quatro cores e tons derivados: verdigris #009A80, branco #FFFFFF, tinta #040F0F e jato #2D3A3A. Sem outras cores, sem degradê.

Composição: no centro, uma caixa de ferramentas aberta, desenhada em linha fina verdigris, de onde saem, em vez de ferramentas comuns, símbolos do trabalho veterinário desenhados no mesmo traço: uma patinha, um frasco, um coração com cruz, um calendário pequeno e um balão de conversa. Ao redor da caixa, em semicírculo discreto, quatro animais em ilustração simples e digna, sem caricatura: um cão, um gato, um cavalo e uma cabra. Muito espaço em branco ao redor; nada encostado nas bordas.

Texto, somente estes dois, em português brasileiro, tipografia sem serifa, tinta #040F0F, ortografia exata:
- No topo, grande: "Para minha irmã"
- Embaixo da ilustração, menor: "Caixa de Ferramentas da Bruna"

Não escreva nenhuma outra palavra, letra, número, logotipo ou marca d'água. Sem tema de Natal, sem Papai Noel, sem árvore, sem neve, sem guirlanda, sem laço de presente gigante, sem pessoas, sem jaleco, sem estetoscópio, sem emoji, sem fotografia. Estilo calmo, adulto e afetuoso, como a capa de um caderno bem feito.
```

## 11. Pedido da imagem 2 — infográfico do aplicativo (9:16)

Uso: mostrar a ela, de uma vez, o que o aplicativo faz e por que é útil. Formato de tela de celular, para ler de cima para baixo.

Textos exatos que podem aparecer, e nenhum outro:

- Título: `Caixa de Ferramentas da Bruna`
- Subtítulo: `Um arquivo só. Sem internet. No seu celular.`
- Bloco 1: `Calcular sem errar` — `Dose, fluidos, ração, infusão e mais, com a fórmula à mostra`
- Bloco 2: `Não esquecer de ninguém` — `Vacina, vermífugo e retorno aparecem na tela da semana`
- Bloco 3: `Mensagem pronta` — `14 modelos para o tutor, sem campo esquecido`
- Bloco 4: `Orçamento claro` — `Pix ou parcelado, sempre com o total explícito`
- Bloco 5: `Consultar na hora` — `Parâmetros vitais, vacinas, exames e emergência`
- Bloco 6: `Estudar em minutos` — `42 cartões que voltam no que você errou`
- Rodapé: `Cão, gato e animais de fazenda · Seus dados ficam no seu aparelho`

### Prompt para colar no ChatGPT

```text
Crie um infográfico vertical no formato 9:16, formato de tela de celular, sobre um aplicativo veterinário, fundo branco puro (#FFFFFF), leitura de cima para baixo, muito espaço em branco entre os blocos.

Paleta restrita a quatro cores e tons derivados: verdigris #009A80, branco #FFFFFF, tinta #040F0F e jato #2D3A3A. Cartões de cada bloco em verdigris bem claro sobre o fundo branco. Sem outras cores, sem degradê.

Estrutura, nesta ordem:
1. Título grande em tinta, no topo: "Caixa de Ferramentas da Bruna"
2. Subtítulo menor em jato: "Um arquivo só. Sem internet. No seu celular."
3. Seis blocos empilhados, cada um com um ícone de linha fina verdigris à esquerda (calculadora; calendário com patinha; balão de conversa; carteira; livro aberto; capelo de formatura), um título curto em tinta e uma linha de explicação em jato. Os textos exatos dos blocos são:
   - "Calcular sem errar" / "Dose, fluidos, ração, infusão e mais, com a fórmula à mostra"
   - "Não esquecer de ninguém" / "Vacina, vermífugo e retorno aparecem na tela da semana"
   - "Mensagem pronta" / "14 modelos para o tutor, sem campo esquecido"
   - "Orçamento claro" / "Pix ou parcelado, sempre com o total explícito"
   - "Consultar na hora" / "Parâmetros vitais, vacinas, exames e emergência"
   - "Estudar em minutos" / "42 cartões que voltam no que você errou"
4. Rodapé pequeno em jato, centralizado: "Cão, gato e animais de fazenda · Seus dados ficam no seu aparelho"

Tipografia sem serifa, português brasileiro, ortografia e acentuação exatas, copiando os textos acima letra por letra. Não escreva nenhuma outra palavra, letra, número, logotipo ou marca d'água. Sem fotografia, sem pessoas, sem jaleco, sem estetoscópio, sem emoji, sem tema de Natal, sem degradê roxo, sem ilustração genérica de banco de imagens. Estilo limpo e adulto, como a tela inicial de um aplicativo bem desenhado.
```

## 12. Como usar este documento no ChatGPT

1. Cole este documento inteiro na conversa, ou anexe o arquivo, e peça primeiro a imagem 1 com o prompt da seção 10.
2. Confira o texto renderizado letra por letra; modelo de imagem erra acento. Se errar, peça a correção nomeando a palavra exata, sem pedir a imagem inteira de novo.
3. Depois peça a imagem 2 com o prompt da seção 11, na mesma conversa, para manter a identidade visual.
4. Se ele inventar função, número ou cor fora da paleta, aponte a seção 9 deste documento e peça para refazer só esse ponto.
