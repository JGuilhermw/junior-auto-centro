# Junior Auto Centro — Front do sistema

Primeira versão (só o front) do sistema da oficina: **venda de mão de obra**.

**Acesse:** https://jguilhermw.github.io/junior-auto-centro/

## Telas
- **Login por perfil**: Gerente/Mecânico ou Dono
- **Clientes**: cadastro com nome, telefone (com máscara), CPF, veículo, placa e ano, além de busca e edição. Não deixa repetir placa.
- **Ordens de serviço**: mão de obra com vários serviços, preço sugerido pela tabela, desconto e total. Status: Aberta → Em andamento → Concluída → Paga.
- **Quadro da oficina** (gerente/mecânico): os carros no pátio em colunas, com filtro por mecânico.
- **Tabela de mão de obra**: preços padrão dos serviços e lista de mecânicos.
- **Faturamento** (dono): faturado por hoje, semana, mês e ano, ticket médio, valor a receber, gráfico dos últimos 14 dias e ranking por serviço, mecânico e forma de pagamento.

> Por enquanto os dados ficam no `localStorage` do navegador. O backend/banco entra na próxima etapa.

## Rodar
```bash
npm install
npm start            # http://localhost:5173
```

## Testes (Playwright)
```bash
npx playwright install chromium   # só na primeira vez
npm test                          # roda no Desktop Chrome e no celular (Pixel 7)
npm run test:ui                   # modo visual
npm run relatorio                 # abre o relatório HTML
```
