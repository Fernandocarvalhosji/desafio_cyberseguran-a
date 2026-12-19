
## Ambiente de Laboratório e Escopo
Hipervisor: Oracle VirtualBox.

Máquina Atacante: Kali Linux IP 192.168.56.102 (execução de varreduras, enumeração e testes de exploração).

Máquina Alvo: Metasploitable 2 IP 192.168.56.101 (ambiente de laboratório propositalmente vulnerável, autorizado para fins educacionais e de validação técnica).


## 1. Validação de Conectividade (ICMP Echo)
Etapa: Reconhecimento ativo / Verificação de alcance de rede.

Origem: Kali Linux (VirtualBox).

Alvo: Metasploitable 2 (192.168.56.101).

Comando executado:
```
ping -c 3 192.168.56.101
```

- Descrição técnica: Envio de 3 pacotes ICMP Echo Request para validar se o host alvo está ativo e acessível na sub-rede privada do laboratório (192.168.56.0/24).

- Impacto potencial: Nenhum impacto direto de exploração; confirma apenas que há comunicação de camada de rede (e que o ICMP não está bloqueado).

imagem 1


## 2. Enumeração de Portas e Serviços (Service Version Detection)
**Etapa:** Reconhecimento ativo / Enumeração.

**Alvo:** Metasploitable 2 (192.168.56.101).

Comando registrado: 
```
nmap -sV -p 21,22,44,80,139,445 192.168.56.101 (conferir uso de -p minúsculo na evidência original).
```
- Descrição técnica: Detecção de versões sobre o conjunto de portas avaliado. Foram identificados serviços FTP (21), SSH (22), HTTP (80), NetBIOS/SMB (139) e SMB (445) abertos; a porta 44/tcp (NetBIOS/referência anotada) constou fechada.

- Severidade sugerida: Média a Alta.

- Impacto potencial: Superfície de ataque ampliada com risco de exposição de credenciais, autenticação fraca, falhas web ou acesso indevido a compartilhamentos de rede.

- Recomendação: Restringir acesso por segmentação/firewall, desativar serviços não essenciais e aplicar correções ou isolar em rede de laboratório.

imagem 2


## 3. Ataque de Força Bruta em FTP e Acesso Autenticado
**Etapa:** Exploração / Acesso Inicial.

**Alvo:** Metasploitable 2 (192.168.56.101, porta 21/tcp — FTP).

Preparação de Wordlists:
```
Usuários (users.txt): echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt

Senhas (pass.txt): echo -e '123456\npassword\nquerty\nmsfadmin' > pass.txt
```
```
Comando executado: medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
````
Validação / Pós-teste: ftp 192.168.56.101 com as credenciais encontradas.

Descrição técnica: Execução de ataque de força bruta com paralelismo (-t 6) contra o serviço FTP utilizando listas reduzidas de usuários e senhas. O Medusa identificou o par válido msfadmin:msfadmin, e a conexão manual via cliente FTP confirmou autenticação bem-sucedida e acesso ao alvo.

- Severidade sugerida: Crítica (credencial padrão/fraca exposta em serviço de rede sem bloqueio de tentativas).

- Impacto potencial: Um invasor pode acessar o sistema de arquivos exposto pelo FTP, exfiltrar dados sensíveis, realizar upload de arquivos maliciosos (como webshells ou payloads) e, em cenários combinados com outras falhas ou permissões inadequadas, escalar privilégios ou pivotar na rede.

** Recomendação: **

- Remover ou alterar imediatamente credenciais padrão/fracas (ex.: msfadmin) e impor política de senhas fortes.

- Desabilitar FTP em texto claro quando não for estritamente necessário; preferir SFTP/FTPS com autenticação baseada em chaves.

- Implementar bloqueio por tentativas falhas (rate limiting / fail2ban), MFA onde aplicável e restrição de IP por firewall.



## 4. Tentativa de Força Bruta em Formulário Web (HTTP / DVWA)
**Etapa:** Exploração / Acesso Inicial (Aplicação Web).

**Alvo:** Metasploitable 2 ((http://192.168.56.101/dvwa/), porta 80/tcp).

** Wordlists utilizadas: ** users.txt e pass.txt (mesmas listas da etapa de FTP).

Comando registrado:
```
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http -m PAGE:'/dvwa/login.php' -m FORM: 'username=^USER^&password=^PASS^&Login=Login' -m 'FAIL=Login falied' -t 6.
```
- Severidade sugerida: Média a Alta (preliminar — confirmar se houve autenticação válida ou bloqueio/falha de requisição).

- Impacto potencial: Caso a autenticação por formulário aceite tentativas repetidas sem bloqueio, um atacante pode obter acesso ao painel da aplicação, ler dados internos ou explorar funcionalidades autenticadas (como upload de arquivos ou injeções).

** Recomendação: **

- Implementar bloqueio progressivo, rate limiting ou CAPTCHA após falhas consecutivas de login.

- Manter proteção anti-CSRF ativa no formulário de autenticação e validar códigos de resposta HTTP antes de concluir sucesso/falha.

- Em ambiente de estudo, confirmar o resultado real no terminal (sucesso, falha de módulo ou bloqueio) e anexar o print correspondente.

imagem 4



## 5. Enumeração de Usuários, Grupos e Compartilhamentos SMB (enum4linux)
Etapa: Reconhecimento ativo / Enumeração de serviços de rede (SMB/NetBIOS).

**Alvo:** Metasploitable 2 (192.168.56.101, portas 139/tcp e 445/tcp).

Comando executado: 
```
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```
Evidência / Saída: Arquivo enum4_output.txt gerado no Kali Linux com o log completo da enumeração.

Descrição técnica: Execução do utilitário enum4linux com a flag -a (enumeração completa: workgroup, RID cycling, usuários, grupos, políticas de senha e compartilhamentos) direcionando a saída simultaneamente para o terminal e para arquivo via tee.

- Severidade sugerida: Média (vazamento de informações de estrutura interna e contas que facilita ataques direcionados).

- Impacto potencial: A exposição de nomes de usuários, grupos e compartilhamentos reduz o espaço de tentativa e erro para ataques de credential stuffing, força bruta direcionada (SSH/FTP/SMB) ou acesso indevido a arquivos em diretórios compartilhados.

** Recomendação: **

- Desabilitar sessões nulas (null session) e restringir consultas RPC/SMB anônimas na configuração do Samba (smb.conf).

- Revisar permissões de compartilhamentos e remover contas ou shares legados não utilizados.

- Segmentar o tráfego SMB/NetBIOS por firewall para que fique restrito apenas aos hosts que realmente dependem do serviço.

imagem 5



## 6. Password Spraying / Força Bruta em SMB (medusa -M smbnt)
**Etapa:** Exploração / Acesso Inicial (SMB).

**Alvo:** Metasploitable 2 (192.168.56.101, portas 139/tcp e 445/tcp — SMB/Samba).

Preparação de Wordlists:
```
Usuários (smb_users.txt): echo -e "user\nmsfadmin\nservice" > smb_users.txt

Senhas (senhas_spray.txt): echo -e "password\n123456\nWelcome123\msfadmin" > senhas_spray.txt.
```
Comando executado: 
```
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```
Resultado obtido: Credencial válida identificada — usuário msfadmin e senha msfadmin (confirmando reutilização da mesma credencial observada no FTP).

Descrição técnica: Execução de teste de autenticação em lote contra o módulo SMB NT (smbnt) do Medusa com baixa concorrência por alvo (-t 2) e limite de threads (-T 50), validando a exposição de conta padrão e a reutilização de senhas entre serviços distintos da mesma máquina.

- Severidade sugerida: Crítica (credencial padrão/fraca ativa em serviço de rede e reutilizada entre protocolos).

- Impacto potencial: Possibilidade de autenticação em sessões SMB, acesso a compartilhamentos habilitados para a conta, leitura ou modificação de arquivos e eventual movimentação lateral ou execução remota em cenários com configurações permissivas.

** Recomendação: **

- Substituir imediatamente a credencial msfadmin por senha forte e única por serviço/conta.

- Aplicar política de bloqueio após tentativas falhas e auditoria de logs de autenticação SMB.
