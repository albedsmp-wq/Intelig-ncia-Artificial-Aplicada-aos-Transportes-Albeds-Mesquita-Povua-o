Como usar este documento
Cada seção traz um arquivo completo, identificado pelo seu caminho dentro do repositório. Para reconstruir o projeto:
•	Crie cada arquivo com exatamente o mesmo nome e na mesma pasta indicada no título da seção.
•	Copie o conteúdo do bloco cinza inteiro. Em Python a indentação (espaços no início da linha) faz parte do código: cole em um editor de código (VS Code, PyCharm) e não em um editor de texto que altere espaços.
•	Use codificação UTF-8 ao salvar (o código contém acentos e símbolos como σ, ε e δ).
•	Os arquivos de exemplo (pasta exemplos/) são planilhas sintéticas e não aparecem aqui: são gerados pelo comando python tests/gerar_exemplos.py.

analise_dp/
├── README.md                 instruções gerais
├── pyproject.toml            pacote e dependências
├── requirements.txt          dependências (pip)
├── .gitignore
├── config/                   configurações do laboratório (JSON)
│   ├── layout_triaxial_dp.json        significado das 17 colunas do equipamento
│   ├── nomenclatura_laboratorio.json  leitura dos nomes dos corpos de prova
│   ├── criterios_classificacao.json   critério de deformação excessiva
│   └── protocolo_dnit_179_2018.json   parâmetros do método (não confirmados)
├── docs/ARQUITETURA.md       arquitetura, lógica e fórmulas
├── src/analise_dp/
│   ├── pipeline.py           fluxo completo para um lote de arquivos
│   ├── nucleo/               modelos de dados compartilhados
│   ├── importacao/           Etapa 1 – leitura dos arquivos Excel
│   ├── variaveis/            Etapa 2 – identificação das variáveis
│   ├── validacao/            Etapa 3 – validação das séries
│   ├── indicadores/          Etapa 4 – indicadores e modelos
│   ├── estatistica/          Etapa 5 – análise estatística
│   ├── classificacao/        Etapa 6 – classificação por critérios
│   ├── aprendizado/          Etapa 7 – aprendizado de máquina (planejada)
│   ├── visualizacao/         gráficos
│   ├── interface/            Etapa 8 – interface Streamlit
│   └── relatorio/            Etapa 9 – relatório PDF + Excel
└── tests/                    testes automatizados (pytest)
