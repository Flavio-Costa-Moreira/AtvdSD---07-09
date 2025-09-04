# Sistema de Mensagens Distribuídas - IFBA
## Instruções Completas de Instalação e Execução

### 1. Estrutura de Diretórios
Crie a seguinte estrutura de pastas:

```
sistema-mensagens-distribuidas/
├── src/
│   └── br/
│       └── ifba/
│           └── saj/
│               └── distributed/
│                   ├── model/
│                   │   ├── Message.java
│                   │   └── User.java
│                   ├── protocol/
│                   │   └── MessageProtocol.java
│                   ├── service/
│                   │   ├── AuthenticationService.java
│                   │   └── MessageBoard.java
│                   ├── node/
│                   │   └── DistributedNode.java
│                   ├── client/
│                   │   └── ClientInterface.java
│                   └── MainApplication.java
├── scripts/
│   ├── compile.sh
│   ├── start-demo.sh
│   └── start-client.sh
├── docs/
├── logs/
└── README.md
```

### 2. Criação dos Arquivos Java

#### 2.1. Arquivos do Modelo (pasta model/)

**Message.java**: Copie o código do primeiro artefato fornecido
**User.java**: Copie o código do primeiro artefato fornecido

#### 2.2. Protocolo (pasta protocol/)

**MessageProtocol.java**: Copie o código do primeiro artefato fornecido

#### 2.3. Serviços (pasta service/)

**AuthenticationService.java**: Copie o código do primeiro artefato fornecido
**MessageBoard.java**: Copie o código do primeiro artefato fornecido

#### 2.4. Nó Distribuído (pasta node/)

**DistributedNode.java**: Copie o código do segundo artefato fornecido

#### 2.5. Cliente (pasta client/)

**ClientInterface.java**: Copie o código do segundo artefato fornecido

#### 2.6. Aplicação Principal (pasta raiz do pacote)

**MainApplication.java**: Copie o código do segundo artefact fornecido

### 3. Scripts de Execução (pasta scripts/)

#### 3.1. compile.sh
```bash
#!/bin/bash
echo "Compilando projeto..."
cd ..
javac -cp src src/br/ifba/saj/distributed/*.java src/br/ifba/saj/distributed/**/*.java
echo "Compilação concluída!"
```

#### 3.2. start-demo.sh
```bash
#!/bin/bash
echo "Iniciando Sistema de Mensagens Distribuídas - Modo Demo"
cd ..
java -cp src br.ifba.saj.distributed.MainApplication demo
```

#### 3.3. start-client.sh
```bash
#!/bin/bash
echo "Iniciando Cliente do Sistema de Mensagens"
cd ..
java -cp src br.ifba.saj.distributed.client.ClientInterface
```

### 4. Como Executar

#### 4.1. Compilação
```bash
cd sistema-mensagens-distribuidas
chmod +x scripts/*.sh
./scripts/compile.sh
```

#### 4.2. Execução - Modo Demo (Recomendado)

**Terminal 1** (Sistema):
```bash
./scripts/start-demo.sh
```

**Terminal 2** (Cliente):
```bash
./scripts/start-client.sh
```

#### 4.3. Execução - Modo Manual (3 Nós Separados)

**Terminal 1:**
```bash
java -cp src br.ifba.saj.distributed.MainApplication start
# Digite: node1
```

**Terminal 2:**
```bash
java -cp src br.ifba.saj.distributed.MainApplication start
# Digite: node2
```

**Terminal 3:**
```bash
java -cp src br.ifba.saj.distributed.MainApplication start
# Digite: node3
```

**Terminal 4 (Cliente):**
```bash
java -cp src br.ifba.saj.distributed.client.ClientInterface
```

### 5. Roteiro de Testes

#### 5.1. Teste Básico de Funcionalidade

1. Execute o sistema em modo demo
2. Execute o cliente em terminal separado
3. Faça login com usuário `admin` e senha `123456`
4. Poste uma mensagem pública: "Primeira mensagem do sistema"
5. Faça logout e visualize mensagens públicas
6. Verifique que a mensagem aparece mesmo sem login

#### 5.2. Teste de Replicação

1. No modo demo, observe os logs do sistema
2. Poste mensagens via cliente
3. Verifique nos logs que as mensagens são replicadas para todos os nós:
   ```
   Mensagem adicionada ao mural: [timestamp] admin: Teste (público)
   Mensagem replicada para node2
   Mensagem replicada para node3
   ```

#### 5.3. Teste de Falha e Recuperação

1. Execute sistema em modo demo
2. Poste algumas mensagens via cliente
3. No menu do sistema, selecione "1" para simular falha do node2
4. Observe logs: `*** Nó node2 SIMULANDO FALHA ***`
5. Poste mais mensagens - deve continuar funcionando
6. No menu, selecione "2" para recuperar node2
7. Observe sincronização nos logs:
   ```
   *** Nó node2 RECUPERADO DA FALHA ***
   Mensagem sincronizada: [timestamp] admin: Mensagem (público)
   ```

#### 5.4. Teste de Autenticação

1. Tente acessar cliente sem login - deve permitir apenas visualizar mensagens públicas
2. Tente fazer login com credenciais inválidas - deve falhar
3. Faça login válido - deve permitir postar mensagens
4. Poste mensagem privada - deve aparecer apenas para usuários logados
5. Faça logout - mensagens privadas não devem aparecer

### 6. Usuários de Teste

- **admin** / 123456
- **user1** / password  
- **user2** / password
- **felipe** / ifba123

### 7. Evidências para Relatório

#### 7.1. Screenshots Necessários

1. **Inicialização do Sistema**: Captura da tela mostrando os 3 nós iniciando
2. **Login Bem-sucedido**: Cliente fazendo login com usuário válido
3. **Postagem de Mensagem**: Usuário postando mensagem via cliente
4. **Logs de Replicação**: Terminal do sistema mostrando replicação
5. **Simulação de Falha**: Logs mostrando nó offline
6. **Recuperação**: Logs mostrando sincronização após recuperação
7. **Mensagens Públicas**: Cliente visualizando mensagens sem login

#### 7.2. Logs para Coleta

Execute o sistema e colete logs mostrando:
- Inicialização dos nós e configuração de peers
- Autenticação de usuários
- Postagem e replicação de mensagens
- Simulação de falha de nó
- Recuperação e sincronização
- Diferentes tipos de mensagem (pública/privada)

### 8. Resolução de Problemas Comuns

#### 8.1. Erro "Address already in use"
- Aguarde alguns segundos entre execuções
- Use `netstat -tulpn | grep 808` para verificar portas ocupadas
- Mate processos antigos se necessário

#### 8.2. Erro de Compilação
- Verifique se todos os arquivos estão nos diretórios corretos
- Certifique-se que a declaração de package está correta em cada arquivo
- Use Java 8 ou superior

#### 8.3. Erro de Conexão no Cliente
- Verifique se o sistema está rodando
- Confirme que as portas 8081, 8082, 8083 estão livres
- Teste conectar apenas no node1 primeiro

#### 8.4. Mensagens não Replicam
- Verifique logs de erro nos nós
- Confirme que todos os peers estão configurados corretamente
- Teste com falha simulada desabilitada

### 9. Customizações Possíveis

#### 9.1. Adicionar Novos Usuários
Edite `AuthenticationService.java`, no construtor:
```java
users.put("novouser", new User("novouser", "senha123"));
```

#### 9.2. Modificar Portas
Altere as constantes em `MainApplication.java` e `ClientInterface.java`

#### 9.3. Adicionar Logging
Implemente sistema de logs em arquivo para melhor rastreabilidade

### 10. Entregáveis do Projeto

1. **Código-fonte completo** em repositório GitHub público
2. **README.md** com instruções de execução (use o do primeiro artefato)
3. **Relatório técnico** (mínimo 6 páginas) contendo:
   - Diagrama da arquitetura
   - Explicação da estratégia de consistência eventual
   - Documentação da autenticação implementada
   - Screenshots dos testes realizados
   - Logs de evidência de funcionamento
4. **Evidências de execução** (screenshots e logs)

### 11. Checklist Final

- [ ] Estrutura de diretórios criada
- [ ] Todos os 8 arquivos Java implementados
- [ ] Scripts de execução funcionando
- [ ] Compilação sem erros
- [ ] Modo demo executando
- [ ] Cliente conectando e funcionando
- [ ] Autenticação funcionando
- [ ] Mensagens sendo replicadas
- [ ] Falha simulada funcionando
- [ ] Recuperação e sincronização funcionando  
- [ ] Logs coletados para evidências
- [ ] Screenshots capturadas
- [ ] Repositório GitHub criado
- [ ] README documentado
- [ ] Relatório técnico redigido

O sistema está pronto para execução e demonstração conforme especificado no PDF da disciplina!
