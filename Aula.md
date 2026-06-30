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


---

### Aula 2: Hardware, Software E Sistema Operacional

#### Objetivo Da Aula

Entender a diferenca entre **hardware**, **software** e **sistema operacional**, e como essas tres partes trabalham juntas para fazer um computador funcionar.

### 1. Visao Geral

Todo computador funciona combinando duas partes principais:

```text
Hardware + Software
```

Mas existe uma terceira parte muito importante no meio:

```text
Sistema Operacional
```

De forma simples:

```text
Hardware = parte fisica
Software = parte logica
Sistema operacional = gerenciador entre usuario, programas e hardware
```

Exemplo:

Quando voce abre o Chrome:

```text
Voce clica no icone
O sistema operacional entende o pedido
O Chrome comeca a rodar
A CPU executa instrucoes
A RAM guarda dados temporarios
O SSD/HD le arquivos necessarios
A placa de rede acessa a internet
O monitor mostra a pagina
```

Ou seja, ate uma acao simples depende de varias partes trabalhando juntas.

### 2. Hardware

#### 2.1 O Que E Hardware?

**Hardware** e toda parte fisica de um dispositivo.

E tudo aquilo que voce consegue tocar.

Exemplos:

- processador
- memoria RAM
- SSD
- HD
- placa-mae
- placa de video
- fonte
- teclado
- mouse
- monitor
- roteador
- celular
- impressora

Resumo:

```text
Hardware = parte fisica da tecnologia
```

#### 2.2 Exemplos De Hardware E Suas Funcoes

##### CPU

A CPU e o processador.

Ela executa instrucoes dos programas.

Exemplo:

```text
somar valores
comparar dados
executar comandos
processar regras de um sistema
```

##### RAM

A RAM guarda dados temporarios enquanto os programas estao rodando.

Exemplo:

```text
abas abertas do navegador
variaveis de um programa
dados carregados de um jogo
arquivos temporarios de um editor
```

##### SSD/HD

O SSD ou HD guarda dados permanentes.

Exemplo:

```text
Windows instalado
projetos salvos
fotos
videos
banco de dados
programas instalados
```

##### Placa De Video

A placa de video processa imagens e graficos.

E muito usada em:

```text
jogos
edicao de video
modelagem 3D
inteligencia artificial
interfaces graficas
```

##### Placa De Rede

A placa de rede permite conexao com redes.

Exemplo:

```text
Wi-Fi
cabo Ethernet
internet
rede local
```

### 3. Software

#### 3.1 O Que E Software?

**Software** e a parte logica.

Sao programas, sistemas, aplicativos e instrucoes que dizem ao hardware o que fazer.

Exemplos:

```text
Windows
Linux
Google Chrome
VS Code
Node.js
MySQL
PostgreSQL
Spotify
Discord
jogos
aplicativos mobile
sistemas web
```

Resumo:

```text
Software = conjunto de instrucoes executadas pelo computador
```

#### 3.2 Tipos De Software

##### Software De Sistema

Sao softwares que ajudam o computador a funcionar.

Exemplos:

```text
Windows
Linux
macOS
drivers
utilitarios do sistema
```

##### Software Aplicativo

Sao programas usados pelo usuario final.

Exemplos:

```text
Google Chrome
Word
Excel
Spotify
Discord
VS Code
jogos
```

##### Software De Desenvolvimento

Sao ferramentas usadas para criar outros softwares.

Exemplos:

```text
VS Code
Node.js
Python
Git
Docker
compiladores
interpretadores
bancos de dados
```

### 4. Sistema Operacional

#### 4.1 O Que E Sistema Operacional?

O **sistema operacional** e um software especial que gerencia o computador.

Ele faz a ponte entre:

```text
Usuario
Programas
Hardware
```

Exemplos:

```text
Windows
Linux
macOS
Android
iOS
```

Resumo:

```text
Sistema operacional = software principal que controla os recursos da maquina
```

#### 4.2 O Que O Sistema Operacional Gerencia?

O sistema operacional gerencia:

```text
CPU
RAM
SSD/HD
arquivos
pastas
permissoes
processos
rede
teclado
mouse
monitor
impressora
audio
seguranca
```

Exemplo:

Quando voce abre dois programas ao mesmo tempo:

```text
Chrome
VS Code
```

O sistema operacional precisa decidir:

```text
quanto de RAM cada um usa
quais processos estao ativos
qual programa aparece na tela
qual programa recebe o teclado
quais arquivos podem ser acessados
como dividir o uso da CPU
```

### 5. Driver

#### 5.1 O Que E Driver?

**Driver** e um software que permite o sistema operacional conversar com um hardware especifico.

Exemplo:

Voce conecta uma impressora.

O sistema operacional precisa saber:

```text
como mandar dados para ela
como reconhecer o modelo
como configurar impressao
como receber status de erro
```

Quem ajuda nisso e o driver.

Resumo:

```text
Driver = tradutor entre sistema operacional e hardware
```

#### 5.2 Exemplos De Drivers

```text
driver da placa de video
driver da impressora
driver do mouse
driver do teclado
driver da placa de rede
driver de audio
driver do controle USB
```

#### 5.3 Exemplo Pratico

Se o driver da placa de video estiver errado:

```text
jogos podem travar
a resolucao pode ficar errada
o desempenho pode cair
programas graficos podem nao abrir
```

Se o driver da placa de rede estiver faltando:

```text
o computador pode nao conectar na internet
o Wi-Fi pode nao aparecer
a rede cabeada pode nao funcionar
```

### 6. Firmware

#### 6.1 O Que E Firmware?

**Firmware** e um software gravado dentro de um hardware.

Ele fica mais proximo da parte fisica do dispositivo.

Exemplos:

```text
BIOS/UEFI da placa-mae
firmware de roteador
firmware de SSD
firmware de teclado
firmware de controle
```

Resumo:

```text
Firmware = software interno de um hardware
```

#### 6.2 Exemplo Com BIOS/UEFI

Quando voce liga o computador, antes do Windows abrir, existe uma etapa inicial.

A BIOS/UEFI ajuda a verificar coisas como:

```text
processador
memoria RAM
discos
teclado
ordem de boot
```

Depois disso, ela chama o sistema operacional para iniciar.

Fluxo simplificado:

```text
Liga o PC
BIOS/UEFI inicia
Hardware basico e verificado
Sistema operacional e carregado
Windows/Linux/macOS abre
```

### 7. Exemplo Pratico: Abrindo Um Jogo

Quando voce abre um jogo:

```text
1. O jogo esta salvo no SSD/HD
2. Voce clica para abrir
3. O sistema operacional recebe o pedido
4. O sistema operacional cria um processo
5. Partes do jogo vao para a RAM
6. A CPU executa instrucoes
7. A placa de video processa os graficos
8. O driver da placa de video permite a comunicacao correta
9. O audio usa placa de som ou dispositivo de audio
10. O monitor mostra a imagem
11. O teclado/mouse enviam comandos
```

Perceba que um jogo nao e so "abrir um programa". Ele envolve hardware, software, sistema operacional, drivers e firmware.

### 8. Exemplo Pratico: Rodando Um Projeto

Quando voce roda:

```text
npm run dev
```

Temos:

```text
Hardware:
CPU, RAM, SSD, placa de rede

Software:
Node.js, npm, codigo do projeto, navegador

Sistema operacional:
Windows, Linux ou macOS gerenciando tudo
```

Fluxo:

```text
1. Voce digita npm run dev
2. O terminal envia o comando ao sistema operacional
3. O sistema operacional inicia um processo do Node.js
4. O Node le arquivos do projeto no SSD
5. A RAM guarda dados temporarios
6. A CPU executa o codigo
7. O servidor local abre uma porta
8. O navegador acessa localhost
9. O sistema responde com a aplicacao
```

### 9. Diferencas Importantes

#### Hardware X Software

```text
Hardware = fisico
Software = logico
```

Exemplo:

```text
Teclado = hardware
Driver do teclado = software
```

#### Software X Sistema Operacional

```text
Software = qualquer programa ou sistema
Sistema operacional = software principal que gerencia a maquina
```

Exemplo:

```text
Chrome = software aplicativo
Windows = sistema operacional
```

#### Driver X Firmware

```text
Driver = software instalado no sistema para controlar hardware
Firmware = software interno gravado no proprio hardware
```

Exemplo:

```text
Driver da impressora = instalado no Windows
Firmware da impressora = interno da impressora
```

### 10. Resumo Geral Da Aula

```text
Hardware = parte fisica
Software = programas e instrucoes
Sistema operacional = gerencia recursos do computador
Driver = permite o sistema operacional usar um hardware
Firmware = software interno gravado no hardware
```

Frase principal:

```text
O hardware executa, o software orienta, e o sistema operacional organiza a comunicacao entre tudo.
```
