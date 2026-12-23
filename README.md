# Portal de Aviação

Aplicação web em Flask com informações de aeroportos, condições meteorológicas e tráfego aéreo, com foco na região do Rio de Janeiro.

## Funcionalidades

- Página inicial com aeroportos do estado do Rio de Janeiro.
- Busca de aeroportos por código ICAO, código IATA ou nome.
- Página de detalhes de aeroporto, com pistas, frequências e informações disponíveis.
- Consulta e apresentação de METAR e TAF, incluindo decodificação e resumo das condições.
- Mapa e consulta de tráfego aéreo.
- Estatísticas de aeronaves na região.
- Enriquecimento de dados de aeronaves com informações como matrícula, tipo e modelo, quando disponíveis nas fontes.

## Tecnologias e fontes de dados

- **Flask** para a aplicação web.
- **Requests** para chamadas HTTP a serviços externos.
- **Gunicorn** para executar a aplicação.
- **OpenSky Network** como fonte principal de estados de voo.
- **ADS-B.lol** e **ADS-B.fi** como fontes complementares de tráfego e informações de voos.
- **Aviation Weather Center** para dados METAR e TAF.
- **OurAirports** para dados de aeroportos, pistas e frequências.

A disponibilidade e a quantidade de dados podem variar conforme as fontes externas e seus limites de acesso.

## Requisitos

- Python 3.
- As dependências listadas em `requirements.txt`.

## Instalação e execução

1. Obtenha uma cópia do repositório.
2. Crie e ative um ambiente virtual Python.
3. Instale as dependências listadas em `requirements.txt`.
4. Inicie a aplicação com Gunicorn, apontando para `app:app`.

No servidor atual, o Gunicorn é executado como serviço do systemd, com o diretório de trabalho em `/opt/sites/aviacao` e escutando em `127.0.0.1:7860`. O Nginx encaminha as solicitações para a aplicação.

## Credenciais opcionais do OpenSky

A aplicação funciona sem credenciais do OpenSky, mas pode usar autenticação OAuth2 quando as seguintes variáveis de ambiente estão configuradas:

- `OPENSKY_CLIENT_ID`
- `OPENSKY_CLIENT_SECRET`

Configure esses valores no ambiente do serviço que executa a aplicação. Não os grave neste README, no código-fonte ou em arquivos enviados ao GitHub. Sem as credenciais, a aplicação tenta consultar o OpenSky sem autenticação e pode continuar usando as fontes ADS-B complementares.

## Principais páginas e rotas

- `/` — página inicial.
- `/busca?q=...` — busca de aeroportos.
- `/aeroporto/<ident>` — detalhes de um aeroporto.
- `/mapa` — mapa de tráfego.
- `/voo` — página de consulta de voos.
- `/api/avioes` — rota de compatibilidade para dados de aeronaves.
- `/api/trafego` — dados de tráfego; aceita parâmetros de latitude, longitude e raio.
- `/api/estatisticas` — estatísticas de tráfego da região configurada.

## Estrutura do projeto

- `app.py` — aplicação Flask e rotas.
- `services/` — integração com aeroportos, METAR/TAF, OpenSky e fontes ADS-B.
- `data/` — arquivos CSV de aeroportos, pistas e frequências.
- `templates/` — páginas HTML renderizadas pelo Flask.
- `static/` — arquivos estáticos, incluindo CSS e JavaScript.
- `requirements.txt` — dependências Python.

## Observação sobre dados locais

Os arquivos CSV em `data/` são usados pela aplicação para consultar aeroportos, pistas e frequências. Se os arquivos não estiverem presentes, o módulo de aeroportos tenta baixá-los do OurAirports.
