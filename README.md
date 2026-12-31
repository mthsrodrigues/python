> **Este repositório foi substituído.** O conteúdo definitivo, organizado por atividade, está em
> **<https://github.com/mthsrodrigues/F056>**. Esta cópia fica apenas por causa do histórico e dos
> links já enviados.

# F056 — Atividades práticas

Repositório com as atividades da disciplina **F056 — Tópicos de Física Computacional VI**
(Processamento de Alto Desempenho de Dados Experimentais), IFGW/Unicamp, prof. Marco Dias.

Matheus Rodrigues Santos — RA 213327

## Estrutura

```
atividades/               # tudo o que eu resolvi, uma pasta por atividade
material_da_disciplina/   # material do professor (não é meu): slides, enunciados e exemplos
```

## Atividades

| Nº | Pasta | Tema | Ferramentas |
|----|-------|------|-------------|
| 01 | [`01_relatorio_git_make_latex`](atividades/01_relatorio_git_make_latex) | Relatório curto em LaTeX sobre Git, Make e LaTeX, com BibTeX e Makefile | LaTeX, BibTeX, Make |
| 02 | [`02_cpp_make_jobs_luminosidade`](atividades/02_cpp_make_jobs_luminosidade) | Programa C++ com Makefile e jobs paralelos em Bash e Python; luminosidade integrada lida do `brilcalc.log` com expressões regulares | C++, Make, Bash, Python |
| 03 | [`03_classes_cpp`](atividades/03_classes_cpp) | Classes C++ para objetos físicos: MET (`SimpleMET`) e traços reconstruídos (`Track`, `SimTrack`) | C++ |
| 04 | [`04_root_ttree_ajuste`](atividades/04_root_ttree_ajuste) | ROOT: 1000 números gaussianos numa `TTree`, histograma e ajuste gaussiano | ROOT (macros C++) |
| 05 | [`05_cpp_root_python`](atividades/05_cpp_root_python) | A mesma geração e ajuste da atividade 04, em C++ compilado e em PyROOT | C++, ROOT, Python |
| 06 | [`06_pythia_higgs`](atividades/06_pythia_higgs) | Colisões pp a 13 TeV com PYTHIA 8: sinal H→bb e fundos (QCD bb, Z→bb, tt̄), massa invariante bb | PYTHIA 8, ROOT |
| 07 | [`07_ttbar_secao_de_choque`](atividades/07_ttbar_secao_de_choque) | Seção de choque de produção de tt̄ com Pythia8 e com MadGraph5_aMC@NLO | Pythia8, MadGraph |
| 08 | [`08_estatistica_introdutoria`](atividades/08_estatistica_introdutoria) | Estimação de parâmetros com tempos de decaimento (`decay.txt`): histograma, exponencial, verossimilhança, TCL | Python (NumPy, SciPy, Matplotlib) |
| 09 | [`09_montecarlo_minuit`](atividades/09_montecarlo_minuit) | Método de aceitação-rejeição e ajuste de curvas com Minuit (espectro de massa do Higgs) | Python (iminuit) |
| 10 | [`10_geant4_calorimetro`](atividades/10_geant4_calorimetro) | Simulação de um calorímetro de amostragem com Geant4 (exemplo B4a): elétrons, prótons e partículas α de 10 GeV | Geant4, Python |

Cada pasta de atividade tem o seu próprio `README.md` ou `Makefile` com as instruções de uso.
Os enunciados das atividades 01 a 05 estão em
[`material_da_disciplina/enunciados`](material_da_disciplina/enunciados). Os das atividades seguintes
estão no repositório do professor.

## Requisitos

Depende da atividade. No conjunto: `g++` e `make`; Python 3 com NumPy, SciPy, Matplotlib e iminuit;
ROOT (incluindo PyROOT); PYTHIA 8; MadGraph5_aMC@NLO; Geant4 11.5; e uma instalação LaTeX para
os relatórios.

## Material da disciplina

[`material_da_disciplina`](material_da_disciplina) guarda o conteúdo publicado pelo professor, sem
alterações: `notas_de_aula/` (slides), `enunciados/` (listas de atividades) e `exemplos/`
(códigos de exemplo em C++, Python e ROOT).
