# Validador de Endereço por CEP - Google Cloud Function

Cloud Function desenvolvida para consultar e validar endereços a partir de um CEP informado.

A função recebe um CEP via requisição HTTP `POST`, consulta a API pública ViaCEP e retorna os dados do endereço de forma padronizada.

---

## Link de acesso da Function

```txt
https://validar-endereco-cep-33610987274.southamerica-east1.run.app/
```

---

## Funcionalidade

A função permite consultar informações de endereço a partir de um CEP brasileiro.

Ela retorna dados como:

- CEP formatado
- Logradouro
- Bairro
- Cidade
- UF
- Código IBGE
- Endereço formatado

---

## Como testar

### Método

```txt
POST
```

### URL

```txt
https://validar-endereco-cep-33610987274.southamerica-east1.run.app/
```

### Header

```txt
Content-Type: application/json
```

### Body

```json
{
  "cep": "17380260"
}
```

---

## Exemplo usando cURL

### Windows CMD

```cmd
curl -X POST "https://validar-endereco-cep-33610987274.southamerica-east1.run.app/" ^
  -H "Content-Type: application/json" ^
  -d "{\"cep\":\"17380260\"}"
```

### Windows CMD em uma linha

```cmd
curl -X POST "https://validar-endereco-cep-33610987274.southamerica-east1.run.app/" -H "Content-Type: application/json" -d "{\"cep\":\"17380260\"}"
```

### PowerShell

```powershell
curl -Method POST "https://validar-endereco-cep-33610987274.southamerica-east1.run.app/" `
  -Headers @{ "Content-Type" = "application/json" } `
  -Body '{"cep":"17380260"}'
```

### Linux / Git Bash

```bash
curl -X POST "https://validar-endereco-cep-33610987274.southamerica-east1.run.app/" \
  -H "Content-Type: application/json" \
  -d '{"cep":"17380260"}'
```

---

## Exemplo de resposta esperada

```json
{
  "cep": "17380-260",
  "logradouro": "Rua Exemplo",
  "bairro": "Bairro Exemplo",
  "cidade": "Brotas",
  "uf": "SP",
  "ibge": "3507901",
  "enderecoFormatado": "Rua Exemplo, Bairro Exemplo - Brotas/SP"
}
```

> Observação: os dados reais retornados dependem do CEP consultado.

---

## Validações

A função valida se:

- O método da requisição é `POST`;
- O CEP foi enviado no corpo da requisição;
- O CEP possui 8 dígitos numéricos;
- O CEP existe na base da API consultada.

---

## Possíveis erros

### Método incorreto

```json
{
  "erro": "Use o método POST"
}
```

### CEP inválido

```json
{
  "erro": "CEP inválido. Envie um CEP com 8 dígitos."
}
```

### CEP não encontrado

```json
{
  "erro": "CEP não encontrado"
}
```

### Erro interno

```json
{
  "erro": "Erro ao consultar o serviço de CEP"
}
```

---

## Justificativa da Arquitetura

A funcionalidade escolhida foi uma Cloud Function para validação e consulta de endereço por CEP. A function recebe um CEP, consulta uma API externa de endereços e retorna os dados padronizados, como logradouro, bairro, cidade e UF.

Essa funcionalidade agrega valor ao projeto porque pode ser usada em cadastros de clientes, fornecedores, empresas ou usuários, reduzindo erros manuais no preenchimento de endereço.

Ela foi implementada como Cloud Function porque é uma funcionalidade pequena, isolada e executada sob demanda. Não é necessário mantê-la dentro da API principal, pois ela pode funcionar de forma independente, escalar automaticamente e ser reutilizada por diferentes partes do sistema.

Além disso, o modelo serverless evita o gerenciamento direto de servidores e permite que a aplicação pague apenas conforme o uso.

---

## Tecnologias utilizadas

- Google Cloud Functions / Cloud Run Functions
- Node.js
- Functions Framework
- API ViaCEP
- HTTP Trigger

---

## Autor

Rafael Paschoalotti