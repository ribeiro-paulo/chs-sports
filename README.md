<p align="center">
  <img src="docs/images/logo.webp" alt="Logo CHS Sports" width="420">
</p>

<h1 align="center">CHS Sports</h1>

<p align="center">
  <strong>Crie, acompanhe e gerencie campeonatos esportivos em um só lugar.</strong><br>
  Plataforma web para organizar campeonatos de basquete, futebol e vôlei, com tabela, próximos jogos e atualizações ao vivo.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white" alt="HTML">
  <img src="https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white" alt="Bootstrap">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
</p>

<p align="center">
  <img src="docs/images/campeonato.webp" alt="Página de um campeonato com tabela e próximos jogos" width="800">
</p>

## Sumário

- [Sobre](#sobre)
- [Telas](#telas)
- [Funcionalidades](#funcionalidades)
- [Como funciona](#como-funciona)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Autores](#autores)

## Sobre

O **CHS Sports** é uma plataforma de eventos esportivos e gerenciamento de campeonatos. Organizadores criam seus campeonatos gratuitamente, definem modalidade, formato, datas e regras, e acompanham a classificação e os próximos jogos. Torcedores seguem os campeonatos de que participam e recebem as atualizações das partidas.

## Telas

<table>
  <tr>
    <td align="center"><img src="docs/images/campeonato.webp" alt="Campeonato com tabela e próximos jogos" width="420"><br><sub>Campeonato: tabela de classificação e próximos jogos</sub></td>
    <td align="center"><img src="docs/images/atualizacoes.webp" alt="Feed de atualizações das partidas" width="420"><br><sub>Atualizações das partidas em tempo quase real</sub></td>
  </tr>
</table>

> As telas acima são do protótipo de interface. Algumas funções exibidas (como apostas e atualizações ao vivo) ainda não estão implementadas no código.

## Funcionalidades

| Recurso | Status | Descrição |
|---|---|---|
| **Criar campeonato** | Implementado | Formulário com nome, modalidade (basquete, futebol ou vôlei), classificação (mata-mata ou campeonato por pontos), datas de início e fim, descrição e upload do regulamento em PDF. |
| **Página do campeonato** | Protótipo | Cabeçalho com seguidores e visualizações, descrição e botão "Seguindo". |
| **Tabela de classificação** | Protótipo | Colunas de pontos, jogos, vitórias, empates, derrotas, saldos e aproveitamento. |
| **Próximos jogos** | Protótipo | Confronto, data, quadra e local da partida. |
| **Atualizações** | Protótipo | Feed com os eventos das partidas e o tempo decorrido. |
| **Busca** | Protótipo | Busca de campeonatos e times na barra superior. |
| **Conta** | Protótipo | Registro, login, perfil, "Meus campeonatos" e "Meus times". |

## Como funciona

```mermaid
flowchart LR
    A[Organizador se registra] --> B[Cria o campeonato]
    B --> C[Define modalidade, formato e datas]
    C --> D[Publica a página do campeonato]
    D --> E[Torcedores seguem]
    E --> F[Acompanham tabela, jogos e atualizações]
```

1. O organizador se registra e cria o campeonato pelo formulário de novo campeonato.
2. Depois de criado, o campeonato ganha uma página com tabela, próximos jogos e atualizações.
3. Os torcedores encontram o campeonato pela busca e seguem para acompanhar as novidades.

## Tecnologias

- **HTML5** e **CSS3** para a estrutura e o visual
- **JavaScript** para a interação
- **Bootstrap** para o layout responsivo
- **Firebase** para autenticação e dados (previsto; ainda não integrado ao código)

## Como executar

O projeto é um site estático, sem etapa de build.

```bash
git clone https://github.com/ribeiro-paulo/chs-sports.git
cd chs-sports
```

Abra o `index.html` no navegador, ou sirva a pasta com um servidor local:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Estrutura do projeto

```
chs-sports/
├── index.html            # Página inicial
├── new-championship.html # Formulário de criação de campeonato
├── style.css             # Estilos
└── imagens/              # Logos, cabeçalho e ícones
```

## Autores

- Gabriel Pepes Moda
- Fábio Lima de Oliveira
- Mirlândio Silva Junior
- Paulo Victor Ribeiro da Silva
