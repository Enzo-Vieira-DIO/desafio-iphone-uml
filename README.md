# Desafio: Modelando o iPhone com UML

Implementação do desafio prático da **Formação Java Developer (DIO)** — modelagem UML e implementação Java dos papéis do iPhone.

---

## 📋 Descrição do Desafio

Baseado no vídeo de lançamento do iPhone (2007), elaborar:

1. **Diagrama UML** de classes e interfaces representando os 3 papéis do iPhone
2. **Implementação em Java** (arquivos `.java`) das interfaces e classe

### Papéis do iPhone a Modelar

| Papel | Tipo | Métodos |
|-------|------|---------|
| **Reprodutor Musical** | Interface | `tocar()`, `pausar()`, `selecionarMusica(String)` |
| **Aparelho Telefônico** | Interface | `ligar(String)`, `atender()`, `iniciarCorreioVoz()` |
| **Navegador na Internet** | Interface | `exibirPagina(String)`, `adicionarNovaAba()`, `atualizarPagina()` |

**Classe `iPhone`** → implementa as 3 interfaces

---

## 🎯 Objetivos de Aprendizado

- Análise de requisitos e modelagem de negócio
- Programação Orientada a Objetos: **Interfaces** e **Implementação**
- Modelagem UML: Diagrama de Classes
- Princípios SOLID (Interface Segregation Principle)
- Versionamento com Git/GitHub

---

## 📁 Estrutura do Projeto

```
desafio-iphone-uml/
├── ReprodutorMusical.java     # Interface - Reprodutor Musical
├── AparelhoTelefonico.java    # Interface - Aparelho Telefônico
├── NavegadorInternet.java     # Interface - Navegador Internet
├── iPhone.java                # Classe principal implementando as 3 interfaces
├── diagrama-iphone.puml       # Diagrama UML (PlantUML)
└── README.md                  # Este arquivo
```

---

## 🛠️ Tecnologias

- **Java 17+**
- **PlantUML** (diagrama UML)
- **Git/GitHub**

---

## ▶️ Como Executar

### Pré-requisitos
- Java JDK 17+ instalado
- Git instalado

### Passos

```bash
# Clonar repositório
git clone https://github.com/Enzo-Vieira-DIO/desafio-iphone-uml.git
cd desafio-iphone-uml

# Compilar
javac *.java

# Executar
java iPhone
```

### Saída Esperada

```
Selecionando música: Bohemian Rhapsody
Tocando música
Música pausada
---
Ligando para (11) 99999-9999
Atendendo chamada
Iniciando correio de voz
---
Exibindo página: https://www.apple.com
Nova aba adicionada
Atualizando página
```

---

## 📊 Diagrama UML

### Visualização (PlantUML)

O arquivo `diagrama-iphone.puml` pode ser visualizado em:

- **PlantUML Online**: https://www.plantuml.com/plantuml/uml/
- **VS Code** com extensão PlantUML
- **IntelliJ IDEA** com plugin PlantUML

### Representação Mermaid

```mermaid
classDiagram
    class iPhone {
        +tocar(): void
        +pausar(): void
        +selecionarMusica(String): void
        +ligar(String): void
        +atender(): void
        +iniciarCorreioVoz(): void
        +exibirPagina(String): void
        +adicionarNovaAba(): void
        +atualizarPagina(): void
    }

    interface ReprodutorMusical {
        <<interface>>
        +tocar(): void
        +pausar(): void
        +selecionarMusica(String): void
    }

    interface AparelhoTelefonico {
        <<interface>>
        +ligar(String): void
        +atender(): void
        +iniciarCorreioVoz(): void
    }

    interface NavegadorInternet {
        <<interface>>
        +exibirPagina(String): void
        +adicionarNovaAba(): void
        +atualizarPagina(): void
    }

    iPhone ..|> ReprodutorMusical
    iPhone ..|> AparelhoTelefonico
    iPhone ..|> NavegadorInternet
```

---

## 📚 Referências

- **Vídeo Lançamento iPhone 2007**: https://www.youtube.com/watch?v=9ou608QQRq8
- **Formação Java Developer**: https://web.dio.me/track/formacao-java-developer
- **Slides do Curso**: https://docs.google.com/presentation/d/1kt8Qcrkcv0S0aph4vNcDHeo8G2ek6uyQ/edit
- **Repositório Base DIO**: https://github.com/digitalinnovationone/trilha-java-basico/tree/main/desafios/poo

---

## 👨‍💻 Autor

**Enzo Vieira**  
Estudante de Análise e Desenvolvimento de Sistemas (UniBF - 5º semestre)  
📍 São Paulo, Brasil

- **GitHub**: [Enzo-Vieira-DIO](https://github.com/Enzo-Vieira-DIO)
- **LinkedIn**: [Enzo Vieira](https://www.linkedin.com/in/enzovieira/)
- **Email**: enzovieira.trabalho@outlook.com

---

## 📜 Licença

Este projeto foi desenvolvido para fins educacionais como parte da **Formação Java Developer (DIO)**.

---

> *"O trabalho é a realização do possível."* — Maira Kalman