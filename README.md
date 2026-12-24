<p>
  <img src="imagens/banner.svg" width="100%" alt="Breno Santos, desenvolvedor full stack, Sistemas de Informação na UFG. Ao lado, uma prancheta de futebol em que a jogada passa por banco, API e tela e termina em gol.">
</p>

Construo produtos web e mobile inteiros, do banco de dados à tela. Curso Sistemas de Informação no Instituto de Informática da UFG e gosto de problema com regra de negócio de verdade: mensalidade com multa e desconto, conta dividida em centavos, agenda que não pode encavalar.

**[Portfólio](https://breno-santos.vercel.app)** · **[LinkedIn](https://www.linkedin.com/in/breno-santos-9a98b72b1)** · **[brenoosant19@gmail.com](mailto:brenoosant19@gmail.com)**

## Projetos

### [Escolinha](https://github.com/BrenooSant/Escolinha)

Sistema de gestão para escolinhas de futebol: matrícula, chamada do treino, mensalidades, cobrança e nota fiscal.

- A regra de negócio mora no Postgres, em funções SQL, e cada escolinha é isolada por Row Level Security.
- O webhook de pagamento grava o evento antes de agir, então um reenvio não dá baixa duas vezes.
- A chamada funciona sem internet e sobe sozinha quando o sinal volta.
- São mais de 370 testes automatizados, rodando no GitHub Actions a cada push.

`React` `PostgreSQL` `PL/pgSQL` `Supabase` `Vitest`

<a href="https://github.com/BrenooSant/Escolinha">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagens/escolinha-escuro.png">
    <img src="imagens/escolinha-claro.png" alt="Painel do Escolinha com pendências do dia, números do mês, próximos treinos e frequência por turma">
  </picture>
</a>

### [Rachou](https://rachou.online)

Divide o custo de assinaturas em grupo e cobra cada pessoa por Pix todo mês.

- API REST em TypeScript com Postgres, migrations versionadas e 162 testes.
- Os valores são guardados em centavos, e a soma das partes sempre fecha com o total da assinatura.
- O código Pix copia e cola é montado na própria API, com o valor exato de cada um.
- Um job diário cria os ciclos e envia lembretes. Rodar duas vezes no mesmo dia não duplica nada.

`TypeScript` `Node.js` `Express` `PostgreSQL` `Drizzle` `React`

<a href="https://rachou.online">
  <img src="imagens/rachou.png" alt="Tela de um grupo no Rachou com quem já pagou, quem aguarda confirmação e quem está pendente">
</a>

### [WhatsInvest](https://github.com/BrenooSant/WhatsInvest)

Consulta de empresas da bolsa com os demonstrativos que a CVM publica. Uma API em FastAPI baixa os arquivos oficiais, processa com pandas e entrega os números por empresa e ano para o painel em React.

`Python` `FastAPI` `Pydantic` `pandas` `React` `TypeScript`

### [App de quadras](https://github.com/BrenooSant/My-app)

Aplicativo de reserva de quadras: busca por nome, calendário da semana, horários livres e confirmação.

`React Native` `Expo` `TypeScript` `Supabase`

## O que uso, e onde

- **Python:** FastAPI, Pydantic e pandas, no WhatsInvest
- **Node.js:** TypeScript, Express e Drizzle ORM, no Rachou
- **Banco:** PostgreSQL, PL/pgSQL, Row Level Security e migrations, no Escolinha e no Rachou
- **Web:** React, Tailwind CSS e Vite, no Escolinha, no Rachou e no WhatsInvest
- **Mobile:** React Native e Expo, no app de quadras
- **Testes e CI:** Vitest, Testing Library, Supertest e GitHub Actions, no Escolinha e no Rachou
- **Pagamentos:** Pix, Asaas e Mercado Pago, no Escolinha e no Rachou
