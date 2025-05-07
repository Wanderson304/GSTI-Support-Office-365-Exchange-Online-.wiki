**Segurança e AntiSpan**


[Doc Proteção antispam no EOP](https://learn.microsoft.com/pt-br/microsoft-365/security/office-365-security/recommended-settings-for-eop-and-office365?view=o365-worldwide) <br>
[Doc Criar políticas de segurança adicionais para email e colaboração ](https://learn.microsoft.com/pt-br/microsoft-365/business-premium/m365bp-protect-against-malware-cyberthreats?view=o365-worldwide) <br>
[Proteja-se contra phishing e outros ataques](https://learn.microsoft.com/pt-br/microsoft-365/business-premium/m365bp-avoid-phishing-and-attacks?view=o365-worldwide) <br>

[Políticas de ameaças Anti-phishing, Antispam e Antimalware no Exchange Online](https://www.youtube.com/watch?v=Y-J21NN2b-8) <br>
[Deep Dive Anti-Spam no Microsoft 365](https://www.youtube.com/watch?v=m5wiCboMG7o) <br>
[WEBINAR: Segurança para usuários com Microsoft 365](https://www.youtube.com/watch?v=8P4KxTR1GZw) <br>
[Exchange Online lista rementente/dominio confiavel/whitelist](https://www.youtube.com/watch?v=6Fxr7wEm8X4&list=PLHam2S7509zIgcHlX1rNHQf2mkQJey9fw&index=19) - [[TOP]] <br>
[Aula #09 - Deep Dive Anti-Spam no Microsoft 365](https://www.youtube.com/watch?v=m5wiCboMG7o&t=59s) - 00:40:00 <br>
[Definindo a lista global de remetentes bloqueados e confiáveis no Exchange Online](https://www.youtube.com/watch?v=2kPh0yTxN5Y&feature=youtu.be) <br>

**Outros**

[permite encaminhamento para domínio externo](https://jasoncoltrin.com/2021/12/20/how-to-fix-550-5-7-520-access-denied-your-organization-does-not-allow-external-forwarding/) - [[IMPORTANTE]]<br> 

Comandos para forçar a ativação do DKIM, isso após habilita-lo no provedor de dns e no portal do Office 365: <br>

1 - Abra o PowerShell como Administrador. <br>
2 - Rode os comandos: <br>
•	Set-ExecutionPolicy RemoteSigned <br>
•	Install-Module -Name ExchangeOnlineManagement <br>
•	Connect-ExchangeOnline (conecte com uma conta de administrador) <br>
•	Get-DkimSigningConfig -Identity bravogrc.com | Format-List Selector1CNAME, Selector2CNAME <br>
 
Nos envie por favor o resultado dos testes, ou, em caso positivo, nos confirme que ele retorna o valor do selector1 e selector2 iguais aos configurados. <br>Em caso positivo, ele realmente ja estará configurado corretamente. <br>
