# HTTP - Hyper Text Transfer Protocol
## Hyper Text:
- Documentos escritos em HTML, que tem textos linkados e faz referência a outros formatos de arquivos
- Está na camada de aplicação
- É um protocolo Stateless (toda conexão é como se fosse a primeira)
- Cliente-Servidor: baseado em requisição e resposta. O cliente manda uma requisição a partir de uma URL e seus parâmetros 
- Retorna conteúdos para formar uma página web

***

## O HTTP tem 8 métodos, mas os principais são:
1. **GET**: Utilizado para obter dados e informações do servidor.
2. **POST**: Utilizado para enviar ou criar dados no servidor.
3. **PUT**: Utilizado para atualizar dados completamente.
4. **PATCH**: Utilizado para atualizar dados parcialmente.
5. **DELETE**: Utilizado para excluir dados do servidor.

***

## Status HTTP:
|   |  |
| ------------- | ------------- |
| 1XX | Informação. |
| 2XX | Sucesso. |
| 3XX | Redirecionamento. |
| 4XX | Erro no cliente. |
| 5XX | Erro no servidor. |

***
## Server-Side:
Aplicação em que toda a lógica e renderização visual são feitas pelo servidor.
  - Pode causar uma latência por ter que esperar o servidor carregar tudo
  - Conteúdo estático: gerados a partir de arquivos no servidor
  - Conteúdo Dinâmico: gerado pelo código

## Client-Side(Front-End + Services):
Parte do processo de renderização dos componentes, detalhes visuais é gerado no lado do Cliente com JS. SPA (Single Page Aplication), a primeira página é renderizada e é gerado dinamicamente com JS.

***

## DNS: 
- Domain Name System, traduz os nomes de domínio em endereço IP

***

## Web Service
Serviço que a aplicação provê, disponibilizado em tecnologias da Web e os dados são trafegados de forma textual (geralmente)
- SOAP (Simple Object Access Protocol): 
    - é mais burocrático
    - é usado um conceito WSDL (Web Service Description Language) que descreve as funcionalidades, como são os dados... 
    - Baseado em XML
    - RPC (Remote Procedure Call), a partir de um cliente, é possivel invocar uma função que está remota

- REST (Representational State Transfer): 
    - mais simples e leve
    - utiliza os próprios métodos HTTP para fazer requisições
    - baseado em JSON (mas pode retornar outros formatos, como XML)
    - uma API é RESTful quando está em conformidade com o REST


## Arquiteturas de Web Service:  
  -SOA: é mais antiga, tem vários serviços instalados dentro de um ESB (um barramento)
  -Micro Service: uma aplicação maior quebrada em vários módulos e tem uma equipe específica para lidar com cada micro serviço.


