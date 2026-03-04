# transfer_android
# Transferência Massiva de Imagens WhatsApp do Android para PC via ADB

Este script Python resolve um problema clássico: copiar/mover **mais de 10.000 imagens** da pasta WhatsApp do seu celular Android para o PC de forma rápida, estável e segura.  
  
---  
  
## Por que esse script?  
  
Se você já tentou copiar milhares de imagens do WhatsApp pelo Windows Explorer ou métodos tradicionais, sabe que o processo **trava, demora demais ou simplesmente não conclui**. Isso acontece porque o protocolo MTP (usado pelo Windows para acessar o celular) não é eficiente para grandes volumes de arquivos.  
  
---  
  
## Como funciona?  
  
- Usa o **ADB (Android Debug Bridge)**, uma ferramenta oficial do Android para comunicação direta com o dispositivo.  
- O script faz um **stream contínuo** da pasta inteira, evitando overhead de abrir/fechar conexão para cada arquivo.  
- Após a transferência, o script **apaga os arquivos do celular**, liberando espaço automaticamente.  
- Tudo isso com segurança: só apaga se a cópia foi concluída com sucesso.  
  
---  
  
## Pré-requisitos  
  
- **Python 3.x** instalado no PC.  
- **ADB instalado e configurado** (normalmente vem com o Android Studio).  
- **Depuração USB ativada no celular**:  
  1. Ative o modo desenvolvedor (toque 7x no número da versão).  
  2. Ative a depuração USB nas opções do desenvolvedor.  
- Celular conectado via USB com permissão concedida para depuração.  
  
---  
  
## Como usar  
  
1. Clone este repositório ou copie o script `transfer_whatsapp.py`.  
2. Ajuste o caminho do `adb.exe` no script, normalmente em:  

C:\Users<seu_usuario>\AppData\Local\Android\Sdk\platform-tools\adb.exe

3. Ajuste os caminhos da pasta origem no celular e destino no PC, se necessário.  
4. Execute o script:  

python transfer_whatsapp.py

5. Aguarde a transferência e limpeza automática.  

---  

## Benefícios  

- Transferência rápida e confiável de milhares de arquivos.  
- Liberação automática de espaço no celular.  
- Evita travamentos e erros comuns do Windows Explorer/MTP.  
- Fácil de usar e adaptar para outras pastas.  

---  

## Comunicação e estabilidade  

O segredo está na **comunicação direta via ADB**, que mantém um canal aberto para transferência contínua, diferente do MTP que abre e fecha conexões para cada arquivo, causando lentidão e travamentos.  

---  

## Licença  

MIT License — Use, modifique e compartilhe à vontade.  

---  

## Contato  

Criado por Yuri — Engenheiro, Doutorando em Ciência da Computação.
