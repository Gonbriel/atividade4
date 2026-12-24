# 🏥 Segurança do Paciente na Pandemia de COVID-19

![Quarto](https://img.shields.io/badge/Quarto-revealjs-75AADB)
![Inferência](https://img.shields.io/badge/tema-Infer%C3%AAncia%20Estat%C3%ADstica-blue)

Apresentação em slides feita com **Quarto** que lê, pela ótica da **Inferência Estatística**, o artigo:

> Gama BP, Ferreira de Mello ALS, Costa DG, Bohomol E. **Avaliação da segurança do paciente sob sua perspectiva na pandemia de COVID-19.** *Rev Gaúcha Enferm.* 2025;46:e20240068.

## 🎯 Sobre o estudo apresentado

- **Objetivo:** avaliar, na visão do próprio paciente, a segurança do cuidado recebido durante a internação por COVID-19 em um hospital universitário de São Paulo (HU-UNIFESP).
- **Delineamento:** estudo transversal, com coleta por telefone usando o questionário *Patient Measure of Safety* (PMOS), escala de 1 a 5.
- **Amostra:** 1.139 pacientes elegíveis, 512 contatados, 136 participantes e **129 na análise final**.

## 📐 Ferramentas estatísticas discutidas

- **Teste t para duas amostras independentes**, para comparar o escore médio do PMOS entre dois grupos.
- **ANOVA**, para comparar grupos como escolaridade e tabagismo.
- **Correlação de Pearson**, entre o escore e variáveis contínuas como idade e tempo de internação.
- **Teste de Shapiro-Wilk**, para checar a normalidade antes do teste t.
- Nível de significância de 5% ($p \le 0{,}05$).

## 📌 Principais resultados

- Escore médio geral do PMOS de **3,8** (DP 0,4): avaliação globalmente favorável.
- Melhor domínio: **comunicação e trabalho em equipe** (4,1). Pior domínio: **equipamento** (3,0).
- Nenhuma variável sociodemográfica mudou a percepção de segurança.
- Pacientes com **tosse**, **náuseas e vômito** ou **diarreia** relataram percepção de segurança menor ($p \le 0{,}05$).

## 📁 Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.qmd` | Código-fonte dos slides |
| `index.html` | Apresentação renderizada, com os recursos embutidos |
| `estilo.css` | Estilo personalizado dos slides |

## 🚀 Como ver ou renderizar

- **Ver:** abra `index.html` no navegador.
- **Renderizar:** com o [Quarto](https://quarto.org/docs/get-started/) instalado, rode `quarto render index.qmd`. A imagem de fundo `paciente_feliz.jpg` precisa estar na pasta (ela já vem embutida no `index.html`, mas não está no repositório).

## 👥 Autores

- **Gabriel Gonçalves** · [GitHub](https://github.com/Gonbriel)
- **Olga Grichtchouk** · [GitHub](https://github.com/Olgagg93)
