# 🛡️ Simulação de Malware em Python — Ransomware e Keylogger (Estudo Educacional)

Projeto desenvolvido como parte do desafio de código da **Digital Innovation One (DIO)**, referente ao curso *"Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger"*.

> ⚠️ **AVISO IMPORTANTE**
>
> Este repositório possui finalidade exclusivamente educacional. O objetivo é compreender, em nível conceitual e técnico, como ameaças como ransomware e keyloggers funcionam, para que profissionais de TI, NOC, suporte técnico e segurança da informação possam identificar, mitigar e prevenir esse tipo de ataque em ambientes reais.
>
> As demonstrações disponibilizadas utilizam dados fictícios e não implementam captura global de teclado, exfiltração de informações ou criptografia destrutiva de arquivos.
---
⚠️ Nota de transparência: A estruturação e a formatação desta documentação foram realizadas com o auxílio de uma Inteligência Artificial. Todo o conteúdo técnico, códigos e etapas aqui descritos foram fornecidos e validados por mim com base nas atividades desenvolvidas em aula. Esse direcionamento permitiu que a IA compreendesse o escopo da atividade e auxiliasse na organização de um material didático, seguro e adequado para publicação sobre Ransomware e Keylogger.⚠️ 




## 📚 1. Sobre o desafio

O curso propõe a criação de dois cenários simulados:

1. **Ransomware:** criptografia de arquivos de teste e geração de uma nota de resgate.
2. **Keylogger:** captura de teclas digitadas e envio automático dos dados capturados.

Optei por documentar o funcionamento teórico e a análise técnica de cada ameaça, utilizando demonstrações controladas para compreender os conceitos envolvidos.

O foco principal é desenvolver conhecimentos aplicáveis à minha atuação em **Suporte N2 / NOC em ISP**, especialmente na identificação de comportamentos suspeitos, análise de tráfego e resposta a incidentes.

---

# 🔐 2. Ransomware — Como funciona

## Conceito

Um ransomware é um tipo de malware que restringe o acesso da vítima aos próprios dados, geralmente por meio de criptografia, exigindo pagamento de resgate (normalmente em criptomoedas) para supostamente fornecer a chave de recuperação.

## Fluxo técnico típico

1. **Infecção inicial:** phishing, anexos maliciosos, exploração de vulnerabilidades ou RDP exposto.
2. **Reconhecimento:** o malware identifica diretórios e tipos de arquivos que podem ser comprometidos.
3. **Geração ou obtenção de chave:** utilização de criptografia simétrica, como AES, ou esquemas híbridos com criptografia assimétrica.
4. **Criptografia:** os arquivos são transformados em dados ilegíveis sem a chave correspondente.
5. **Nota de resgate:** criação de arquivos com instruções para pagamento.
6. **Pressão psicológica:** utilização de prazos, ameaças de exclusão dos dados e aumento do valor exigido.

## Por que a criptografia não é o problema?

Bibliotecas como `cryptography` e algoritmos como AES são ferramentas legítimas utilizadas em segurança da informação, backups, VPNs e proteção de dados.

O que caracteriza o ransomware como ameaça é o uso não autorizado desses mecanismos para impedir o acesso aos dados de terceiros e exigir pagamento pela recuperação.

## Indicadores de Comprometimento (IoCs)

- Pico repentino de operações de entrada e saída (I/O) em disco.
- Alteração em massa de extensões de arquivos.
- Criação de arquivos como `README`, `DECRYPT` e `HOW_TO_RECOVER`.
- Processos desconhecidos realizando varreduras em diretórios.
- Tentativas de excluir cópias de sombra do Windows (`vssadmin delete shadows`).
- Tentativas de comprometer backups.
- Conexões de saída incomuns para endereços desconhecidos.
- Possível comunicação com servidores C2 (*Command and Control*).

---

## 💻 2.1. Estrutura do código — Ransomware

**Biblioteca utilizada:** `cryptography.fernet`

A biblioteca Fernet implementa criptografia simétrica autenticada, permitindo demonstrar como dados podem ser protegidos e posteriormente recuperados utilizando uma chave criptográfica.

### Principais funções analisadas

| Função | Finalidade |
|---|---|
| `gerar_chave()` | Geração de uma chave criptográfica. |
| `carregar_chave()` | Recuperação de uma chave armazenada. |
| `criptografar_arquivo()` | Representa o processo de criptografia de arquivos. |
| `encontrar_arquivos()` | Representa a identificação dos arquivos-alvo. |
| `criar_mensagem_resgate()` | Representa a criação de uma mensagem de resgate. |
| `main()` | Organização da execução principal. |

### Demonstração segura de criptografia em memória

O código abaixo demonstra a criptografia e a recuperação de dados fictícios, sem modificar arquivos do computador.

```python
from cryptography.fernet import Fernet

# 1. Gerar uma chave de criptografia
chave = Fernet.generate_key()

# 2. Inicializar o mecanismo de criptografia
fernet = Fernet(chave)

# 3. Criar dados fictícios para teste
dados = b"ARQUIVO DE TESTE - AMBIENTE EDUCACIONAL"

# 4. Criptografar os dados
dados_criptografados = fernet.encrypt(dados)

# 5. Recuperar os dados originais
dados_recuperados = fernet.decrypt(dados_criptografados)

# 6. Exibir os resultados
print("Dados originais:", dados)
print("Dados criptografados:", dados_criptografados)
print("Dados recuperados:", dados_recuperados)
```

### Resultado esperado

O terminal apresenta três informações:

- Dados originais: conteúdo antes da criptografia.
- Dados criptografados: conteúdo transformado pela chave.
- Dados recuperados: conteúdo original após a descriptografia.

Essa demonstração permite compreender a importância da chave criptográfica para a recuperação dos dados.

---

# ⌨️ 3. Keylogger — Como funciona

## Conceito

Um keylogger é um software ou dispositivo que captura as teclas digitadas pelo usuário.

Esse mecanismo pode ser utilizado de maneira legítima em aplicações de acessibilidade, automação e monitoramento autorizado. Entretanto, quando utilizado sem consentimento, pode representar uma ameaça à privacidade e à segurança das informações.

Entre os dados que podem ser comprometidos estão:

- Senhas e credenciais.
- Informações bancárias.
- Mensagens privadas.
- Dados pessoais.
- Informações corporativas.

## Fluxo técnico típico

1. **Captura de eventos:** utilização de mecanismos do sistema operacional para receber eventos de teclado.
2. **Identificação das teclas:** interpretação dos eventos de pressionamento e liberação.
3. **Armazenamento:** registro das informações capturadas.
4. **Furtividade:** tentativa de permanecer oculto durante a execução.
5. **Exfiltração:** envio das informações para uma infraestrutura externa.

## Biblioteca utilizada: `pynput`

A biblioteca `pynput` permite interagir com dispositivos de entrada, incluindo teclado e mouse.

No contexto do desafio, ela demonstra como aplicações podem receber eventos de pressionamento e liberação de teclas.

### Principais componentes analisados

| Componente | Finalidade |
|---|---|
| `on_press` | Função acionada quando uma tecla é pressionada. |
| `on_release` | Função acionada quando uma tecla é liberada. |
| `keyboard.Listener` | Responsável por acompanhar eventos do teclado. |
| `keyboard.Key.esc` | Representa a tecla ESC. |
| `listener.join()` | Aguarda a finalização do processo de escuta. |
| `listener.start()` | Inicia a execução do listener. |

### Demonstração segura de eventos de entrada

```python
def simular_captura():
    print("SIMULADOR DE EVENTOS DO TECLADO")
    print("Digite uma mensagem para testar.")
    print("Digite SAIR para encerrar.")

    while True:
        tecla = input("Entrada: ")

        if tecla.upper() == "SAIR":
            print("Simulação encerrada.")
            break

        print(f"Entrada recebida: {tecla}")


simular_captura()
```

A demonstração utiliza exclusivamente entradas fornecidas pelo próprio usuário no terminal, sem monitorar outras aplicações ou capturar informações externas.

## Indicadores de Comprometimento (IoCs)

- Processos desconhecidos com comportamento de captura de entrada.
- Tráfego de rede periódico e incomum para servidores SMTP externos.
- Arquivos de log crescendo continuamente em diretórios temporários.
- Novas entradas de persistência no Agendador de Tarefas.
- Alterações suspeitas nas chaves de inicialização do Registro do Windows.
- Alertas de antivírus ou EDR relacionados à captura de entrada.

**Relação com MITRE ATT&CK:**

T1056 — Input Capture.

---

# 🕵️ 4. Técnicas de furtividade (Stealth) — Ocultação de Keyloggers

Uma característica comum de keyloggers maliciosos é a tentativa de permanecerem ocultos durante sua execução, dificultando a identificação por parte do usuário e das ferramentas de monitoramento.

Essas técnicas são conhecidas como *Stealth Techniques* e podem envolver diferentes mecanismos do sistema operacional.

## Principais técnicas observadas

### 1. Execução em segundo plano

O malware tenta executar suas atividades sem apresentar uma janela visível ao usuário.

### 2. Disfarce de processos (Masquerading)

Utilização de nomes semelhantes aos de processos legítimos do sistema para dificultar a identificação de atividades suspeitas.

### 3. Persistência no sistema

Utilização de mecanismos como:

- Chaves de inicialização do Windows.
- Tarefas agendadas.
- Serviços do sistema operacional.

Esses mecanismos podem permitir que uma ameaça volte a ser executada após a reinicialização do computador.

### 4. Ocultação de arquivos

Armazenamento de componentes em diretórios pouco utilizados ou com nomes que aparentam pertencer ao sistema operacional.

### 5. Comunicação discreta

Envio periódico de informações para servidores externos, tentando evitar padrões de tráfego facilmente identificáveis.

## 🔎 Como identificar essas atividades?

- Verificar processos desconhecidos no Gerenciador de Tarefas.
- Analisar programas configurados para iniciar com o Windows.
- Inspecionar tarefas agendadas e serviços recém-criados.
- Verificar alterações suspeitas no Registro do Windows.
- Monitorar conexões de saída incomuns.
- Utilizar antivírus e soluções EDR para identificar comportamentos de captura de entrada.

## Relação com MITRE ATT&CK

| Técnica | Identificação |
|---|---|
| Input Capture | T1056 |
| Masquerading | T1036 |
| Boot or Logon Autostart Execution | T1547 |
| Hide Artifacts | T1564 |

O objetivo dessa análise não é reproduzir mecanismos de ocultação, mas desenvolver capacidade técnica para reconhecer, investigar e responder a esse tipo de ameaça.

---

# 🛡️ 5. Como se proteger — Reflexão sobre Defesa

A prevenção contra ransomware e keyloggers exige uma abordagem em diferentes camadas de segurança.

| Camada | Medidas de prevenção |
|---|---|
| Usuário final | Conscientização contra phishing e anexos suspeitos. |
| Endpoint | Antivírus e EDR atualizados, com detecção comportamental. |
| Rede | Firewall com regras de saída restritas e monitoramento de tráfego anômalo. |
| Backup | Backups frequentes, offline ou imutáveis, seguindo a regra 3-2-1. |
| Sandboxing | Análise de arquivos suspeitos em ambientes isolados. |
| Permissões | Aplicação do princípio do menor privilégio. |
| Atualizações | Gerenciamento constante de patches de segurança. |
| Resposta a incidentes | Isolamento da máquina comprometida e preservação de evidências. |

## Regra de backup 3-2-1

Uma estratégia importante contra ransomware consiste em:

- **3 cópias:** manter três cópias dos dados.
- **2 mídias:** utilizar pelo menos dois tipos diferentes de armazenamento.
- **1 cópia externa:** manter uma cópia isolada do ambiente principal.

Backups imutáveis e testes periódicos de restauração também são importantes.

---

# 🌐 6. Aplicação prática no meu dia a dia — Suporte N2 / NOC em ISP

Como atuo com monitoramento de rede e diagnóstico de incidentes em um provedor de internet, os conceitos deste desafio possuem relação direta com atividades de infraestrutura e segurança.

### Detecção de anomalias de tráfego

Um cliente ou servidor interno gerando um volume incomum de conexões de saída pode indicar exfiltração de dados ou possível comunicação com servidores C2.

### Monitoramento proativo

Ferramentas como Zabbix e Grafana podem auxiliar na identificação de comportamentos anormais, como:

- Picos de utilização de rede.
- Aumento de tráfego de saída.
- Consumo anormal de recursos.
- Indisponibilidade de equipamentos.
- Alterações inesperadas no comportamento de serviços.

### Análise de endpoints

A identificação de processos suspeitos, alterações de inicialização e atividades incomuns permite encaminhar incidentes para análise especializada.

### Orientação aos usuários finais

O suporte técnico também possui papel importante na prevenção, orientando os clientes sobre:

- Reconhecimento de phishing.
- Utilização de senhas fortes.
- Autenticação multifator (MFA).
- Atualização dos sistemas.
- Cuidados com anexos e links desconhecidos.

### Resposta a incidentes

Diante de um possível comprometimento, algumas medidas importantes são:

1. Identificar o equipamento afetado.
2. Isolar o equipamento da rede quando necessário.
3. Preservar logs e evidências.
4. Comunicar a equipe responsável pela segurança.
5. Investigar a origem do incidente.
6. Realizar a recuperação segura do ambiente.

---

# 📖 7. Referências

- Python — Documentação oficial: https://docs.python.org/3/
- Cryptography — Documentação oficial: https://cryptography.io/
- PyPI — Biblioteca pynput: https://pypi.org/project/pynput/
- Python — Biblioteca smtplib: https://docs.python.org/3/library/smtplib.html
- MITRE ATT&CK — Input Capture (T1056): https://attack.mitre.org/techniques/T1056/
- MITRE ATT&CK — Data Encrypted for Impact (T1486): https://attack.mitre.org/techniques/T1486/
- MITRE ATT&CK — Masquerading (T1036): https://attack.mitre.org/techniques/T1036/
- MITRE ATT&CK — Boot or Logon Autostart Execution (T1547): https://attack.mitre.org/techniques/T1547/
- MITRE ATT&CK — Hide Artifacts (T1564): https://attack.mitre.org/techniques/T1564/

---

# ✅ 8. Conclusão

Este estudo reforçou a importância de compreender a lógica ofensiva dos ataques para melhorar a postura defensiva de uma infraestrutura.

Durante o desenvolvimento da documentação, foram explorados conceitos relacionados à criptografia, captura de eventos de teclado, persistência, furtividade, indicadores de comprometimento e monitoramento de rede.

Mais do que reproduzir códigos maliciosos, o valor real do aprendizado está em saber reconhecer os sinais, compreender os mecanismos utilizados pelos atacantes, conter impactos e orientar a prevenção.

Essas competências são fundamentais para profissionais que atuam em suporte técnico, NOC, infraestrutura de redes e segurança da informação.

O conhecimento adquirido neste desafio contribui para minha evolução profissional e para o desenvolvimento de uma visão mais analítica sobre segurança de ambientes computacionais.

---

**Autor:** Vitor Santos  
**Curso:** Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger — DIO
**Finalidade:** Projeto educacional e análise técnica de segurança da informação.
**Ambiente:** Estudos controlados, com dados fictícios e demonstrações não destrutivas.

