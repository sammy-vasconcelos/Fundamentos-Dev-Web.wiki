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
##DNS: 
- Domain Name System, traduz os nomes de domínio em endereço IP



