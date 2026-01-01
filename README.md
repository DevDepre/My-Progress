# Descrição do Projeto

Este projeto tem como objetivo criar um **daemon local de rastreamento de tempo por aplicação**, rodando em background no **Linux com KDE Plasma**.

A motivação principal é servir como um **instrumento de disciplina e consistência** ao longo de 2026, registrando de forma objetiva quanto tempo é gasto em ferramentas de estudo e trabalho, sem depender de input manual ou interfaces distrativas.

O foco inicial do projeto é **simples e deliberadamente limitado**: apenas coletar dados confiáveis. Análises, retrospectivas e visualizações ficam para fases futuras.

---

## Escopo Inicial

O sistema deve:

-   Rodar em background como um **serviço do usuário**
-   Detectar **qual janela/aplicação está ativa** no KDE Plasma
-   Medir o tempo contínuo em que cada aplicação permanece em foco
-   Registrar eventos de tempo localmente

Aplicações de interesse inicial:

-   VSCodium
-   Obsidian
-   Notion

Não é objetivo neste momento:

-   Gerar relatórios ou retrospectivas
-   Criar interface gráfica
-   Enviar dados para a nuvem
-   Monitorar teclado, mouse ou processos

---

## Conceito Central

O tempo só é contabilizado quando a **janela da aplicação está em foco**.

Cada troca de foco gera um evento de encerramento do timer atual e o início de um novo timer para a aplicação recém-ativa.

O sistema trabalha com **eventos brutos de tempo**, não com estatísticas agregadas.

---

## Arquitetura Conceitual

O projeto é organizado mentalmente em camadas simples:

1. **Watcher**

    - Escuta eventos do KDE/KWin sobre mudança de janela ativa

2. **State / Timer**

    - Mantém o estado da aplicação atualmente em foco
    - Calcula duração quando ocorre troca de foco

3. **Storage**

    - Persiste eventos de tempo de forma simples
    - Não executa lógica de análise

Essa separação garante que o projeto possa crescer sem refatorações dolorosas.

---

## Tecnologias e Ferramentas

### Linguagem

-   **Rust (stable)**

Escolhida por:

-   Ser adequada para software de sistema
-   Gerar binários leves e eficientes
-   Incentivar arquitetura limpa e robusta
-   Suportar crescimento de longo prazo do projeto

### Ambiente

-   **Linux**
-   **KDE Plasma**
-   Sessão gráfica com suporte a eventos de janela (via KWin)

### Comunicação com o Sistema

-   **DBus**

    -   Utilizado para escutar eventos de mudança de janela ativa no KDE

### Persistência

-   **SQLite**

    -   Banco local
    -   Zero configuração
    -   Ideal para armazenar eventos de tempo brutos

### Execução

-   **systemd --user**

    -   O daemon inicia junto com a sessão do usuário

### Observabilidade

-   Logs em arquivo
-   Níveis básicos (info / error)

---

## Filosofia do Projeto

-   Local-first
-   Sem cloud
-   Sem interface no início
-   Sem frameworks desnecessários
-   Coleta simples antes de qualquer análise

O projeto prioriza **consistência, clareza e evolução gradual**, funcionando como uma base sólida para expansões futuras ao longo do ano.

---

## Estado Atual

Fase inicial de planejamento e definição de stack.

Próximo passo natural:

-   Definir o primeiro milestone técnico (detecção de janela ativa + logs).
