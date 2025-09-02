## 📋 Visão Geral do Projeto
Este projeto explora os fundamentos de segurança e identidade no ecossistema Azure, abordando desde serviços de diretório e métodos de autenticação até modelos de segurança como Confiança Zero e Defesa em Profundidade, alinhados aos conceitos da certificação AZ-900.

## 🎯 O que Aprendi

### **1. Serviços de Diretório no Azure**
#### **Microsoft Entra ID**
```azurecli
# Verificando usuários no Microsoft Entra ID (via Azure CLI)
az ad user list --query "[].{Name:displayName, Email:mail}" --output table
```

- **Propósito**: Serviço de gerenciamento de identidades e acesso baseado em nuvem

- **Funcionalidades**: Autenticação, SSO, gerenciamento de aplicativos, B2B, gerenciamento de dispositivos

- **Cenários**: Acesso unificado a recursos cloud e on-premises

**Microsoft Entra Domain Services** 

- **Benefícios**: Serviços de domínio gerenciados sem controladores de domínio

- **Caso de Uso**: Execução de aplicações legadas na nuvem com autenticação tradicional

- **Sincronização**: Automática com Microsoft Entra ID


### **2. Métodos de Autenticação e Autorização**
### **Autenticação vs. Autorização**

|	Conceito		|Propósito					|Exemplos	|
|-------------------|---------------------------|-----------|
|	Autenticação	|Verificar identidade		|Senha, MFA, Biometria	|
|	Autorização		|Definir permissões			|RBAC, Políticas de acesso	|


### MFA (Autenticação Multifator)
```bash
# Habilitando MFA para um usuário (exemplo conceitual)
# Portal Azure → Microsoft Entra ID → Users → Multi-Factor Authentication
```


- **Fatores** : Algo que você sabe (senha), possui (celular), é (biometria)

- **Segurança**: Defesa contra credential stuffing e phishing

## SSO (Single Sign-On)
- **Vantagem**: Acesso a múltiplos aplicativos com uma única autenticação

- **Experiência**: Redução de friction para usuários finais

**Autenticação Sem Senha**

- **Métodos**: Windows Hello, Microsoft Authenticator, FIDO2 security keys

- **Segurança**: Eliminação de vetores de ataque baseados em senhas

### **3. Identidades Externas e Acesso de Convidado**

### Azure AD B2B (Business-to-Business)**
- **Propósito**: Colaboração segura com parceiros externos

- **Funcionalidade**: Convidados acessam recursos específicos com suas próprias credenciais

### Azure AD B2C (Business-to-Customer)
- **Propósito**: Gerenciamento de identidades de consumidores em aplicações

- **Customização**: Experiência de login personalizável para clientes

### **4. Acesso Condicional do Entra ID **

```
json
// Exemplo de política de Acesso Condicional (conceitual)
{
  "conditions": {
    "applications": {"includeApplications": ["Office365"]},
    "users": {"includeUsers": ["All"]},
    "locations": {"excludeLocations": ["TrustedIPs"]}
  },
  "grantControls": {"operator": "AND", "builtInControls": ["MFA"]}
}
```

- **Sinais**: Localização IP, dispositivo, aplicativo, detecção de risco

- **Decisões**: Bloquear, conceder acesso, exigir MFA

- **Proteção**: Acesso contextual baseado em risco

### **5. Controle de Acesso Baseado em Função (RBAC)**
```
bash
# Atribuindo função RBAC a um usuário
az role assignment create \
  --assignee "user@domain.com" \
  --role "Reader" \
  --scope "/subscriptions/{subscription-id}"`
  ```

- **Princípio do Menor Privilégio**: Acesso mínimo necessário para realizar tarefas

- **Funções Built-in**: Owner, Contributor, Reader, User Access Administrator

- **Escopo**: Management group, Subscription, Resource group, Resource

### **6. Modelos de Segurança Avançados**
**Confiança Zero (Zero Trust)**
- **Princípio**: "Nunca confie, sempre verifique"

- **Pilares**: Verificar explicitamente, usar acesso least privilege, assumir breach

### Defesa em Profundidade
|	Camada		|	Proteção				|	Exemplos	|
|---------------|---------------------------|---------------|
|	Dados		|	Criptografia			|	Azure Information Protection	|
|	Aplicação	|	Segurança app			|	Web Application Firewall	|
|	Computação	|	Endpoint protection		|	Microsoft Defender	|
|	Rede		|	Segmentação				|	NSGs, Azure Firewall	|
|	Perímetro	|	DDoS protection			|	Azure DDoS Protection	|
|	Políticas	|	Governança				|	Azure Policy	|
|	Física		|	Datacenter security		|	Microsoft datacenters	|

### Microsoft Defender para Nuvem
```
bash
# Habilitando Microsoft Defender para Nuvem
az security pricing create -n "VirtualMachines" --tier "Standard"
```

- **Proteção**: Threat protection para workloads Azure e híbridas

- **Funcionalidades**: Recomendações de segurança, detecção de malware, JIT access

- **Cobertura**: Azure, on-premises, outras clouds

## 🛠️ Serviços e Tecnologias Utilizadas
- **Microsoft Entra ID**

- **Microsoft Entra Domain Services**

- **Azure AD B2B e B2C**

- **Acesso Condicional**

- **RBAC (Role-Based Access Control)**

- **Microsoft Defender para Nuvem**

- **Azure Policy**

- **Azure CLI e PowerShell**

## 📊 Comparativo de Métodos de Autenticação

|	Método			|Segurança			|Usabilidade			|Caso de Uso	|
|-------------------|-------------------|-----------------------|---------------|
|	Senha			|Baixa				|Alta					|Legado, aplicações internas	|
|	MFA				|Alta				|Média					|Acesso crítico, administradores	|
|	Sem Senha		|Alta				|Alta					|Usuários finais, dispositivos móveis	|
|	Certificados	|Muito Alta			|Baixa					|Servidor-servidor, APIs	|

## **🔧 Implementações Práticas**
### Configurando RBAC
```

bash
# Listando definições de função disponíveis
az role definition list --query "[].{Name:roleName, Description:description}" --output table

# Atribuindo acesso de Leitor a um usuário
az role assignment create \
  --assignee "joao.silva@empresa.com" \
  --role "Reader" \
  --resource-group "meu-rg-producao"
```
### Política de Acesso Condicional
```
bash
# Verificando configurações de segurança (exemplo conceitual)
az security contact list --output table
```

## **🚦 Principais Desafios e Soluções**

|	Desafio										|Solução Implementada	|
|-----------------------------------------------|-----------------------|
|	Gestão de Acessos Granulares				|Implementação de RBAC com princípio do menor privilégio	|
|	Autenticação Segura para Usuários Remotos	|MFA obrigatório para acesso externo	|
|	Proteção contra Ameaças						|Microsoft Defender para Nuvem com detecção contínua	|
|	Compliance e Governança						|Azure Policy para enforcement de standards de segurança	|


## **📈 Melhores Práticas Aplicadas**
1. **Princípio do Menor Privilégio**: Acesso mínimo necessário para cada função

2. **Autenticação Forte**: MFA habilitado para todos os usuários administrativos

3. **Monitoramento Contínuo**: Microsoft Defender para detecção proativa de ameaças

4. **Governança Automatizada**: Azure Policy para compliance automático

5. **Defesa em Camadas**: Múltiplas camadas de segurança (Zero Trust)

## **💡 Casos de Uso Implementados**
- **Acesso Administrativo**: MFA + Acesso Condicional + RBAC para admins

- **Colaboração B2B**: Azure AD B2B com acesso limitado a recursos específicos

- **Proteção de Workloads**: Microsoft Defender para Nuvem em VMs críticas

- **Governança**: Azure Policy para enforcement de tags e configurações

## **🔗 Links Úteis e Materiais de Apoio**
[Microsoft Entra ID Documentation](https://learn.microsoft.com/entra/identity/)

[Azure RBAC Documentation](https://learn.microsoft.com/azure/role-based-access-control/)

[Microsoft Defender para Nuvem](https://learn.microsoft.com/azure/defender-for-cloud/)

[Zero Trust Framework](https://www.microsoft.com/security/business/zero-trust)

[Slides do Curso - Identidade e Segurança](https://web.dio.me/track/formacao-microsoft-az-900-certification/course/202c32bd-209b-45fa-8b96-61b8f7be378c/learning/de97d305-ecdd-4be1-b7aa-b061a5485acb?autoplay=1)

## **🌐 Arquitetura de Segurança**
- **Identity First**: Identidade como perímetro primário de segurança

- **Detection and Response**: Detecção contínua e resposta a ameaças

- **Data Protection**: Criptografia em repouso e em trânsito

- **Network Security**: Segmentação e microssegmentação

## **📝 Conclusão e Insights**
O laboratório proporcionou uma compreensão abrangenda dos pilares de segurança Azure:

- A identidade é o novo perímetro de segurança na nuvem

- O modelo Zero Trust redefine a abordagem de segurança tradicional

- RBAC e Acesso Condicional permitem governança granular

- Microsoft Defender oferece proteção unificada across multicloud

## **🎯 Próximos Passos de Aprendizado**
- Profundar em Microsoft Entra ID Premium features

- Estudar Azure Active Directory Federation Services (ADFS)

- Explorar Azure Sentinel para SIEM e SOAR

- Aprender Azure Policy e Blueprints

- Certificação SC-900 (Security, Compliance, Identity Fundamentals)

*Desenvolvido como parte do Bootcamp Formação Microsoft AZ-900 Certification na DIO*