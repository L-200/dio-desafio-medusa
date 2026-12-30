# Prova de aplicação da ferramenta Medusa no Metasploitable2

Este repositório documenta um desafio prático de cibersegurança da DIO, focado em testes automatizados de credenciais com a ferramenta Medusa.

> **Aviso:** Este laboratório possui caráter estritamente educacional e foi executado em um ambiente de rede local e isolado.

## Ambiente Utilizado

- **Máquina de teste:** Kali Linux
- **Máquina alvo:** Metasploitable2 (intencionalmente vulnerável, IP: `192.168.122.220`)
- **Virtualização:** QEMU/KVM
- **Ferramenta:** Medusa (focada no serviço FTP vsFTPd)

## Estrutura do Repositório

- [`arquivos_relevantes/users.txt`](arquivos_relevantes/users.txt): Pequena lista de usuários de teste utilizada no laboratório.
- [`arquivos_relevantes/passwords.txt`](arquivos_relevantes/passwords.txt): Pequena lista de senhas de teste utilizada no laboratório.
- [`images/`](images/): Prints de tela documentando as etapas e evidências do laboratório.

## Passo a Passo do Laboratório

### 1. Preparação e Reconhecimento

Nesta etapa inicial, as máquinas virtuais são inicializadas. O IP da máquina alvo é verificado, o conteúdo das wordlists é conferido e o comando do Medusa é preparado para iniciar os testes contra o serviço FTP.

![Preparação e Reconhecimento](images/setup.png)

### 2. Execução do Teste de Credenciais

O Medusa é executado, testando as combinações de usuário e senha das listas contra o alvo. A ferramenta identifica e reporta com sucesso a credencial válida (`msfadmin:msfadmin`) para o serviço FTP.

![Execução do Teste de Credenciais](images/SUCCESS.png)

### 3. Validação da Vulnerabilidade

Com a credencial descoberta, é realizado o login manual no serviço FTP. O acesso é bem-sucedido e o diretório remoto é listado, comprovando a exposição do serviço e a falha na autenticação.

![Validação da Vulnerabilidade](images/uso_de_user_e_senha.png)

## Lições Aprendidas e Mitigação

O laboratório demonstra a facilidade de comprometer serviços expostos que utilizam credenciais fracas ou padrão. Para mitigar esses riscos em ambientes de produção, as seguintes práticas defensivas são essenciais:

- **Controle de Tentativas:** Implementar *rate limiting* e bloqueio temporário de IPs após falhas consecutivas de login (utilizando ferramentas como o `fail2ban`).
- **Gestão de Credenciais:** Eliminar o uso de credenciais padrão, previsíveis ou fracas, exigindo senhas complexas e políticas de rotação.
- **Protocolos Seguros:** Substituir protocolos não criptografados e legados, como o FTP, por alternativas seguras como SFTP ou SCP.
- **Monitoramento:** Auditar e monitorar os logs de acesso e autenticação regularmente para detectar atividades suspeitas.
