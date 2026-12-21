# Portal da Engenharia de Processos

![JavaScript](https://img.shields.io/badge/JavaScript-16324F?style=flat-square) ![Python](https://img.shields.io/badge/Python-096B66?style=flat-square) ![MapLibre](https://img.shields.io/badge/MapLibre-365B89?style=flat-square) ![XLSX](https://img.shields.io/badge/XLSX-635084?style=flat-square)

**Demonstração:** Portal local com demonstração de MES e registros sintéticos.

[English](README.md) · [GitHub Actions](https://github.com/pedrodenadai29/process-engineering-portal/actions)

## Visão geral

Portal de portfólio que reúne exemplos de sistemas, estrutura de engenharia, responsabilidades, fluxo de processo, uma demonstração de MES e um assistente de consulta local.

## Exemplo ilustrativo

O portal atende tanto quem quer conhecer as responsabilidades da engenharia quanto quem precisa explorar um fluxo industrial com dados de exemplo.

| Situação | Como interpretar |
| --- | --- |
| Conhecer uma atividade | Consulte a estrutura da área e acompanhe o fluxo conceitual do processo. |
| Investigar estoque por unidade | Selecione uma unidade fictícia no MES e compare o mapa com a exportação filtrada. |

## Demonstração visual

![Prévia de Portal da Engenharia de Processos](https://raw.githubusercontent.com/pedrodenadai29/pedrodenadai29/f6f7206f326c75eed7453d5fefc416accbfad204/docs/previews/portal-engenharia.jpg)

## Como explorar a engenharia de processos?

1. Consulte o diretório para identificar o objetivo de cada projeto e a área responsável. Use o fluxo conceitual do SAP para entender a sequência das atividades.
2. No MES de demonstração, selecione uma unidade, explore os dados de estoque e compare os resultados filtrados no mapa e na planilha exportada.
3. O assistente local serve de apoio à consulta. As unidades e os dados do MES são fictícios e permitem explorar o portal sem acesso corporativo.

## Fluxo de trabalho

```mermaid
flowchart TD
    A["Portal"] --> B["Projetos"]
    A --> C["Fluxos"]
    A --> D["MES simulado"]
    D --> E["Mapa"]
    D --> F["Exportação"]
```

**Para explorar o código** · [index.html](index.html)

## Módulos

- Catálogo de projetos públicos com links para seus repositórios.
- Estrutura organizacional genérica, sem nomes ou contatos de colaboradores.
- Responsabilidades e etapas de processo em nível conceitual.
- Fluxo SAP de alto nível, sem transações ou regras corporativas específicas.
- MES demonstrativo com três cidades, três unidades e registros inteiramente sintéticos.
- Assistente local de consulta; materiais e vídeos corporativos não são distribuídos nesta versão.

## Tecnologias

HTML5, CSS3, JavaScript e servidor HTTP local em Python. O MES utiliza MapLibre GL, Leaflet e exportação XLSX. As bibliotecas locais permanecem acompanhadas de suas licenças.

## Execução local

Requer Python 3. Execute na raiz:

```bash
python portal_server.py --bind 127.0.0.1 --port 8000 --open-browser
```

Ou execute `iniciar-portal-local.bat` no Windows. O servidor é limitado a `127.0.0.1`.

## Configuração

O servidor utiliza `portal.config.json` quando presente. Na ausência desse arquivo, utiliza `portal.config.example.json`, que não contém destinos internos. Configurações locais não devem ser versionadas.

## Dados, segurança e privacidade

O inventário MES, as cidades, as unidades, os setores e os registros desta versão são sintéticos. Não estão incluídos dataset operacional, planilhas de produção, nomes de colaboradores, organograma real, vídeos de treinamento, documentos internos, endereços de rede, logs, backups ou credenciais. O servidor estático bloqueia arquivos ocultos, diretórios de backup, configurações locais e extensões usuais de segredos, bancos e logs. Esse filtro é uma proteção complementar, não uma autenticação nem uma garantia de isolamento de todos os dados locais. Não exponha o servidor de desenvolvimento à rede.

## Estrutura principal

- `index.html`, `script.js`, `style.css`: portal e interface.
- `portal_server.py`: servidor HTTP local e verificações opcionais.
- `mes/`: demonstração de inventário, mapa, filtros e exportação.
- `assistente/`: recuperação e consulta local.
- `docs/DATA_AND_ASSETS.md`: política de dados e recursos públicos.
- `PROJECT_CONTEXT.md`, `CHANGELOG.md` e `BASELINE_MANIFEST.md`: documentação pública.
