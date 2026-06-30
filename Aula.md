# Estudo Teoria TI

## Modulo 1: Fundamentos De Computacao

### Aula 1: Como Um Programa E Executado Pelo Computador

#### Objetivo Da Aula

Entender o que acontece por tras quando voce abre um programa, executa um comando no terminal ou roda um projeto, como:

```text
npm run dev
```

#### Topicos Da Aula

### 1. Programa

Um **programa** e um arquivo ou conjunto de arquivos salvos no computador.

Exemplos:

- Google Chrome instalado
- VS Code instalado
- Um projeto Node.js salvo numa pasta
- Um arquivo `.exe`
- Um script `.py`
- Um app mobile instalado

Resumo:

```text
Programa = codigo ou aplicacao parada, salva no armazenamento.
```

### 2. Processo

Um **processo** e um programa em execucao.

Quando voce abre o Chrome, ele deixa de ser apenas um programa salvo e passa a rodar como processo.

Exemplo:

```text
Chrome instalado no SSD = programa
Chrome aberto rodando = processo
```

Resumo:

```text
Processo = programa vivo, rodando na maquina.
```

### 3. CPU

A **CPU** e o componente que executa instrucoes.

Ela faz operacoes como:

- somar valores
- comparar informacoes
- mover dados
- executar comandos
- coordenar calculos
- seguir instrucoes do programa

Resumo:

```text
CPU = executa as instrucoes do programa.
```

### 4. Memoria RAM

A **RAM** e a memoria temporaria usada pelos programas enquanto estao rodando.

Ela guarda, durante a execucao:

- variaveis
- dados temporarios
- partes do codigo
- informacoes que o programa precisa acessar rapido

Exemplo:

```js
let usuario = "Lucas";
let idade = 20;
```

Esses valores ficam na memoria enquanto o programa roda.

Resumo:

```text
RAM = espaco rapido e temporario usado durante a execucao.
```

### 5. Armazenamento SSD/HD

O armazenamento guarda dados de forma permanente.

Ele armazena:

- sistema operacional
- programas instalados
- arquivos
- fotos
- videos
- projetos
- bancos de dados

Resumo:

```text
SSD/HD = local onde os dados ficam salvos mesmo apos desligar o computador.
```

### 6. Sistema Operacional

O **sistema operacional** gerencia os recursos do computador.

Exemplos:

- Windows
- Linux
- macOS
- Android
- iOS

Ele controla:

- CPU
- memoria RAM
- arquivos
- permissoes
- rede
- dispositivos
- processos

Resumo:

```text
Sistema operacional = gerente entre hardware, programas e usuario.
```

### 7. Fluxo De Execucao De Um Programa

Quando voce executa um programa, acontece algo parecido com isto:

```text
1. Voce abre um programa ou roda um comando
2. O sistema operacional recebe o pedido
3. Ele localiza o programa no SSD/HD
4. Carrega partes necessarias para a RAM
5. Cria um processo
6. A CPU comeca a executar as instrucoes
7. O programa passa a interagir com arquivos, rede, tela, teclado etc.
```

### 8. Exemplo Pratico: Rodando Um Projeto Web

Quando voce executa:

```text
npm run dev
```

acontece algo assim:

```text
1. O terminal envia o comando para o sistema operacional
2. O sistema operacional inicia um processo do Node.js
3. O Node le os arquivos do projeto no SSD
4. Codigo e dependencias sao carregados na RAM
5. A CPU executa as instrucoes
6. O servidor local comeca a escutar uma porta
7. O navegador acessa essa porta e recebe uma resposta
```

#### Mapa Mental Simples

```text
Execucao de Programa
|
+-- Programa
|   +-- Esta salvo no SSD/HD
|
+-- Sistema Operacional
|   +-- Cria e gerencia o processo
|
+-- RAM
|   +-- Guarda dados temporarios da execucao
|
+-- CPU
|   +-- Executa as instrucoes
|
+-- Processo
    +-- Programa rodando
```
