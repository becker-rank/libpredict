
## Teste 1 — Compilação geral

Data: 2026-06-10

Objetivo:
Compilar o projeto libpredict com CMake/Ninja no MSYS2 UCRT64.

Comando usado:
cmake --build build

Resultado:
Falhou durante a compilação dos testes C++.

Erro principal:
tests/testcase_reader.cpp usa std::ptr_fun e std::not1, que estão depreciados em versões recentes do C++.
Como o projeto compila com -Werror, esses avisos são tratados como erros.

Observação:
O problema apareceu nos testes, não necessariamente na biblioteca principal.

Próximo passo:
Tentar compilar apenas a biblioteca/exemplos ou reconfigurar o build sem testes ou sem -Werror.
