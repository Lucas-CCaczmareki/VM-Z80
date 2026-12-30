# VM-Z80

Máquina virtual em C++17 que emula parte do processador Z80, com processador de macros, montador, ligador e uma interface gráfica em Qt para escrever, montar e rodar programas em assembly.

Trabalho em grupo da disciplina de Programação de Sistemas da UFPel, ministrada pelo professor Anderson Ferrugem.

![Interface depois de rodar um programa de dois módulos, com os registradores e as flags](docs/registradores.png)

## O que ele faz
O caminho do código até a execução:

```
.asm -> processador de macros -> montador (2 passagens) -> .bin e .o -> ligador -> carregador -> CPU
```

- **Processador de macros:** expande `.macro` / `.endm` com parâmetros.
- **Montador:** duas passagens, com labels, `EQU`, `ORG` e `DS`. Gera o binário e o arquivo objeto.
- **Ligador:** junta módulos separados com `MODULE`, `PUBLIC` e `EXTERN`, resolvendo os símbolos externos.
- **Carregador:** põe o `.bin` ou o `.o` na memória e corrige os endereços.
- **CPU:** 64 KB de memória, registradores, flags e pilha, com um subconjunto das instruções do Z80.
- **Interface:** arquivos do projeto, editor com abas, console com comandos, execução passo a passo, registradores, flags e memória em hexadecimal, com a posição do `PC` destacada.

![Área de memória em hexadecimal, com a posição do PC destacada](docs/memoria.png)

## Como rodar
Precisa de CMake 3.16 ou mais novo, um compilador com C++17 e Qt 6 (Widgets).

```sh
cmake -S ui -B ui/build/release
cmake --build ui/build/release
./ui/build/release/ui
```

Mantenha a pasta de build em `ui/build/<nome>`: a interface procura a pasta `workspace/` a partir dela.

### No Windows, pelo Qt Creator
1. Baixe o [Qt Online Installer](https://www.qt.io/download-open-source).
2. Na instalação, selecione o kit do Qt 6 (com os componentes do Qt Widgets), o compilador MinGW 64-bit e o CMake.
3. No Qt Creator, vá em **File -> Open File or Project** e selecione o `CMakeLists.txt` da pasta `ui`.
4. Rode o projeto por lá.

## Exemplo
O `workspace/` já vem com programas prontos. No console da interface:

```
assemble 4_build_main.asm 4_build_lib.asm
link 4_build_main.asm.o 4_build_lib.asm.o -o programa.o
run programa.o
```

O programa soma 8 + 2 e depois subtrai 2, usando funções que estão em outro módulo. No fim, `C` guarda 10 e `A` volta para 8.

Para acompanhar cada instrução, use `load programa.o` e depois `step`. O comando `help` lista todos os outros.

## Testes
```sh
make test-loader
make test-object-loader
make test-linker-gts
make test-linker-extref
make test-assembler-modular
```

## Limitações conhecidas
O `build`, que deveria montar e ligar de uma vez, ainda não gera um programa válido. Use `assemble` e depois `link`, como no exemplo.

## Estrutura
```
src/        CPU, memória, montador, ligador, carregador e processador de macros
ui/         Interface em Qt
workspace/  Programas de exemplo, abertos pela interface
tests/      Testes do carregador, do ligador e do montador
```

Mais detalhes: [teoria da VM](./vm.md), [carregador](./loader.md) e [formato do arquivo objeto](./object_file_standard.md).

## Grupo
Lucas Cavallin Caczmareki (interface gráfica), Matheus Persch, João Godinho, Celina Lemos, Inácio Teixeira, Hiago Muniz, Pedro Iskovitz e Augusto Menchaca.
