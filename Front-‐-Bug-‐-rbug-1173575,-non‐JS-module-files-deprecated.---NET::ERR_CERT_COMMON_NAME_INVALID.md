---- begin chatgpt----------

A mensagem de erro "NET::ERR_CERT_COMMON_NAME_INVALID" ocorre geralmente em navegadores da web, como o Google Chrome, e indica um problema com o certificado SSL/TLS de um site. Este erro ocorre quando o nome comum (CN) especificado no certificado não corresponde ao domínio que você está tentando acessar. É uma característica de segurança projetada para proteger os usuários contra possíveis ataques de phishing ou ataques do tipo "man-in-the-middle" (homem no meio).

Aqui estão algumas razões comuns pelas quais você pode encontrar esse erro:

Configuração Incorreta do Certificado: O certificado SSL/TLS instalado no servidor da web pode ter sido configurado de maneira inadequada. É essencial garantir que o certificado seja emitido para o nome de domínio correto.

Certificado Expirado: O certificado SSL/TLS expirou. Os certificados têm um período de validade limitado, geralmente variando de alguns meses a alguns anos. Quando um certificado expira, ele não pode mais ser considerado confiável.

Nome Comum Incompatível: O nome comum (CN) no certificado não corresponde ao domínio que você está tentando acessar. Por exemplo, se o certificado for emitido para "[www.exemplo.com](http://www.exemplo.com/)", ele não será válido para "exemplo.com" ou "sub.exemplo.com".

Certificado Autoassinado: Se o site estiver usando um certificado autoassinado, isso pode desencadear esse erro porque não é emitido por uma autoridade de certificação confiável.

Redirecionamento do Servidor: Se o site estiver configurado para redirecionar para um domínio diferente, mas o certificado for emitido para o domínio original, isso pode resultar nesse erro.

Para resolver esse problema, você pode tentar as seguintes etapas:

Verifique a URL: Verifique se você digitou a URL correta. Às vezes, um erro tipográfico simples pode levar a esse erro.

Verifique o Certificado: Clique no ícone do cadeado na barra de endereço do navegador para ver os detalhes do certificado. Verifique se o nome comum (CN) ou o Nome Alternativo do Assunto (SAN) corresponde ao domínio que você está tentando acessar.

Expiração do Certificado: Certifique-se de que o certificado não tenha expirado. Se ele estiver expirado, o proprietário do site precisará renová-lo.

Autoridade de Certificação Confiável: Verifique se o certificado foi emitido por uma autoridade de certificação confiável (CA). Se for autoassinado, você pode precisar prosseguir com cautela ou entrar em contato com o proprietário do site.

Limpar o Cache do Navegador: Às vezes, dados em cache no seu navegador podem causar problemas relacionados ao certificado. Tente limpar o cache e os cookies do seu navegador.

Verifique a Configuração do Servidor: Entre em contato com o administrador do site para verificar se o servidor da web está configurado corretamente com o certificado correto.

Ignorar o Aviso (Não Recomendado): Como último recurso, você pode ignorar o aviso e continuar para o site, mas isso não é recomendado, a menos que você tenha certeza absoluta sobre a legitimidade do site. Para fazer isso, clique na opção avançada no aviso do navegador e prossiga.

Lembre-se de que ignorar o aviso pode expô-lo a possíveis riscos de segurança, portanto, é crucial resolvê-lo para garantir uma conexão segura.

------- end chatgpt-----------------

NET::ERR_CERT_COMMON_NAME_INVALID
o SSL é o meusite.com
vc está acessando localhost
Veja certificados




Opção 1 - Sem sucesso

Reset Internet

https://www.action1.com/how-to-quickly-reset-the-network-settings-of-windows-10/


Opção 2 - Acessa

Desabilitar SSL invalido localhost

chrome://flags/#allow-insecure-localhost