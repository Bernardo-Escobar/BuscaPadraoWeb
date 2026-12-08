# 🔎 BuscaPadraoWeb — Busca de Padrões de Placas no HTML

Projeto acadêmico desenvolvido para a **Atividade M1**. A aplicação de terminal, escrita em **Java**, obtém o HTML de uma página web e usa um **autômato finito determinístico (AFD)** para buscar sequências com o formato alfanumérico de placas Mercosul.

---

## 🎯 Objetivo

Aplicar um AFD à busca de padrões em texto. O padrão utilizado é `LLLDLDD`, em que `L` representa uma letra maiúscula de `A` a `Z` e `D` representa um dígito de `0` a `9`. A sequência `ABC1D23` é um exemplo desse formato.

## 🧱 Estrutura de Arquivos

```text
BuscaPadraoWeb/
├── src/
│   ├── buscapadraoweb/
│   │   └── Main.java                # Configuração da URL, AFD e saída no terminal
│   └── buscaweb/
│       └── CapturaRecursosWeb.java  # Leitura do HTML via HTTP ou HTTPS
├── build.xml                        # Arquivo de compilação do Ant
├── manifest.mf                      # Manifesto do projeto
├── nbproject/                       # Configurações do projeto no NetBeans
├── bin/                             # Classes compiladas via terminal
├── build/                           # Artefatos de compilação do NetBeans
└── README.md
```

## ⚙️ Como Compilar e Executar

É necessário ter o **JDK** instalado, com `javac` e `java` disponíveis no terminal, e acesso à Internet para consultar a página configurada. O código usa apenas a biblioteca padrão do Java.

```powershell
git clone https://github.com/Bernardo-Escobar/BuscaPadraoWeb.git
cd BuscaPadraoWeb
javac -encoding UTF-8 -d bin src/buscapadraoweb/Main.java src/buscaweb/CapturaRecursosWeb.java
java -cp bin buscapadraoweb.Main
```

Se você já clonou o projeto, execute os dois últimos comandos na raiz do repositório.

## ✅ Funcionalidades

- **Captura do HTML.** Obtém o conteúdo da URL cadastrada no código-fonte.
- **Busca por transições de estado.** Percorre o HTML caractere por caractere usando uma tabela de transições.
- **Saída no terminal.** Imprime cada ocorrência reconhecida em uma linha.

## 🧪 Exemplo de Execução

Por padrão, o programa consulta `https://www.keplaca.com/`. Para testar outra página, altere a URL cadastrada em [`Main.java`](src/buscapadraoweb/Main.java) e compile novamente.

Uma página de teste com o trecho HTML abaixo fornece uma sequência no formato buscado:

```html
<p>Placa de exemplo: ABC1D23.</p>
```

Nesse caso, a saída esperada inclui `ABC1D23`. Os resultados da execução com a URL original dependem do conteúdo e da disponibilidade da página.

A busca é feita no HTML bruto. Uma correspondência indica um padrão textual, que também pode aparecer em atributos, scripts ou outros trechos do documento. A implementação atual pode falhar quando a página não é carregada ou quando uma sequência reconhecida é seguida imediatamente por outra letra maiúscula ou dígito.

## 📚 Conceitos Praticados

- Autômatos finitos determinísticos, alfabetos e estados de aceitação.
- Representação de transições em uma matriz.
- Busca de padrões em texto.
- Leitura de conteúdo web com a biblioteca padrão do Java.

## 👨‍💻 Autores

- Bernardo Victoria Escobar Silva
- Gabriel Santos Bortoloci
- Jallison

## 📝 Licença

Projeto acadêmico. O repositório não inclui um arquivo de licença.
