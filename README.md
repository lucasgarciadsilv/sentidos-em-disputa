# Sentidos em Disputa

**Site:** https://lucasgarciadsilv.github.io/sentidos-em-disputa/

Análise do discurso das campanhas de Lula e de Flávio Bolsonaro na eleição presidencial de 2026, com base na teoria do discurso de Ernesto Laclau e Chantal Mouffe. A codificação dos trechos foi feita com apoio de um modelo de linguagem (LLM), seguindo regras explícitas derivadas da metodologia desenvolvida na tese de doutorado do autor.

## Pergunta

Como cada campanha construiu, com palavras, a sua identidade política? Quais sentidos ela juntou numa mesma cadeia, qual deles organizou o discurso (o ponto nodal) e contra quem ela se definiu (o antagonista)? E como as mesmas palavras, como "mudança", "soberania" e "povo", ganharam sentidos diferentes em cada lado?

## Corpus

De 7/8 a 23/10/2026:

- planos de governo registrados no TSE;
- pronunciamentos de lançamento de campanha;
- sabatinas da TV Globo (1º e 2º turnos);
- debate da TV Globo do 2º turno;
- programas do Horário Gratuito de Propaganda Eleitoral (HGPE) do 1º e do 2º turnos.

No total, 779 trechos de Lula e 763 de Flávio Bolsonaro, além das reprises, que são contadas à parte.

## Método

1. **Segmentação:** cada documento é dividido em trechos, com a identificação de quem fala (candidato, narração, depoimentos, jingles, aliados etc.).
2. **Detecção de reprises:** o material repetido é identificado para não inflar os resultados.
3. **Codificação:** o modelo de linguagem codifica cada trecho com um livro de códigos próprio de cada campanha. Os códigos marcam os sentidos presentes, as equivalências, o objetivo a que os demais sentidos servem, o que é apresentado como ameaçado e os antagonistas.
4. **Validação automática:** um programa confere a consistência interna da codificação.
5. **Revisão do pesquisador:** o autor define as regras, revisa a codificação, decide a criação, a fusão e a separação de códigos e responde pela interpretação.
6. **Indicadores:** um índice composto identifica o ponto nodal de cada recorte. Antes de ser adotado, o índice foi testado contra a leitura qualitativa. As palavras distintivas de cada campanha são calculadas pela razão de chances logarítmica com priori informativa (Monroe, Colaresi e Quinn, 2008).

A descrição completa está na página **Metodologia** do site.

## Divisão do trabalho

- **Autor:** referencial teórico, operacionalização das categorias (cadeia de equivalências, ponto nodal, antagonismo, significantes flutuantes), livros de códigos, regras de codificação, decisões teóricas e interpretação.
- **Modelo de linguagem (Claude, da Anthropic):** aplicação das regras de codificação aos trechos e apoio na construção da interface do site.

## Limites

- A codificação automática foi revista pelo pesquisador, mas ainda não passou por um teste formal de confiabilidade entre codificadores.
- Só o texto é analisado. Imagem, edição e música ficam de fora.
- Erros de transcrição passam para a análise.

## Fontes

Transcrições do Grupo de Pesquisa Ideologia e Análise de Discurso (IdAD/UFPel). Sabatinas do 1º turno e debate: Poder360. Sabatinas do 2º turno: transcrição automática revisada pelo autor. Fotos dos candidatos: candidaturas registradas no TSE (DivulgaCandContas).

## Estrutura do repositório

```
index.html                     página do site
dados/presidente-2026-1t.json  trechos codificados, indicadores e metadados dos documentos
dados/textos.json              textos editoriais do site (leituras, achados, metodologia)
```

Para editar um texto do site, altere `dados/textos.json`.

## Autor

**Lucas Garcia da Silva**, doutor em Ciência Política (UFPel).
[LinkedIn](https://www.linkedin.com/in/lucas-garcia-dasilva-cienciapolitica/) · lucasgarciads@gmail.com

## Referências

- LACLAU, Ernesto. *A razão populista*. São Paulo: Três Estrelas, 2013.
- LACLAU, Ernesto. *Emancipação e diferença*. Rio de Janeiro: EdUERJ, 2011.
- LACLAU, Ernesto; MOUFFE, Chantal. *Hegemonia e estratégia socialista*. São Paulo: Intermeios, 2015.
- MONROE, Burt L.; COLARESI, Michael P.; QUINN, Kevin M. Fightin' words: lexical feature selection and evaluation for identifying the content of political conflict. *Political Analysis*, v. 16, n. 4, 2008.
