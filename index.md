---
title: Política de Privacidade — Finanças
---

# Política de Privacidade — Finanças

Última atualização: 29/12/2026

<a id="quem-somos"></a>
## Quem somos

O **Finanças** (`br.augustolima.financas`) é um aplicativo de uso familiar e privado para registrar os gastos da
família, distribuído apenas para testadores convidados no Google Play. Ele é mantido por Augusto Lima, que responde
por esta política (contato no final).

Existe também o **Finanças DEV** (`br.augustolima.financas.dev`): é o mesmo aplicativo, apontado para um banco de dados
**separado, de teste**. Ele é usado somente pela família, para testar versões novas antes de elas chegarem ao app
principal. Tudo o que esta política diz vale também para o Finanças DEV, e os dados dele recebem a mesma proteção.

<a id="fases"></a>
## Como lemos esta política: as fases do app

O app cresce por etapas. Cada item desta política diz **a partir de qual versão** ele passa a valer. Antes dessa
versão, o app não faz aquilo.

| Fase | O que o app passa a fazer |
|---|---|
| **Versão com envio das notificações** (a atual, em testes) | Entrar com Google, formar a família e enviar ao servidor as notificações dos apps que você ligar |
| **Versão com leitura automática** | Entender sozinho cada notificação e transformá-la em gasto, com ajuda de inteligência artificial |
| **Versão com avisos no celular** | Avisar no celular, por meio de um código de aviso, quando há um gasto para confirmar |
| **Versão com formulário, conversa, voz e imagens** | Registrar gastos digitando, conversando, falando ou enviando fotos |
| **Depois da versão atual** | Cópias de segurança criptografadas dos dados do servidor |

<a id="dados-coletados"></a>
## O que é coletado, e desde quando

| Dado | Para quê | Começa em |
|---|---|---|
| **Nome e e-mail da sua conta Google** | Identificar você, formar a família e permitir que cada pessoa entre nela | A partir da versão com envio das notificações |
| **Notificações dos apps que você ligou** (todos os campos da notificação: app, hora, título, texto etc.) | Registrar os gastos que os bancos avisam | A partir da versão com envio das notificações |
| **Código de aviso do celular** (push token) | Enviar avisos ao seu celular | A partir da versão com avisos no celular |
| **Texto de formulário e de conversa, voz e imagens** que você enviar | Registrar gastos sem depender da notificação | A partir da versão com formulário, conversa, voz e imagens |

Além disso, o servidor guarda dados técnicos mínimos do celular para que ele possa enviar com segurança: modelo, versão
do app e uma chave do aparelho (no servidor fica apenas uma impressão dessa chave, nunca a chave em si).

### Só os apps que você liga

O app **só lê as notificações dos apps que você ligar** na tela "Apps lidos". Todos os apps começam desligados. Para
cada app que já mostrou uma notificação, o app anota apenas a identidade dele (nome do pacote, perfil e nome), sem
nenhum conteúdo, para poder listá-lo; nada disso é enviado enquanto o app estiver desligado. O app não pede permissão
para ver todos os aplicativos instalados.

### Áudio e imagens

O áudio e as imagens que você enviar na versão com formulário, conversa, voz e imagens são **apagados depois que o
gasto é confirmado**; o texto e os valores do gasto ficam.

<a id="onde-ficam"></a>
## Onde os dados ficam

Os dados ficam no **Supabase**, em um servidor em **São Paulo (Brasil)**. O Supabase atua como prestador de serviço
nosso: só guarda os dados para o app funcionar. Todo o envio é feito por conexão criptografada.

<a id="quem-ve"></a>
## Quem vê os dados

**Todas as pessoas da família** que usam o app veem **todos os dados da família** (por exemplo, o marido e a esposa
veem as mesmas notificações e os mesmos gastos). Pessoas de outras famílias não veem nada. O dono do app tem acesso
técnico ao banco de dados para manter o serviço e para atender pedidos de exclusão, e não usa esse acesso para outra
finalidade.

<a id="gemini"></a>
## Inteligência artificial (Gemini, do Google)

**A partir da versão com leitura automática**, trechos das notificações são enviados ao **Gemini, do Google**, para
descobrir valor, local e tipo de cada gasto. Esse envio:

- é feito para **fora do Brasil**, porque os servidores do Gemini ficam em outros países;
- é feito **sem nomes de pessoas e sem CPF**;
- **não é usado para treinar** modelos de inteligência artificial.

Antes dessa versão, nenhum dado é enviado ao Gemini.

<a id="celular"></a>
## O que o celular guarda

- As notificações ainda **não enviadas** ficam no celular **criptografadas** até serem enviadas ao servidor. Depois de
  enviadas, o conteúdo é apagado do celular em 7 dias; fica só "app · título · hora" para a lista de enviadas.
- **Desligar um app** apaga do celular as notificações dele que ainda não foram enviadas. O que já está no servidor
  continua lá.
- **Sair da conta** apaga os dados locais do celular (chave do aparelho, notificações guardadas e lista de apps).
- O app **não faz cópia de segurança na nuvem** dos dados dele no celular (o backup do Android está desativado).
- Desinstalar o app remove tudo o que ele criou no celular.

<a id="acesso-notificacoes"></a>
## Acesso às notificações

O app pede o **acesso às notificações** do Android e, antes de pedir, mostra uma tela explicando o que será lido e
para onde vai. Você pode retirar o acesso a qualquer momento nas configurações do Android; sem ele o app não captura
nada.

<a id="copias-de-seguranca"></a>
## Cópias de segurança

**Depois da versão atual**, o servidor passará a fazer **cópias de segurança criptografadas** dos dados da família,
para que nada se perca se houver uma falha. Elas seguem as mesmas regras de prazo e exclusão desta política.

<a id="nao-vendemos"></a>
## Venda e anúncios

**Nada é vendido, e nada é usado para anúncios** ou rastreamento de publicidade. O app não tem anúncios.

<a id="prazo"></a>
## Por quanto tempo guardamos

Os dados ficam guardados **enquanto a conta existir**. Ao apagar a conta (abaixo), os dados da família são apagados.

<a id="apagar-conta"></a>
## Como apagar a conta e os dados

Envie um e-mail para **augustobreno@gmail.com**, **do endereço da conta Google que você usa no app**, com o assunto
"Apagar minha conta". A exclusão é feita **em até 30 dias**, e avisamos quando terminar. No app, o link "Apagar minha
conta" (no menu da tela inicial) leva a esta seção.

<a id="contato"></a>
## Contato

Dúvidas sobre esta política: **augustobreno@gmail.com**.
