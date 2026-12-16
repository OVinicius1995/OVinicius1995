<p align="center">
  <img src="assets/banner.svg" alt="Vinícius Oliveira: desenvolvedor Delphi que constrói agentes de IA com travas de segurança" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vinicius-oliveira-devops/"><strong>LinkedIn</strong></a>
  &nbsp;·&nbsp;
  <a href="mailto:abreu-vinicius15@hotmail.com"><strong>abreu-vinicius15@hotmail.com</strong></a>
  &nbsp;·&nbsp;
  <a href="#meus-trabalhos"><strong>Meus trabalhos</strong></a>
</p>

## 👋 Hello World!

<img src="https://raw.githubusercontent.com/OVinicius1995/OVinicius1995/img/Assets/Eu.jpg" alt="Foto de Vinícius Oliveira" width="170" align="right" />

Sou **Vinícius Oliveira**, desenvolvedor Delphi em um ERP legado de grande porte. Comecei no **suporte técnico**, passei pelo **QA** e cheguei ao **desenvolvimento**. Essa ordem moldou o meu jeito de trabalhar: antes de pensar em como fazer, penso em como pode dar errado.

Hoje uso esse olhar para construir **agentes de IA que trabalham com travas**: cada etapa passa por aprovação humana, o que não pode dar errado é bloqueado automaticamente e o custo é medido, não estimado. Também crio ferramentas para o dia a dia de quem testa, como gravação de evidências e compressão de vídeos para o Jira.

Sou formado em **Engenharia de Software** pela Unicesumar e sigo estudando **Clean Code**, arquitetura em camadas e padrões de projeto, com *O Codificador Limpo* (Robert C. Martin) como referência. Pratico inglês todos os dias.

<br clear="right" />

## ⚡ Em poucas palavras

| | |
|---|---|
| 💼 **Hoje** | Desenvolvedor Delphi em ERP legado (Delphi XE2, Spring4D, Firebird) |
| 🤖 **Foco atual** | Agentes de IA no desenvolvimento, com aprovação humana e hooks de segurança |
| 🧭 **Origem** | Suporte técnico → QA → Desenvolvimento |
| 🛠️ **Ferramentas próprias** | Eagle Eyes, Jira Video Compressor e ViniTools |
| 🎓 **Formação** | Engenharia de Software · Unicesumar |

## 🌟 Em destaque: Orquestrador de agentes para ERP Delphi

[**orquestrador-agentes-delphi**](https://github.com/OVinicius1995/orquestrador-agentes-delphi): um orquestrador e 8 subagentes do Claude Code que montei para a manutenção diária de um ERP Delphi legado. O código nunca muda sem um plano aprovado; commit e push ficam com o humano; arquivos Delphi só são editados preservando o encoding; e uma "trava do PO", nascida de um caso real, para tudo quando a issue pede para apagar dados ou mudar uma regra antiga.

```mermaid
flowchart LR
    T{Trava do PO} --> P[Plano]
    P --> E[Etapa]
    E --> A([Aprovação])
    A -->|próxima| E
    A --> R[Revisão]
    R --> C([Commit humano])

    classDef humano fill:#fff3cd,stroke:#b8860b,color:#000;
    class A,C humano;
```

O projeto inclui a medição de custo: comparei duas semanas de trabalho (orquestração x agente único) e usei o resultado para mudar as regras do próprio orquestrador. [Ver o projeto →](https://github.com/OVinicius1995/orquestrador-agentes-delphi)

<a id="meus-trabalhos"></a>

## 🗂️ Meus trabalhos

| # | Projeto | O que mostra | Stack |
|---|---|---|---|
| 01 | 🤖 [**Orquestrador de agentes para ERP Delphi**](https://github.com/OVinicius1995/orquestrador-agentes-delphi) | 8 subagentes com aprovação por etapa, hooks de bloqueio, trava do PO e relatório semanal de custo | Claude Code · Delphi · Firebird · PowerShell |
| 02 | 🦅 [**Eagle Eyes**](https://github.com/OVinicius1995/Eagle-Eyes) | Gravador de tela para evidências de teste: seleção de região, pausa sem cortes e MP4 único; releases com instalador | C# · .NET · WPF · FFmpeg |
| 03 | 🗜️ [**Jira Video Compressor**](https://github.com/OVinicius1995/Compressor) | Monitora a pasta de gravações e entrega o vídeo dentro do limite de anexo do Jira, sem tocar nos originais | C# · Windows Forms · .NET 9 · FFmpeg |
| 04 | 🧰 [**ViniTools**](https://github.com/OVinicius1995/Vinitools) | [Site](https://ovinicius1995.github.io/Vinitools/) que reúne os downloads e o passo a passo das minhas ferramentas | HTML · JavaScript · GitHub Pages |
| 05 | 💾 [**Backup & Restore Firebird**](https://github.com/OVinicius1995/Backup-Restore) | Backup e restore de bancos Firebird em um único script, sem instalar nada | Batch · Firebird |
| 06 | 🛡️ [**Anti-vírus de pendrive**](https://github.com/OVinicius1995/Anti_virus) | Meu primeiro programa em C#: nasceu no suporte, para que qualquer pessoa recuperasse os arquivos de um pendrive infectado | C# · .NET |

## 🚀 Trajetória

<p align="center">
  <img src="assets/trajetoria.svg" alt="Trajetória: 1. Suporte técnico, aos 16 anos, como TI de uma faculdade; 2. QA; 3. Desenvolvimento Delphi; 4. Agentes de IA, hoje" width="100%" />
</p>

## 🧠 Tecnologias

- **Linguagens:** Delphi (Object Pascal), C#, SQL, PowerShell, JavaScript, Java
- **Delphi:** Spring4D (ORM, injeção de dependência), DUnitX, arquitetura em camadas
- **Banco de dados:** Firebird, MySQL
- **.NET:** WPF, Windows Forms, FFmpeg
- **IA aplicada:** Claude Code (subagentes, skills, hooks), MCP
- **Qualidade e ferramentas:** testes e evidências, TestComplete, Jira, Git, GitHub Actions, Docker

## 🐍 Contribuições

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OVinicius1995/OVinicius1995/output/github-contribution-grid-snake-dark.svg" />
    <img alt="Animação da snake percorrendo o gráfico de contribuições" src="https://raw.githubusercontent.com/OVinicius1995/OVinicius1995/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

<details>
<summary><strong>In English</strong></summary>

I'm a Delphi developer working on a large legacy ERP (Delphi XE2, Spring4D, Firebird). I started in tech support, moved to QA and then to development, so I tend to ask how something can go wrong before asking how to build it. Today I build AI agent workflows with Claude Code that keep a human approval at every step and block what must never go wrong, and I write small Windows tools for test evidence. Featured project: [orquestrador-agentes-delphi](https://github.com/OVinicius1995/orquestrador-agentes-delphi).

</details>

<p align="center">
  <i>"Winning isn't for everyone!"</i><br />
  <sub>Às vezes, a mudança é o que falta para a gente alcançar o que sempre quis.</sub>
</p>
