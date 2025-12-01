# Conometro Simples

Um cronômetro simples em Python para Windows com duas modalidades:
- Cronômetro crescente (mede tempo até o usuário pressionar qualquer tecla).
- Contagem regressiva (a partir de X segundos, interrompível manualmente).

**Arquivo principal**: `conometro_simples.py`

**Funcionalidades**
- Medição de tempo crescente com atualização em tempo real.
- Contagem regressiva com possibilidade de interrupção manual.
- Interface de texto simples por menu.

**Requisitos**
- Windows (usa o módulo `msvcrt` para detectar teclas sem bloquear a execução).
- Python 3.8+ (ou superior). Testado em CPython no Windows.

**Como executar (PowerShell)**
1. Abra o PowerShell na pasta do projeto, por exemplo:

```powershell
Set-Location -Path "C:\Users\Aluno Manha\Downloads\Paulo\Conometro Simples"
```

2. Execute o script:

```powershell
python .\conometro_simples.py
```

3. Siga as instruções no menu. Para parar o cronômetro (modalidade crescente) ou interromper a contagem regressiva pressione qualquer tecla.

**Observações**
- O script depende do módulo padrão `msvcrt`, que funciona apenas no Windows. Em sistemas Unix/Linux/macOS será necessário adaptar a detecção de teclado (por exemplo com `curses` ou usando bibliotecas de terceiros).
- Não há dependências externas; não é necessário `requirements.txt`.

**Exemplo de uso**
- Escolha a opção `1` para iniciar o cronômetro crescente e pressione qualquer tecla para parar.
- Escolha a opção `2` e informe o tempo em segundos para iniciar a contagem regressiva.

**Contribuições**
- Pull requests são bem-vindos. Para melhorias sugeridas (como suporte multiplataforma), abra uma issue descrevendo o caso de uso.
