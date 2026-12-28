# Projeto RAD

Aplicação desktop em Python para consultar informações cadastrais de empresas a partir do CNPJ, utilizando uma API pública.

## Funcionalidades

- Interface gráfica com CustomTkinter.
- Consulta de CNPJ por meio da BrasilAPI.
- Exibição de informações cadastrais retornadas pelo serviço.
- Cópia do resultado para a área de transferência.
- Tratamento básico de erros de conexão e de consulta.

## Tecnologias

Python · CustomTkinter · Requests

## Executar localmente

Com Python instalado, clone o repositório e abra a pasta do projeto:

```bash
python -m pip install customtkinter requests
python Painel.py
```

A consulta depende de conexão com a internet e da disponibilidade da API externa.

## Escopo

Projeto de estudo de desenvolvimento desktop e integração com APIs. Não representa um serviço oficial de consulta; os resultados dependem da fonte externa. Evite publicar resultados de consultas ou informações de terceiros no repositório.

## Licença

Consulte o arquivo [LICENSE](LICENSE).
