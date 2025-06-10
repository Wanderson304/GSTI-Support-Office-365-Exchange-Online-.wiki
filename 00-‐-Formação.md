**Formação**

Associado a [Formação office 365/Segurança](https://github.com/Wanderson304/GSTI-Support-Office-365/wiki/Seguran%C3%A7a) <br>
Associado a [Exchange Server](https://github.com/Wanderson304/GSTI-Software-Colabora-o-e-App/wiki/1---Forma%C3%A7%C3%A3o) <br>
Associado a [PowerShell Exchange Online](https://github.com/Wanderson304/GSTI-Support-Office-365/wiki/4.0-PowerShell-Exchange-Online) <br>

[Explorar o Exchange Online como Administrador do Microsoft 365 Enterprise](https://learn.microsoft.com/pt-br/training/modules/explore-exchange-online/) - OK <br>
[Ms-203 Planejar e gerenciar fluxo de e-mail](https://learn.microsoft.com/pt-br/training/paths/manage-troubleshoot-mail-flow-microsoft-365/) - OK <br>
[Gerenciar o Exchange Online usando o Windows PowerShell](https://learn.microsoft.com/pt-br/training/modules/manage-exchange-online-use-windows-powershell/) - OK<br>
[MS-203: Administrador de E-mail do Microsoft 365](https://certificacao-ms-203.club.hotmart.com/lesson/k7Qb60jkOy/planejar-e-gerenciar-o-acesso-do-cliente) - OK   <br>
[Microsoft Exchange On-line](https://leires.ticto.club/content/16672/module/77996/lesson/207063) - ... <br>
[Implantando e Administrando o Microsoft Exchange Server 2019](https://www.udemy.com/course/administrando-o-microsoft-exchange-server-2019/) - Aki Treinamento - [[Já está pago na Hotmart]] <br>
[Siga para Migração](https://github.com/Wanderson304/GSTI-Support-Office-365-Migracao/wiki/Exchange-server-local-para-Office-365) <br>
[Busque treinamentos e mentórias de migração]() - [[Muito importante]] <br>

**Séries**

[Exchange Server 2019 + Exchange Hybrid - Full Series](https://www.youtube.com/watch?v=Ye4kGuKnXqQ&list=PL5oyXP-xEiGAlrOJimtH9xppVX7ZVrNIq) <br>

**Outros**

[Definir messagem de e-mail externo](https://o365reports.com/2020/03/25/how-to-add-external-email-warning-message/) <br>
[Learn Microsoft Exchange Server and Hybrid, Office 365 & DAG](https://www.udemy.com/course/learn-microsoft-exchange-server-beginner-to-master/) <br>
[Definindo a lista global de remetentes bloqueados e confiáveis no Exchange Online](https://www.youtube.com/watch?v=2kPh0yTxN5Y&feature=youtu.be) <br>
[Definindo limites de destinatários personalizados para caixas de correio do Exchange Online](https://office365itpros.com/2020/01/17/custom-recipient-limits-exo/) <br>
[Script Identificar e bloquear encaminhamento de e-mail externo no Exchange Online usando o PowerShell](https://o365reports.com/2024/07/23/identify-and-block-external-email-forwarding-in-exo-using-powershell/) - [[TOP]] <br>
[Abrir Caixa de Correio Compartilhada no Outlook Web](https://www.youtube.com/watch?v=ZNLGsSn31T4) <br>
[Abrir Caixa de Correio Compartilhada no Outlook Desktop](https://mprjemnuvem.mprj.mp.br/treinamento/outlook/acessar-sua-caixa-compartilhada) <br>
[Abrir Caixa de Correio Compartilhada no Outlook for Mac](https://www.youtube.com/watch?v=si_kXqHSXds) <br>
[Como Exportar E-mails para um PST dentro do Painel do Microsoft 365](https://www.youtube.com/watch?v=IXhc6I-TD14) - [[TOP]]<br>
[Como importar PST para o Microsoft 365 (Exchange Online)](https://www.youtube.com/watch?v=NPv0jq8sFqI&t=70s) - [[TOP]] <br>
[Como converter caixa de correio no Exchange Online](https://learn.microsoft.com/pt-br/exchange/recipients-in-exchange-online/manage-user-mailboxes/convert-a-mailbox) - [[TOP]] <br>
[Configuração Completa do Exchange Online do Zero ao Avançado](https://www.youtube.com/watch?v=MDSutGz6Ank&list=PLHam2S7509zKJ8B8HJk8bQbjZOvNfWT2m&index=4) - Arquivamento de expansão automática <br>
[Armazenamento de E-mails com Arquivo Morto e Arquivamento de Expansão Automática](https://www.youtube.com/watch?v=qfjtyN6SmSU&list=PLHam2S7509zKJ8B8HJk8bQbjZOvNfWT2m&index=2) <br>

**Anotações e Limitações**

- Limitação de delegação de acesso a múltiplas caixas <br>
Para um único e-mail/Outlook Desktop ter acesso a mais de uma (1) caixa compartilhada ou de usuário é necessário desativar o cache de e-mail do Outlook desktop, poiso arquivo de .OST do Outlook desktop suporta apenas 50GB. Com Isso o Outlook fica conectado direto ao servidor de e-mail e não precisa do Cache local. <br>
[Saiba mais aqui](https://support.microsoft.com/en-us/office/turn-on-cached-exchange-mode-7885af08-9a60-4ec3-850a-e221c1ed0c1c) <br>

- Sempre habilitar o recurso MessageCopyForSentAsEnabled <br>
Ativar esse recurso em caixa compartilhada. Com isso sempre que um user enviar um e-mail de uma caixa compartilhada a mensagem ficar nos enviados 
da caixa compartilhada e nos enviados do usuário. Isso ajuda em Auditórias futuras. <br>
[Saiba mais aqui](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-user-mailboxes/automatically-save-sent-items-in-delegator-s-mailbox) <br>
