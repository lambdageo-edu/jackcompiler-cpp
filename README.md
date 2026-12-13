# jackcompiler-cpp

Compilador da linguagem Jack para o código da máquina virtual (VM) do nand2tetris, escrito em C++. Lê arquivos `.jack` e gera os `.vm` correspondentes.

Faz parte do material da disciplina de Compiladores da UFMA, que segue o curso [nand2tetris](https://www.nand2tetris.org/) (*The Elements of Computing Systems*, Nisan e Schocken). Corresponde aos projetos 10 e 11 do curso.

## Como compilar e rodar

O repositório não tem Makefile; compile todos os fontes de uma vez:

```bash
g++ -o jackcompiler *.cpp
./jackcompiler <arquivo.jack ou pasta>
```

- Com um arquivo `Main.jack`, gera `Main.vm` ao lado dele.
- Com uma pasta, compila cada `.jack` dela e grava um `.vm` para cada um.

O resultado roda no VM Emulator do nand2tetris (abra a pasta com os `.vm`).

## Estrutura

| Arquivo | Papel |
|---|---|
| `jacktokenizer` / `token` | análise léxica |
| `compilationengine` | análise sintática descendente recursiva e geração de código |
| `symboltable` / `symbol` | tabela de símbolos (escopos de classe e de sub-rotina) |
| `vmwriter` | escrita dos comandos VM |
| `main.cpp` | linha de comando: arquivo ou pasta |

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
