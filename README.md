# Curso Python para Ecologia da Paisagem · pasta do curso

## Como instalar no Google Drive

1. Coloque a pasta `curso31449` inteira na raiz do seu **Meu Drive** (o caminho precisa ser `MyDrive/curso31449`).  
2. Rode a primeira célula (preparação). Ela conecta o Drive e define `pasta = "/content/drive/MyDrive/curso/"`.

## Notebooks

| Notebook | Quando |
| :---- | :---- |
| `Dia1_fundamentos` | Encontro 1 · Unidades 1 e 2 |
| `Autonoma_U1`, `Autonoma_U2` | Atividades autônomas (1 h cada) |
| `Dia2_repeticao_arquivos` | Encontro 2 · Unidades 3 e 4 |
| `Autonoma_U3` | Atividade autônoma (2 h) |
| `Autonoma_U4` | Exercício de manipulação de dados (2 h, vale 20%) |
| `Dia3_paisagem` | Encontro 3 · Unidade 5 |
| `Dia3_PGD` | Encontro 3 · Unidade 6 (metadados automáticos) |
| `Autonoma_U5` | Atividade autônoma (2 h) |
| `Projeto_final_modelo` | Projeto final da Unidade 6: metadados da **sua** pasta (4 h) |
| `Complementar_paisagem` | Opcional: satélite, NDVI, MapBiomas, métricas da paisagem |

Dados

Todos os dados são **fictícios ou sintéticos**, criados para o curso.

| Arquivo | Usado em |
| :---- | :---- |
| `parcelas.csv` | pandas, agrupamento e gráficos |
| `campo.xlsx`, `campo.csv` | leitura de planilhas e CSV brasileiro (`;` e vírgula decimal) |
| `notas.txt` | leitura e escrita de arquivos de texto |
| `aula_bruto.xlsx` | limpeza e padronização (em aula) |
| `parcelas_bruto.xlsx` | exercício de manipulação de dados (U4) |
| `cobertura_municipios.csv` | atividade autônoma da U5 (municípios fictícios) |
| `areas_estudo.gpkg`, `minha_area.gpkg` | GeoPandas (SIRGAS 2000, EPSG:4674) |
| `projeto_exemplo/` | Unidade 6: projeto organizado na estrutura sugerida, com `00_admin/metadados.xlsx` e `fontes.csv` |
| `mapbiomas_1985.tif` … `mapbiomas_2023.tif` | material complementar (uso e cobertura sintético, UTM 23S, 30 m, nodata 0\) |
| `s2.tif` | material complementar (4 bandas B2, B3, B4, B8, 10 m) |
| `kiro_metadados/` | pasta para copiar para a Área de Trabalho e abrir no Kiro (modelo em branco, pedido de exemplo, estrutura de pastas) |

Os notebooks gravam resultados (`.xlsx`, `.csv`, `.png`, `.tif`, `log.txt`) nesta mesma pasta.

## Problemas comuns

- `FileNotFoundError`: a pasta não está em `MyDrive/curso` ou o Drive não foi conectado.  
- `ModuleNotFoundError`: a sessão do Colab reiniciou; rode de novo a célula de preparação.  
- `NameError`: uma célula anterior não foi executada; use **Ambiente de execução › Executar anteriores**.