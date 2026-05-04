# Contador Interativo

## O que é

Este projeto é uma aplicação simples desenvolvida em Flutter para demonstrar conceitos básicos de interface gráfica, gerenciamento de estado e interação do usuário.

## O que faz

A aplicação exibe um contador numérico na tela e dois botões de controle:

- **+** incrementa o valor do contador
- **-** decrementa o valor do contador

O contador não permite valores negativos — quando chega em `0`, novas tentativas de decremento são ignoradas.

## Como rodar

### Pré-requisitos

- Flutter instalado
- Navegador (para web) ou emulador/dispositivo Android

### Instalação

Clone o repositório e entre na pasta do projeto:

```bash
git clone <url-do-repositorio>
cd nome-do-projeto
```

Instale as dependências:

```bash
flutter pub get
```

Executar no navegador
```bash
flutter run -d chrome
```

Executar no Android
```bash
flutter run
```