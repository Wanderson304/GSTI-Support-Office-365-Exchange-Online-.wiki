**Outros**

[Exchange Hybrid](https://www.alitajran.com/exchange-hybrid/)  - [[MUITO TOP]]<br>
[Erros de entrega de E-mail](https://docs.microsoft.com/pt-br/Exchange/mail-flow-best-practices/non-delivery-reports-in-exchange-online/fix-error-code-550-5-1-10-in-exchange-online#i-got-this-bounce-message-how-do-i-fix-it) <br>
[Codetwo](https://www.codetwo.com/email-signatures/?gad_source=1&gclid=CjwKCAiAk9itBhASEiwA1my_63yuF25Q1uk7gT2f9XSLhlyVPvjY-yUCFeFlcBon_fKer-FnjzoyBRoCJLQQAvD_BwE) - Assinatura de E_mail de migração<br>
[Como criar regra de filtragem de spam no Exchange Online (whitelist)](https://www.youtube.com/watch?v=yi-UfRn_7MQ&list=PLHam2S7509zIgcHlX1rNHQf2mkQJey9fw&index=44) <br>
[Rastrear envio de e-mail](https://admin.exchange.microsoft.com/#/messagetrace) - [[TOP]]

[Configurar o **SPF** para identificar fontes de email válidas para seu domínio do Microsoft 365](https://learn.microsoft.com/pt-br/microsoft-365/security/office-365-security/email-authentication-spf-configure?view=o365-worldwide) <br>
[Configurar o **DKIM** para assinar emails do domínio do Microsoft 365](https://learn.microsoft.com/pt-br/microsoft-365/security/office-365-security/email-authentication-dkim-configure?view=o365-worldwide) <br>
[Configurar o **DMARC** para validar o domínio De endereço para remetentes no Microsoft 365](https://learn.microsoft.com/pt-br/microsoft-365/security/office-365-security/email-authentication-dmarc-configure?view=o365-worldwide) <br>
[Limites do Exchange Online](https://learn.microsoft.com/pt-br/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits#address-book-limits-1?azure-portal=true) - [[TOP]] <br>
[Bloquear recebimento de e-mail por localização geografica](https://techcommunity.microsoft.com/t5/exchange-team-blog/spam-email-and-office-365-environment-connection-and-content/ba-p/585893) [[TOP]] <br>
[Como adicionar um remetente confiável no Microsoft 365 [e bloquear remetentes nominais também]](https://www.eduardopopovici.com/2024/10/como-adicionar-um-remetente-confiavel.html) <br>

Comandos para forçar a ativação do DKIM, isso após habilita-lo no provedor de dns e no portal do Office 365 <br>

1 - Abra o PowerShell como Administrador. <br>
2 - Rode os comandos: <br>
•	Set-ExecutionPolicy RemoteSigned <br>
•	Install-Module -Name ExchangeOnlineManagement <br>
•	Connect-ExchangeOnline (conecte com uma conta de administrador) <br>
•	Get-DkimSigningConfig -Identity bravogrc.com | Format-List Selector1CNAME, Selector2CNAME <br>
 
Nos envie por favor o resultado dos testes, ou, em caso positivo, nos confirme que ele retorna o valor do selector1 e selector2 iguais aos configurados. <br>Em caso positivo, ele realmente ja estará configurado corretamente. <br>


