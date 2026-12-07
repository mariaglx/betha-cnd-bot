# Bot de emissão de CND – Portal do Cidadão (Betha)

Script em Python que emite e organiza Certidões Negativas de Débitos (CND) de produtores rurais no Portal do Cidadão da Betha Sistemas.

Desenvolvido durante meu estágio na Secretaria de Agricultura de São João do Oeste, de 03/2025 a 03/2026.

## Resultado

Automatizou uma tarefa repetitiva feita todo mês: emitir, conferir e renomear a CND de cada produtor da lista, de 30 a 80 produtores por rodada.

## O que o script faz

1. **Lê o relatório do Sicas Rural (PDF)** com `pdfplumber` e, linha a linha, encontra o CPF com expressão regular.
2. **Extrai o nome do produtor** do texto antes do CPF: remove caracteres especiais e corta o endereço rural (a partir de `LINHA`). CPFs repetidos são descartados.
3. **Abre o site da prefeitura com Selenium** e navega até Portal do Cidadão > Certidão Negativa.
4. **Para cada CPF:** seleciona a opção CPF, digita o número e manda emitir a certidão.
5. **Salva o PDF com PyAutoGUI** (Ctrl+S e Enter na janela do navegador) e espera o arquivo aparecer na pasta de destino.
6. **Classifica a certidão com PyPDF2**, lendo o texto da primeira página:
   - `Sem débitos pendentes` → **NEGATIVA**
   - `Com débitos pendentes` → **POSITIVA**
   - nenhum dos dois → **REVISAR** (para conferência manual)
7. **Renomeia o arquivo** no padrão `CND_STATUS_NOME_DO_PRODUTOR.pdf`.

Se uma etapa gera erro, o script volta para a tela inicial do sistema e tenta de novo, até 3 vezes por CPF.

URLs e caminhos ficam no `.env`, fora do código. O `.gitignore` exclui o `.env` e os PDFs, então nenhum dado de produtor vai para o repositório.

## Tecnologias

- Python 3.12+
- Selenium + webdriver-manager: navegação no portal
- PyAutoGUI: digitação do CPF e salvamento do arquivo
- pdfplumber: leitura do relatório do Sicas Rural
- PyPDF2: leitura do texto da certidão para classificar
- python-dotenv: configuração por `.env`

## Requisitos

- Windows (onde o script foi usado), com o Google Chrome instalado. O webdriver-manager baixa o ChromeDriver compatível.
- Python 3.12+

## Configuração

1. Crie um ambiente virtual e instale as dependências:

   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. Crie um arquivo `.env` na raiz do projeto:

   ```env
   ARQUIVO_FONTE=relatorio_sicas.pdf
   SITE_PREFEITURA=https://link-da-prefeitura.gov.br
   URL_BETHA_SISTEMA=https://link-do-sistema.faces
   DOWNLOAD_CERTIDAO=D:\Caminho\Para\Sua\Pasta
   ```

   | Variável | Para que serve |
   | :--- | :--- |
   | `ARQUIVO_FONTE` | Nome do PDF do Sicas Rural, na pasta do projeto (obrigatória) |
   | `SITE_PREFEITURA` | Página da prefeitura que tem o link para o Portal do Cidadão |
   | `URL_BETHA_SISTEMA` | Endereço da tela de emissão, usado para recomeçar entre um CPF e outro |
   | `DOWNLOAD_CERTIDAO` | Pasta onde as certidões são salvas. Se ficar vazia, o script cria `certidoes_baixadas/` na pasta do projeto |

## Como usar

1. Coloque o PDF exportado do Sicas Rural na pasta do projeto, com o nome definido em `ARQUIVO_FONTE`.
2. Execute:

   ```bash
   python bot_cnd.py
   ```

3. Não use o mouse nem o teclado enquanto o script roda: o PyAutoGUI usa os dois para digitar e salvar.
4. Ao final, as certidões estão na pasta de destino, já renomeadas. As marcadas como `REVISAR` precisam ser abertas e conferidas à mão.

Se já existir na pasta um arquivo com o mesmo nome, ele é substituído.

## Limitações

- A extração do nome depende do layout do relatório do Sicas Rural (o corte do endereço procura a palavra `LINHA`).
- A emissão depende dos elementos da página do portal (como o campo `mainForm:cpf`); se a página mudar, os seletores precisam ser ajustados.
- As esperas entre as etapas são tempos fixos (`time.sleep`).

## Uso de IA

Usei o Gemini como apoio para pensar a lógica do fluxo e montar as expressões regulares de extração de CPF e nome.

## Próximos passos

- Empacotar com PyInstaller para rodar em máquinas sem Python instalado.
- Criar uma interface simples para escolher o PDF e a pasta de destino.
- Aceitar outros modelos de relatório como fonte, extraindo CPF/CNPJ sem depender de um layout específico.
