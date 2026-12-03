# Daniel Sorvetes 🍦

App da sorveteria Daniel Sorvetes: cardápio, sabores, pagamentos, carrinho e fiados.

## Funcionalidades
- **Cardápio**: começa vazio — adicione itens e preços.
- **Sabores**: listas separadas de sorvete, calda e tubaína.
- **Pagamentos**: formas de pagamento com taxa da maquininha (ex.: Cartão Infinity Pay).
- **Pedidos / Carrinho**: monte o pedido, anote o nome de quem comprou, aplique desconto em R$ e conclua como Pago ou Fiado.
- **Fiados**: nome, data, itens, total por pessoa, baixa parcial ou total (pendente até quitar).
- **Extrato**: por período e por cliente, com impressão / PDF (Imprimir → Salvar como PDF) e compartilhamento para enviar à Infinity Pay.

Tema escuro, animação de abertura e dados salvos no aparelho (localStorage, funciona offline).

## APK
O APK é gerado automaticamente pelo GitHub Actions a cada push na branch `main` (workflow `.github/workflows/build-apk.yml`). Baixe o arquivo em **Actions → Build APK → Artifacts → daniel-sorvetes-apk** (`app-debug.apk`).

Para rodar localmente:
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
