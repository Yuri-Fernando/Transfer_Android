# 📲 transfer_android — transferência massiva de imagens do Android para o PC via ADB, com limpeza segura pós-cópia

### Python · ADB (Android Debug Bridge) · subprocess · tqdm · Jupyter · Automation · Data Transfer

![python](https://img.shields.io/badge/python-3-4a5563) ![plataforma](https://img.shields.io/badge/plataforma-Windows%20%2B%20Android-4a5563) ![licen%C3%A7a](https://img.shields.io/badge/licen%C3%A7a-n%C3%A3o%20definida-4a5563)

## Status

🟢 **Concluído — Projeto de portfólio / Automação em Python**

O **transfer_android** é uma ferramenta em Python desenvolvida para automatizar a transferência de grandes volumes de imagens de dispositivos Android para o PC utilizando **ADB (Android Debug Bridge)**.

O projeto foi criado para resolver um problema prático de transferência de milhares de arquivos, especialmente imagens provenientes do WhatsApp, evitando limitações e overhead associados a métodos tradicionais de acesso ao armazenamento Android pelo Windows.

A solução utiliza uma estratégia de **transferência contínua da pasta**, seguida de limpeza automática no dispositivo somente após a conclusão bem-sucedida da cópia.

---

## Descrição / Contexto

A proposta é transformar um processo potencialmente lento e sujeito a falhas em um fluxo automatizado:

```mermaid
flowchart LR
    a["Android"] --> adb["ADB"] --> t["Transferência contínua"] --> pc["PC"]
    pc --> v["Validação da transferência"] --> l["Limpeza dos arquivos no Android"]
```

O script foi pensado especialmente para cenários envolvendo **milhares de imagens**, como bibliotecas de mídia do WhatsApp.

---

## 🧭 Origem do Projeto — Problema

Transferir grandes quantidades de arquivos utilizando o Windows Explorer e MTP pode resultar em:

- Lentidão;
- Travamentos;
- Interrupções;
- Falhas durante a cópia;
- Dificuldade para concluir grandes volumes de arquivos.

O projeto utiliza ADB como alternativa para estabelecer comunicação direta com o dispositivo Android e realizar a transferência por meio de uma sessão contínua.

---

## 🎯 Objetivo

Automatizar a transferência de grandes volumes de arquivos entre Android e PC, com foco em:

- Velocidade;
- Estabilidade;
- Redução de operações individuais por arquivo;
- Automação da limpeza após cópia;
- Adaptação para diferentes diretórios;
- Operação simples via script Python.

---

## ✨ Funcionalidades

- Transferência de grandes volumes de imagens;
- Comunicação com Android através de ADB;
- Transferência da pasta como fluxo contínuo;
- Definição de origem no dispositivo;
- Definição de destino no PC;
- Execução automatizada pelo Python;
- Limpeza automática após transferência;
- Proteção contra exclusão antes da conclusão da cópia;
- Possibilidade de adaptação para outras pastas do dispositivo.

---

## 🏗️ Arquitetura do Fluxo

```mermaid
flowchart TB
    subgraph R1["Transferência"]
        direction LR
        dev["Android Device"] -->|"USB"| adb["ADB<br/>Android Bridge"] --> py["Python<br/>transfer script"] --> pc["PC / Storage"]
    end
    subgraph R2["Validação e limpeza"]
        direction LR
        q{"Transfer<br/>validated?"} -->|"Não"| stop["Stop"]
        q -->|"Sim"| del["Delete source"] --> sp["Android space<br/>reclaimed"]
    end
    R1 --> R2
```

---

## ⚙️ Funcionamento — Estratégia de Transferência

O principal diferencial do projeto está na utilização do **ADB** para comunicação direta com o dispositivo.

Em vez de depender de operações individuais para milhares de arquivos:

```text
Arquivo 1 → conexão
Arquivo 2 → conexão
Arquivo 3 → conexão
...
Arquivo 10000 → conexão
```

a abordagem busca manter uma sessão contínua para a transferência:

```mermaid
flowchart LR
    p["Pasta"] --> a["ADB"] --> s["Stream contínuo"] --> pc["PC"]
```

Essa estratégia reduz o overhead associado ao gerenciamento individual dos arquivos.

---

## 🛡️ Segurança da Limpeza

A exclusão dos arquivos no dispositivo é executada somente após a conclusão da transferência.

Fluxo:

```mermaid
flowchart LR
    i["Iniciar transferência"] --> t["Transferir arquivos"] --> q{"Transferência concluída?"}
    q -->|"Não"| n["Não apagar arquivos"]
    q -->|"Sim"| l["Executar limpeza"] --> e["Liberar espaço"]
```

Essa lógica reduz o risco de perder os arquivos de origem em uma transferência incompleta.

---

## 🔎 Exemplo de Fluxo

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        w["WhatsApp Media"] --> s["Android Storage"] --> a["ADB"] --> py["transfer_whatsapp.py"]
    end
    subgraph R2[" "]
        direction LR
        pc["PC / Backup"] --> ok["Transferência concluída"] --> rm["Arquivos removidos do Android"]
    end
    R1 --> R2
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
```

---

## 🛠️ Tecnologias

| Categoria | Tecnologia |
|---|---|
| Linguagem | **Python 3.x** |
| Comunicação | **ADB / Android Debug Bridge** |
| Interface | USB |
| Sistema | Android + Windows |
| Automação | Python Script |
| Transferência | ADB |

---

## 🚀 Aplicações — Casos de Uso

#### WhatsApp

Transferência de grandes volumes de imagens e mídias armazenadas no dispositivo.

#### Backup Local

Criação de cópias locais de diretórios do Android.

#### Limpeza de Armazenamento

Transferir arquivos para o PC e liberar espaço no dispositivo.

#### Migração de Dados

Mover grandes volumes de arquivos entre Android e computador.

#### Automação

Transformar uma tarefa manual e repetitiva em um processo executável por script.

---

## 🎓 O que este projeto demonstra

- Automação com Python;
- Integração Python + ferramentas do sistema;
- Comunicação com dispositivos Android;
- Uso de ADB;
- Automação de transferência de dados;
- Processamento de grandes volumes de arquivos;
- Estratégias para redução de overhead;
- Automação de tarefas operacionais;
- Tratamento de fluxo de transferência;
- Controle de exclusão após validação;
- Integração entre software e dispositivos.

---

## 🗺️ Roadmap

**F1 — Transferência via ADB** ✅ Concluída — células “Teste 1” e “Versão total” do notebook: cópia da pasta inteira com `adb pull` e limpeza só após sucesso.

**F2 — Variações de desempenho** ✅ Concluída — células “Versão com Lotes”, “Turbo Mode” e “Mescla (Turbo e Lotes)” do notebook.

**F3 — Robustez e usabilidade** ⏳ Planejada — validação por hash, resume de transferências, logs e interface (itens de Próximos Passos).

---

## 🔮 Próximos Passos — Melhorias Futuras

- Interface gráfica;
- Detecção automática do dispositivo;
- Validação individual de arquivos;
- Comparação de hashes;
- Resume automático de transferências interrompidas;
- Barra de progresso;
- Logs estruturados;
- Relatórios de transferência;
- Seleção interativa de diretórios;
- Suporte a múltiplos dispositivos;
- Modo somente cópia;
- Modo mover;
- Backup incremental;
- Agendamento automático;
- Compressão opcional;
- Verificação de integridade pós-transferência.

---

## ▶️ Como rodar — Pré-requisitos

### Python

Python 3.x instalado no computador.

### ADB

O **Android Debug Bridge** deve estar instalado e configurado.

O ADB normalmente está disponível através das ferramentas de plataforma do Android SDK.

### Depuração USB

No Android:

1. Ativar o modo desenvolvedor;
2. Habilitar a depuração USB;
3. Conectar o dispositivo via USB;
4. Autorizar a chave de depuração no dispositivo.

---

## Configuração

O script permite configurar:

- Caminho do `adb.exe`;
- Diretório de origem no Android;
- Diretório de destino no PC.

Exemplo de localização do ADB no Windows:

```text
C:\Users\<seu_usuario>\AppData\Local\Android\Sdk\platform-tools\adb.exe
```

A estrutura deve ser ajustada conforme a instalação do Android SDK.

---

## Como Executar

### 1. Clonar

```bash
git clone https://github.com/Yuri-Fernando/Transfer_Android.git
cd Transfer_Android
```

### 2. Configurar ADB

Verifique se o dispositivo é reconhecido:

```bash
adb devices
```

O dispositivo deve aparecer como autorizado.

### 3. Configurar caminhos

Ajuste no script:

- caminho do ADB;
- pasta de origem no Android;
- pasta de destino no PC.

### 4. Executar

```bash
python transfer_whatsapp.py
```

No repositório atual o código está no notebook [`copiador_de_imagens_android.ipynb`](copiador_de_imagens_android.ipynb): abra-o no Jupyter, ajuste `caminho_adb`, `origem_android` e `destino_pc` na célula da versão desejada e execute-a. O comando acima vale quando a célula for exportada como `transfer_whatsapp.py`.

O processo executará a transferência e, após a conclusão bem-sucedida, realizará a limpeza da origem.

---

## 📁 Estrutura do repositório

```text
Transfer_Android/
├── copiador_de_imagens_android.ipynb  # versões total, lotes, turbo e mescla
└── LICENSE · README.md
```

Não há `.gitignore`. Todo o código está no notebook; não há um `transfer_whatsapp.py` versionado (ver Como Executar).

---

## ⚠️ Limitações

- O dispositivo precisa permitir depuração USB;
- A transferência depende da conexão física USB;
- O desempenho varia conforme o dispositivo, cabo, armazenamento e computador;
- O funcionamento depende da disponibilidade e configuração do ADB;
- A exclusão automática exige atenção especial aos diretórios configurados;
- O projeto foi desenvolvido principalmente para transferência Android → PC.

---

## Status

🟢 **Concluído**

A versão atual implementa:

- ✅ Comunicação via ADB;
- ✅ Transferência automatizada Android → PC;
- ✅ Processamento de grandes volumes de arquivos;
- ✅ Transferência contínua;
- ✅ Configuração de origem e destino;
- ✅ Execução via Python;
- ✅ Limpeza automática após transferência concluída;
- ✅ Proteção contra exclusão prematura;
- ✅ Estrutura adaptável para outros diretórios.

O projeto permanece como uma solução prática de **automação em Python e transferência de dados entre dispositivos**, demonstrando como uma abordagem de engenharia pode substituir processos manuais e pouco eficientes.

---

## Contexto / Observações

Ferramenta pessoal de automação, publicada como peça de portfólio. A limpeza apaga arquivos do dispositivo: use primeiro com uma pasta de teste.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
