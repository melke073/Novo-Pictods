# 📚 Conversor PDF para NDS

Transforme seus **PDFs** em arquivos prontos para ler no **Nintendo DS**, usando o aplicativo **Comic Books**. Tudo em uma janela simples, para Windows, sem precisar mexer em linha de comando.

Inspirado no **PictoDS**, mas pensado para quem quer converter quadrinhos, mangás e livros em PDF de forma rápida e fácil.

![Tela do programa](images/screenshot.png)

---

## ✨ O que ele faz

- Converte **um ou vários PDFs de uma vez**.
- Ajusta as páginas para o tamanho das telas do NDS (**256×192** por tela).
- Gera um arquivo **`.cbds`** ou uma **pasta de imagens** numeradas.
- Tem **prévia** da primeira página antes de converter.
- Interface em português, simples de entender, mas com várias opções.

### Opções disponíveis

| Opção | Para que serve |
|---|---|
| **Tamanho / modo** | Duas telas empilhadas (256×384), uma tela (256×192), dividir a página em duas imagens (topo e base) ou tamanho personalizado |
| **Formato da imagem** | JPG (menor tamanho), PNG, BMP 24 bits ou BMP 8 bits |
| **Salvar como** | Arquivo `.cbds` (recomendado) ou pasta de imagens |
| **Rotação** | Girar 90° para a esquerda ou para a direita (útil para ler com o DS deitado) |
| **Cor das bordas** | Branco ou preto, para preencher o espaço que sobrar |
| **Páginas** | Converta só um trecho, por exemplo `1-10, 15, 20-` (vazio = todas) |
| **Qualidade JPG** | Controla qualidade × tamanho do arquivo |
| **Contraste** | Deixa o texto e o desenho mais fortes ou mais suaves |
| **Preto e branco** | Converte para tons de cinza (arquivos menores) |
| **Cortar margens brancas** | Remove as bordas vazias da página e aproveita melhor a tela |
| **Aumentar nitidez** | Deixa o texto mais legível na tela pequena |
| **Mangá** | Inverte a ordem das páginas (leitura da direita para a esquerda) |

---

## 💻 Requisitos

- **Windows 10 ou 11**
- **Python 3.10 ou mais novo** ([baixar aqui](https://www.python.org/downloads/windows/))
  - Na instalação do Python, **marque a caixa "Add python.exe to PATH"**. Isso é importante!
- Conexão com a internet **só na primeira instalação** (para baixar os componentes)

> 💡 **Não quer instalar o Python?** Veja a seção [Baixar o .exe pronto](#-baixar-o-exe-pronto-sem-python).

---

## 🚀 Como instalar (passo a passo)

### 1️⃣ Baixe o projeto

Clique no botão verde **Code → Download ZIP** nesta página e salve o arquivo no seu computador.

### 2️⃣ Extraia o ZIP

> ⚠️ **Não abra o programa de dentro do ZIP!** Antes de qualquer coisa, **clique com o botão direito no arquivo ZIP e escolha "Extrair tudo..."**. Depois use os arquivos da pasta que foi criada.

### 3️⃣ Instale (só na primeira vez)

Dentro da pasta extraída:

1. Clique com o **botão direito do mouse** no arquivo **`instalar.bat`**
2. Escolha **"Executar como administrador"**
3. Se o Windows perguntar se você permite, clique em **Sim**
4. Aguarde. Ele instala tudo sozinho e cria um **atalho na Área de Trabalho**
5. Quando aparecer *"Pronto!"*, pode fechar a janela

### 4️⃣ Abra o programa

Você tem duas formas:

- Use o atalho **"Conversor PDF NDS"** na Área de Trabalho, ou
- Clique com o **botão direito do mouse** em **`iniciar.bat`** e escolha **"Executar como administrador"**

> 🔑 **Resumo importante:** depois de extrair o ZIP, tanto o `instalar.bat` quanto o `iniciar.bat` precisam ser abertos com **botão direito → Executar como administrador**.

---

## 🎮 Como usar

1. **Escolha os PDFs:** clique em **Adicionar PDFs...** e selecione um ou mais arquivos.
2. **Escolha onde salvar:** a pasta padrão é `Documentos\NDS`. Clique em **Procurar...** para mudar.
3. **Ajuste as opções** (ou deixe como está, o padrão já funciona bem).
4. Clique em **Ver prévia da 1ª página** para conferir como vai ficar.
5. Clique em **Converter** e espere a barra de progresso chegar ao fim.
6. Clique em **Abrir pasta de saída** para ver os arquivos prontos.

### 📲 Passando para o Nintendo DS

1. Desligue o NDS e retire o **cartão SD** (ou use o leitor de cartão do seu flashcart).
2. Conecte o cartão ao computador.
3. Copie o arquivo **`.cbds`** (ou a pasta de imagens) para uma pasta no cartão.
4. Coloque o cartão de volta, abra o **Comic Books** e escolha o arquivo.

---

## 🧠 Dicas para um resultado melhor

- **Quadrinhos coloridos:** use JPG com qualidade entre 75 e 85.
- **Mangá ou livros em preto e branco:** marque **Preto e branco**, **Cortar margens brancas** e **Aumentar nitidez**. O arquivo fica menor e o texto mais claro.
- **Texto muito pequeno?** Teste o modo **"Dividir página em 2 imagens"** ou use a **rotação** para ler com o DS deitado.
- **Mangá em PDF:** marque a opção **Mangá** para a ordem das páginas ficar correta.
- **Arquivo muito grande?** Diminua a qualidade do JPG ou use preto e branco.
- Sempre use a **prévia** antes de converter um PDF grande.

---

## 📦 Baixar o .exe pronto (sem Python)

Se você prefere não instalar o Python, veja a página de **[Releases](../../releases)** deste projeto. Lá você pode baixar o programa já pronto em um arquivo `.exe`.

Você também pode gerar o `.exe` sozinho: instale o Python e execute **`gerar_exe.bat`** (também como administrador). O arquivo ficará na pasta `dist`.

---

## 🛠️ Problemas comuns

**"Python não foi encontrado"**
Instale o Python e marque **"Add python.exe to PATH"** durante a instalação. Depois, execute o `instalar.bat` de novo.

**O `instalar.bat` ou o `iniciar.bat` fecha rápido ou dá erro**
Confirme que você **extraiu o ZIP** e que abriu o arquivo com **botão direito → Executar como administrador**.

**A janela azul "O Windows protegeu o computador"**
É um aviso comum para arquivos baixados da internet. Clique em **Mais informações → Executar assim mesmo**. O código do projeto é aberto e você pode conferi-lo.

**O antivírus apontou o `.exe`**
Executáveis criados com PyInstaller às vezes geram alerta falso. Se preferir, use a instalação com Python (`instalar.bat`), que roda o código-fonte direto.

**O Comic Books não abre o arquivo no NDS**
Tente trocar a configuração: use **"Pasta de imagens"** em vez de `.cbds`, ou mude o formato (JPG, PNG ou BMP). Cada versão de leitor pode aceitar formatos diferentes. Se achar um que funcione bem, conte nas [Issues](../../issues).

**Os arquivos ficaram muito pesados**
Diminua a qualidade JPG, marque **Preto e branco** ou use o modo de **uma tela só**.

**PDF protegido por senha**
Esses arquivos são ignorados. Remova a senha antes de converter.

---

## 🤝 Contribuindo

Achou um bug ou tem uma ideia? Abra uma **[Issue](../../issues)**. Se quiser ajudar com código, faça um *fork* e envie um *Pull Request*. Relatos de testes em diferentes modelos de NDS e leitores são muito bem-vindos!

---

## ⚖️ Aviso

- Este é um **projeto independente**, sem ligação com o PictoDS nem com os autores do Comic Books.
- Use apenas com **conteúdo que você tem direito de usar** (obras próprias, de domínio público ou com licença livre, ou cópias para uso pessoal onde a lei permitir). Este projeto **não distribui** quadrinhos nem livros.

---

## 📄 Licença

Distribuído sob a licença **AGPL-3.0**, por usar a biblioteca [PyMuPDF](https://pymupdf.readthedocs.io/). Veja o arquivo `LICENSE` para os detalhes.

### Feito com

- [Python](https://www.python.org/)
- [PyMuPDF](https://pymupdf.readthedocs.io/): leitura de PDF
- [Pillow](https://python-pillow.org/): tratamento das imagens
- [Tkinter](https://docs.python.org/3/library/tkinter.html): interface

---

⭐ Se o projeto te ajudou, deixe uma **estrela** no repositório!
